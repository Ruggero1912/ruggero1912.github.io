### HowTos

<div class="publications-container">
  {% for post in site.how-tos %}
    <div class="pub-card">
      <div class="pub-content">
        <a class="pub-title h-entry u-url" href="{{ post.url }}">{{ post.title }}</a>
        <div class="pub-meta">
          <span>{{ post.date | date: "%-d %B %Y" }}</span>
          ·
          <!-- This is a work around to content | reading_time which does not work on github pages because custom plugins are not allowed -->
          {% capture words %}
            {{ post.content | number_of_words | minus: 180 }}
          {% endcapture %}
          {% if words contains '-' %}
            1 minute to read
          {% else %}
            {{ words | plus: 180 | divided_by: 180 | append: ' minutes to read' }}
          {% endif %}
          · Posted by {% if post.author %}{{ post.author }}{% else %}{{ site.author }}{% endif %}
        </div>
        <div class="pub-excerpt">
          {{ post.excerpt | strip_html | truncatewords: 24 }}
          <a href="{{ post.url }}">read more</a>
        </div>
      </div>
      {% if post.image %}
        <img src="{{ post.image | relative_url }}" alt="{{ post.title }}" class="pub-thumb" />
      {% endif %}
    </div>
  {% endfor %}
</div>
