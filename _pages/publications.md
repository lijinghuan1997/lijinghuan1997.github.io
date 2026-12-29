---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

{% for post in site.publications reversed %}
  {% unless post.coauthored %}{% include archive-single.html %}{% endunless %}
{% endfor %}

<h2>Co-authored papers</h2>

{% for post in site.publications reversed %}
  {% if post.coauthored %}{% include archive-single.html %}{% endif %}
{% endfor %}
