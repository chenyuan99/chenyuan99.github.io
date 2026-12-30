---
title: "OfferPlus architecture"
permalink: /architecture/offerplus/
excerpt: "How OfferPlus connects its clients, APIs and data stores, with a worked example of saving a job."
author_profile: false
sidebar:
  nav: engineering
revision: 11c2c7d3476bf96bba35be14220f8c20715fac1f
---
{% assign repo = 'https://github.com/chenyuan99/offerplus/blob/' | append: page.revision %}

OfferPlus tracks applications, compares resumes with job descriptions and lets candidates explore employer data. The clients share a PostgreSQL database, but they reach it through different APIs.

[System overview](#system-overview) · [Saved Jobs walkthrough](#system-diagram) · [Source and scope](#source-and-scope)

## System overview

[![The web and iOS apps and local MCP server use Supabase sessions. Chrome and swelist reach the Data API through the Agent API. PostgreSQL holds shared records.]({{ '/assets/diagrams/offerplus-overview.png' | relative_url }})]({{ '/assets/diagrams/offerplus-overview.png' | relative_url }})

[Full overview]({{ '/assets/diagrams/offerplus-overview.png' | relative_url }}) · [Mermaid source]({{ '/assets/diagrams/offerplus-overview.mmd' | relative_url }})

Solid arrows show client and backend calls. Dotted arrows show two separate paths for optional AI requests and batch imports. Tracking an application requires neither.

### How clients reach the data

- **Web and iOS.** The [React dashboard]({{ repo }}/frontend/src/career/Discovery.tsx#L47-L55) and [SwiftUI tracker]({{ repo }}/mobile/OffersPlus/Services/SupabaseService.swift#L364-L419) use Supabase Auth sessions to call the Data API. On iPhone and iPad, the [share extension]({{ repo }}/mobile/OffersPlusShare/ShareViewController.swift#L96-L115) saves a posting through a database function. The [widget]({{ repo }}/mobile/OffersPlusWidget/OffersPlusWidget.swift#L82-L115) reads selected application statuses and can display cached results.
- **Local tools.** The [MCP server]({{ repo }}/mcp/src/index.js#L14-L23) checks the user’s session with Supabase Auth for each tool call and queries tables as that user.
- **Chrome and command line.** The [Chrome extension]({{ repo }}/extension/src/worker.ts#L14-L26) and [swelist CLI]({{ repo }}/docs/Saved-Jobs.md#connect-swelist) call the Agent API. This Supabase Edge Function checks the caller before using [PostgREST]({{ repo }}/supabase/functions/_shared/agent/rest.ts) to read or write records.

The Data API exposes PostgreSQL tables and remote procedure calls (RPCs). The [web upload service]({{ repo }}/frontend/src/services/documentsService.ts#L48-L92) puts the file in Supabase Storage and records its metadata in PostgreSQL.

### Where processing happens
{: #where-this-fits-in-offerplus}

**Resume analysis.** The browser [extracts DOCX text with WebAssembly]({{ repo }}/frontend/src/services/resumeDocxCore.ts#L15) and compares keywords locally. With consent, separate Edge Functions call the [OpenAI API]({{ repo }}/supabase/functions/_shared/resume-ai-request.ts#L87-L103) for optional [semantic comparison and tailoring]({{ repo }}/docs/ResumeGPT.md) or [JobGPT]({{ repo }}/supabase/functions/jobgpt-prompt/handler.ts#L55-L58).

**Employer data.** A [Python batch job]({{ repo }}/h1b/README.md) groups H-1B disclosure records by employer. Its output is imported into PostgreSQL. The [explorer]({{ repo }}/frontend/src/components/h1b/EmployerExplorer.tsx#L26-L36) queries those summaries when someone searches.

## Saved Jobs walkthrough
{: #system-diagram}

What happens if you save a job from Chrome, then paste the same link into the dashboard with an extra tracking parameter? This diagram follows just those save requests and the equivalent CLI action. A bookmark records interest in a role. Saving one never submits an application.

[![Web saves check job history in Supabase. Chrome and swelist use an Edge Function. Both paths can save a bookmark.]({{ '/assets/diagrams/offerplus.png' | relative_url }})]({{ '/assets/diagrams/offerplus.png' | relative_url }})

[Full save flow]({{ '/assets/diagrams/offerplus.png' | relative_url }}) · [Mermaid source]({{ '/assets/diagrams/offerplus.mmd' | relative_url }})

**Web dashboard.** The React form checks the job link, company and title. It gets the signed-in user from Supabase Auth and calls a PostgreSQL function through Supabase. The function checks that the account still matches, then looks up the posting in that account’s history.

**Chrome and command line.** The Chrome panel and the swelist command-line tool send saves to the Agent API, a Supabase Edge Function. Chrome uses an extension grant. The CLI uses a personal API key. After checking the caller, the API hands the posting to the same database save function the web flow uses for new bookmarks.

**PostgreSQL.** The database stores bookmarks separately from applications. Each bookmark is unique for a particular account and posting. Two people can save the same job independently.

### One posting, two links

1. **Save in Chrome.** Suppose the link ends in `/jobs/42`. The database computes a key for the posting and saves the bookmark under your account.
2. **Save from the web.** Paste the same link with `?utm_source=newsletter` appended. The key calculation drops that tracking parameter. If no application matches, the web flow returns the original bookmark ID.
3. **Return after applying.** If the tracker now has a matching application, the web flow returns its ID instead. A similar company name and job title alone are insufficient for an exact match.

The distinction matters on retries. If two saves reach the database together, a uniqueness constraint on the account and posting key prevents duplicate bookmarks. The [posting key and save function]({{ repo }}/supabase/migrations/20261213010000_chrome_extension.sql#L25-L102) define that rule. The [web lookup]({{ repo }}/supabase/migrations/20261224050000_career_workflows.sql#L103-L138) decides which kind of ID to return.

### What the tests cover

The [Saved Jobs proposal]({{ repo }}/openspec/changes/promote-saved-jobs/specs/saved-jobs/spec.md#requirement-saved-jobs) describes a signed-in manual save. Duvet citations connect it to the [form]({{ repo }}/frontend/src/career/Discovery.tsx#L23-L59) and a [test that rejects an unsafe link]({{ repo }}/frontend/src/test/CareerWorkflows.test.tsx#L143-L156). The test checks that the form stops before making a database call.

To check reuse, follow the call further. A [database integration test]({{ repo }}/supabase/functions/agent-api/integration/chrome.sql#L21-L26) compares IDs after adding a tracking parameter. That assertion exercises the rule behind the example.

## Source and scope

Reviewed December 29, 2026 against [OfferPlus `{{ page.revision | slice: 0, 12 }}`](https://github.com/chenyuan99/offerplus/commit/{{ page.revision }}) on `develop`. Both diagrams describe the public source at that revision. Deployed behavior may differ.

- [Project overview]({{ repo }}/README.md#tech-stack) and [current documentation](https://github.com/chenyuan99/offerplus/tree/develop/docs)
- [Agent API routing]({{ repo }}/supabase/functions/agent-api/handler.ts#L162-L183) and [bookmark write]({{ repo }}/supabase/functions/agent-api/extension.ts#L129-L145)
- [Saved Jobs guide]({{ repo }}/docs/Saved-Jobs.md) and [traceability checks for this revision](https://github.com/chenyuan99/offerplus/actions/runs/52637910504/job/162892116583)

[All architecture pages]({{ '/architecture/' | relative_url }}) · [What does a passing test actually prove?]({% post_url 2026-12-29-reading-a-requirement %})
