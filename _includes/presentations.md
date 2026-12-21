<h2 id="presentations">Selected Presentations</h2>

<p><small>International conferences or international sessions; * denotes an invited talk.</small></p>

{% assign presentations = site.data.presentations.main | sort: "date" | reverse %}

<ol class="presentation-list" reversed>
{% for presentation in presentations %}
  {% assign date_parts = presentation.date | split: "-" %}
  {% if date_parts.size == 2 %}
    {% comment %}The first day is used only for month/year formatting, not as the presentation date.{% endcomment %}
    {% assign presentation_date = presentation.date | append: "-01" | date: "%B %Y" %}
  {% else %}
    {% assign presentation_date = presentation.date %}
  {% endif %}
  <li style="margin-bottom: 16px; overflow-wrap: break-word;">
    <div>
      <strong>{% if presentation.invited %}* {% endif %}{{ presentation.title }}</strong>
    </div>
    <div>
      {{ presentation.authors }}
    </div>
    <div>
      <em>{{ presentation.conference }}</em>{% if presentation.location %}, {{ presentation.location }}{% endif %}, {{ presentation_date }}.
    </div>
    {% if presentation.type or presentation.slides or presentation.poster or presentation.abstract or presentation.url %}
    <div>
      {% if presentation.type %}
        [{{ presentation.type }}]
      {% endif %}
      {% if presentation.slides %}
        <a href="{{ presentation.slides | escape }}">[Slides]</a>
      {% endif %}
      {% if presentation.poster %}
        <a href="{{ presentation.poster | escape }}">[Poster PDF]</a>
      {% endif %}
      {% if presentation.abstract %}
        <a href="{{ presentation.abstract | escape }}">[Abstract]</a>
      {% endif %}
      {% if presentation.url %}
        <a href="{{ presentation.url | escape }}">[Conference]</a>
      {% endif %}
    </div>
    {% endif %}
  </li>
{% endfor %}
</ol>
