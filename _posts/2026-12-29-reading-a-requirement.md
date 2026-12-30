---
title: "What does a passing test actually prove?"
permalink: /posts/2026/12/reading-a-requirement/
date: 2026-12-29
excerpt: "A theme survives a component remount. Will it survive a browser reload? Two examples from OfferPlus show how to compare a requirement with what a test observes."
author_profile: false
sidebar:
  nav: engineering
tags:
  - OpenSpec
  - Testing
comments: false
share: false
---

A test picks Dark, unmounts the theme selector and renders it again. Dark is still selected. The requirement says the preference should survive a page reload. Did the test check that?

## Start with the verb

In [How I migrated from Kiro steering to OpenSpec and Duvet](https://github.com/chenyuan99/openspec-duvet-skill/blob/main/docs/blog/from-kiro-steering-to-openspec-and-duvet.md), I traced that requirement to a React hook and its test. The mock storage survives the remount. To check *reload*, the browser has to load the page again and show both the selected option and the right theme.

The migration started with a simpler discrepancy. A steering file said React 18 while the package manifest specified React 19. The article explains where to keep facts like dependency versions, which decisions belong in a spec and how Duvet links a requirement to the code and tests that cite it.

## Try the same check on a bookmark

The [Saved Jobs guide](https://github.com/chenyuan99/offerplus/blob/develop/docs/Saved-Jobs.md) says a repeat save reuses a bookmark. A UI test can check that a form sends a valid request and displays the returned result. To establish *reuse*, save the same job twice and compare the identities of the two results. That check needs the part of the system that decides when two links represent the same job.

The [OfferPlus Saved Jobs diagram]({{ '/architecture/offerplus/#system-diagram' | relative_url }}) shows where that decision happens. Follow the web path to the database, then compare it with a save from Chrome.

[All posts]({{ '/year-archive/' | relative_url }}) · [Architecture]({{ '/architecture/' | relative_url }})
