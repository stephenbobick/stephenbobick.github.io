---
layout:  default
title:  Blog
---

# Blog
Posts found: {{ site.posts | size }}
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}), {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}

*[Home](/)*
