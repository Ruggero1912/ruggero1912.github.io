### Publications

<div class="publications-container">
  {% assign sorted-publications = site.publications | sort: 'date' | reverse %}
  {% for post in sorted-publications %}
    <div class="pub-card">
      <div class="pub-content">
        <a class="pub-title h-entry u-url" href="{% if post.website %}{{ post.website }}{% else %}{{ post.url }}{% endif %}">{{ post.title }}</a>
        <div class="pub-meta">
          <span>{% if post.date_display %}{{ post.date_display }}{% else %}{{ post.date | date: "%-d %B %Y" }}{% endif %}</span>
          {% if post.published_at %}
            · <span class="pub-venue">{{ post.published_at }}</span>
          {% endif %}
          · <span>{% if post.author %}{{ post.author }}{% else %}{{ site.author }}{% endif %}</span>
        </div>
        <div class="pub-excerpt">
          {{ post.excerpt | strip_html | truncatewords: 24 }}
          <a href="{% if post.website %}{{ post.website }}{% else %}{{ post.url }}{% endif %}">read more</a>
        </div>
      </div>
      {% if post.image %}
        <img src="{{ post.image | relative_url }}" alt="{{ post.title }}" class="pub-thumb" />
      {% endif %}
    </div>
  {% endfor %}
</div>
