---
title: Reviews
layout: default
nav_order: 7
permalink: /reviews/
description: "Reviews of the books Victor Konara has been reading."
---

# Reviews
{: .no_toc }

Books I've been reading, and what I made of them.

<div class="updates-list">
{% for post in site.posts %}
  <div class="update-entry">
    <p class="update-date">{{ post.date | date: "%B %-d, %Y" }}</p>
    <h2 class="update-title" id="{{ post.title | slugify }}"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <div class="update-excerpt">{{ post.excerpt }}</div>
  </div>
{% else %}
  <p>No reviews yet — check back soon.</p>
{% endfor %}
</div>
