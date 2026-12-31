---
layout: project
title: Projects
permalink: /projects/
---
{% assign list = site.projects | sort: "order" %}
{% for p in list %}
## [{{ p.title }}]({{ p.url | relative_url }})

{{ p.summary }}
{% else %}
Write-ups coming soon.
{% endfor %}
