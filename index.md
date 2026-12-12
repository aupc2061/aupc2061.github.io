---
layout: default
title: Home
---

<div class="eyebrow">RESEARCH · PROJECTS · NOTES</div>

# Shayak Bhattacharya

<div class="profile-intro">
  <div>
    <p class="intro">I'm a Mathematics and Computing student at IIT Guwahati, exploring machine learning, multimodal models, and how models learn.</p>
    <p class="social-links"><a href="https://github.com/aupc2061">GitHub ↗</a> · <a href="https://www.linkedin.com/in/shayak-bhattacharya">LinkedIn ↗</a> · <a href="mailto:b.shayak@iitg.ac.in">Email ↗</a></p>
  </div>
  {% if site.profile_photo %}<div class="profile-photo"><img src="{{ site.profile_photo | relative_url }}" alt="Portrait of Shayak Bhattacharya"></div>{% endif %}
</div>

<div class="divider"></div>

<div class="section-heading"><h2>Latest writing</h2><a href="{{ '/blog/' | relative_url }}">All posts →</a></div>

{% for post in site.posts limit:3 %}
<div class="post-row">
  <div><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>{% if post.description %}<p>{{ post.description | escape }}</p>{% endif %}</div>
  <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %-d, %Y' }}</time>
</div>
{% else %}
<p class="muted">Writing coming soon.</p>
{% endfor %}
