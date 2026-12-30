---
title: "Architecture"
permalink: /architecture/
excerpt: "System diagrams and worked examples grounded in public source code."
author_profile: false
sidebar:
  nav: engineering
---

Follow one action across a system, from the first click to the stored result. Each diagram links to the code behind it and records the revision reviewed.

## [OfferPlus · Saving a job]({{ '/architecture/offerplus/' | relative_url }})

What happens if you save the same posting twice, or if you already applied? Follow a job from the web dashboard, Chrome panel or command line to PostgreSQL. See where those paths converge and why the web app can return an existing application.

[View the system diagram]({{ '/architecture/offerplus/#system-diagram' | relative_url }})

## Further reading

- [OfferPlus documentation](https://github.com/chenyuan99/offerplus/tree/develop/docs) covers the API contract, Saved Jobs and resume analysis.
- [The engineering blog]({{ '/year-archive/' | relative_url }}) follows requirements into the tests that check them.
