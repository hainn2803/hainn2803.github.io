---
layout: page
permalink: /blog/
title: Blog
nav: true
nav_order: 2
---

{% if site.posts.size > 0 %}
{% for post in site.posts %}

### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.description }}

<small>{{ post.date | date: "%B %-d, %Y" }}</small>

{% unless forloop.last %}
---
{% endunless %}

{% endfor %}
{% else %}
Research notes will appear here.
{% endif %}
