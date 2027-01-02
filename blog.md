---
layout: default
title: Blog
permalink: /blog/
---

<h1>Blog</h1>

<div class="posts">
  {% for post in site.posts %}
    <article class="post">
      <p class="date"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time></p>
      <h2><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a></h2>
      <div class="entry">
        <p>{{ post.excerpt | strip_html | truncatewords: 40 }}</p>
      </div>
    </article>
  {% endfor %}
</div>
