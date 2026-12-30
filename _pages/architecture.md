---
layout: archive
title: "Architecture"
permalink: /architecture/
excerpt: "System diagrams and worked examples grounded in public source code."
author_profile: true
---

{% assign post = site.pages | where: "url", "/architecture/offerplus/" | first %}
<div id="offerplus--saving-a-job">
  {% include archive-single.html %}
</div>

[System overview]({{ '/architecture/offerplus/#system-overview' | relative_url }}) · [Saved Jobs walkthrough]({{ '/architecture/offerplus/#system-diagram' | relative_url }})

## Further reading
{: .archive__subtitle}

- [OfferPlus documentation](https://github.com/chenyuan99/offerplus/tree/develop/docs)
- [Blog posts]({{ '/year-archive/' | relative_url }})
