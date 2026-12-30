---
title: "How OfferPlus saves a job"
permalink: /architecture/offerplus/
excerpt: "Follow a job link from the dashboard, Chrome panel or CLI to a bookmark in PostgreSQL."
author_profile: false
sidebar:
  nav: engineering
revision: 11c2c7d3476bf96bba35be14220f8c20715fac1f
---
{% assign repo = 'https://github.com/chenyuan99/offerplus/blob/' | append: page.revision %}

OfferPlus helps candidates track applications, compare resumes with job descriptions and explore employer data. A bookmark records interest in a role. Saving one never submits an application.

What if you save a link from Chrome, then paste the same link into the dashboard with an extra tracking parameter? The answer depends on how the database identifies a posting and whether you already have an application for it.

## System diagram

[![Web saves check job history in Supabase. Chrome and swelist use an Edge Function. Both paths can save a bookmark.]({{ '/assets/diagrams/offerplus.png' | relative_url }})]({{ '/assets/diagrams/offerplus.png' | relative_url }})

[Open full size]({{ '/assets/diagrams/offerplus.png' | relative_url }}) · [Mermaid source]({{ '/assets/diagrams/offerplus.mmd' | relative_url }})

**Web dashboard.** The React form checks the job link, company and title. It gets the signed-in user from Supabase Auth and calls a PostgreSQL function through Supabase. The function checks that the account still matches, then looks up the posting in that account’s history.

**Chrome and command line.** The Chrome panel and the swelist command-line tool send saves to the Agent API, a Supabase Edge Function. Chrome uses an extension grant. The CLI uses a personal API key. After checking the caller, the API hands the posting to the same database save function the web flow uses for new bookmarks.

**PostgreSQL.** The database stores bookmarks separately from applications. Each bookmark is unique for a particular account and posting. Two people can save the same job independently.

## Where this fits in OfferPlus

The diagram follows the save action. The [wider system]({{ repo }}/README.md#tech-stack) also includes a SwiftUI tracker for iPhone and iPad, a Python pipeline that prepares employer summaries for the H-1B explorer, and a resume comparison tool.

A saved job can be a starting point for [ResumeGPT]({{ repo }}/docs/ResumeGPT.md). The browser can extract text from a DOCX file using WebAssembly. A TypeScript matcher compares keywords. Optional AI analysis runs through server-side functions with consent. None of that work is required to save a link.

## One posting, two links

1. **Save in Chrome.** Suppose the link ends in `/jobs/42`. The database computes a key for the posting and saves the bookmark under your account.
2. **Save from the web.** Paste the same link with `?utm_source=newsletter` appended. The key calculation drops that tracking parameter. If no application matches, the web flow returns the original bookmark ID.
3. **Return after applying.** If the tracker now has a matching application, the web flow returns its ID instead. A similar company name and job title alone are insufficient for an exact match.

The distinction matters on retries. If two saves reach the database together, a uniqueness constraint on the account and posting key prevents duplicate bookmarks. The [posting key and save function]({{ repo }}/supabase/migrations/20261213010000_chrome_extension.sql#L25-L102) define that rule. The [web lookup]({{ repo }}/supabase/migrations/20261224050000_career_workflows.sql#L103-L138) decides which kind of ID to return.

## What the tests cover

The [Saved Jobs proposal]({{ repo }}/openspec/changes/promote-saved-jobs/specs/saved-jobs/spec.md#requirement-saved-jobs) describes a signed-in manual save. Duvet citations connect it to the [form]({{ repo }}/frontend/src/career/Discovery.tsx#L23-L59) and a [test that rejects an unsafe link]({{ repo }}/frontend/src/test/CareerWorkflows.test.tsx#L143-L156). The test checks that the form stops before making a database call.

To check reuse, follow the call further. A [database integration test]({{ repo }}/supabase/functions/agent-api/integration/chrome.sql#L21-L26) compares IDs after adding a tracking parameter. That assertion exercises the rule behind the example.

## Source and scope

Reviewed December 29, 2026 against [OfferPlus `{{ page.revision | slice: 0, 12 }}`](https://github.com/chenyuan99/offerplus/commit/{{ page.revision }}) on `develop`. This describes the public source at that revision. Deployed behavior may differ.

- [System overview]({{ repo }}/README.md#tech-stack) and [current documentation](https://github.com/chenyuan99/offerplus/tree/develop/docs)
- [Agent API routing]({{ repo }}/supabase/functions/agent-api/handler.ts#L162-L183) and [bookmark write]({{ repo }}/supabase/functions/agent-api/extension.ts#L129-L145)
- [Saved Jobs guide]({{ repo }}/docs/Saved-Jobs.md) and [traceability checks for this revision](https://github.com/chenyuan99/offerplus/actions/runs/52637910504/job/162892116583)

[All architecture pages]({{ '/architecture/' | relative_url }}) · [What does a passing test actually prove?]({% post_url 2026-12-29-reading-a-requirement %})
