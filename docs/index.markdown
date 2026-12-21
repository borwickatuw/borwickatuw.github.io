---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
---

**This site is no longer maintained.** See [Leaving the University of Washington]({% post_url 2026-12-21-goodbye %}) for details.

# Posts

  {% for post in site.posts %}
  * <a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date|date:"%Y-%m-%d" }}{% endfor %}
