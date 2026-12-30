---
title: "Architecture"
permalink: /architecture/
excerpt: "System diagrams and worked examples grounded in public source code."
author_profile: false
sidebar:
  nav: engineering
---

## [OfferPlus]({{ '/architecture/offerplus/' | relative_url }})
{: #offerplus--saving-a-job}

Start with the system, then follow one job link through it. Both diagrams describe the same revision of the public code.

- **[System overview]({{ '/architecture/offerplus/#system-overview' | relative_url }})** · How the web app, iOS app, extensions and developer tools reach Supabase, and where resume analysis and employer data fit.
- **[Saved Jobs walkthrough]({{ '/architecture/offerplus/#system-diagram' | relative_url }})** · Why two links can lead to one bookmark, and when the dashboard opens an existing application instead.

## Further reading

- [OfferPlus documentation](https://github.com/chenyuan99/offerplus/tree/develop/docs) covers the API contract, Saved Jobs and resume analysis.
- [The engineering blog]({{ '/year-archive/' | relative_url }}) follows requirements into the tests that check them.
