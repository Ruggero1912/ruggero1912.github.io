### My Projects

<div class="publications-container">
  {% assign projects = site.projects | sort: "priority" %}
  {% for project in projects %}
    <div class="pub-card">
      <div class="pub-content">
        <a class="pub-title" href="{{ project.url }}">{{ project.name }}</a>
        {% if project.short_description %}
          <div class="pub-subtitle">{{ project.short_description }}</div>
        {% endif %}
        <div class="pub-meta">
          <span>{{ project.date | date: "%B %Y" }}{% if project.active_project %} - today{% endif %}</span>
          ·
          <!-- This is a work around to content | reading_time which does not work on github pages because custom plugins are not allowed -->
          {% capture words %}
            {{ project.content | number_of_words | minus: 180 }}
          {% endcapture %}
          {% if words contains '-' %}
            1 minute to read
          {% else %}
            {{ words | plus: 180 | divided_by: 180 | append: ' minutes to read' }}
          {% endif %}
          · Posted by {{ site.author }}
        </div>
        <div class="pub-excerpt">
          {{ project.excerpt | strip_html | truncatewords: 24 }}
          <a href="{{ project.url }}">read more</a>
        </div>
      </div>
      {% if project.image %}
        <img src="{{ project.image | relative_url }}" alt="{{ project.name }} logo" class="pub-thumb" />
      {% endif %}
    </div>
  {% endfor %}
</div>
