---
layout: default
---
Hi, I'm Khang. This is where I write things down.

## Recent

{% assign recent = site.posts | slice: 0, 5 %}
{% include post-list.html posts=recent %}
