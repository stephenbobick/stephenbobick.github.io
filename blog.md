---
layout:  default
title:  Blog
---

# Blog

{% for post in site._posts %}
- [{{ post.title }}]({{ post.url }}), {{ post.date | date: "%B %-d, %Y }}
{% endfor %}
