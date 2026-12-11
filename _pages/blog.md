---
permalink: /blog/
title: "Blog"
author_profile: true
---

Notes on research, ideas, and things I learn along the way.

{% assign posts = site.posts | sort: "date" | reverse %}
{% if posts.size > 0 %}
  {% for post in posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

<p class="small">{{ post.date | date: "%B %-d, %Y" }}{% if post.categories.size > 0 %} · {{ post.categories | join: ", " }}{% endif %}</p>

{{ post.excerpt }}
  {% endfor %}
{% else %}
## First post coming soon

I’m putting together notes on vision-language models, autonomous driving, and research along the way. Check back soon.
{% endif %}
