---
layout: profile
permalink: /
title: About
description: Zhaoxin Meng is an Industrial PhD Student at Einride and Doctoral Researcher at Chalmers and the University of Gothenburg in Gothenburg, Sweden. Current research focuses on AI agents, autonomous driving, and embodied intelligence.
redirect_from:
  - /about/
  - /about.html
---
{% assign profile = site.data.profile %}
<section class="intro" aria-labelledby="intro-title">
  <div class="intro-heading">
    <div class="intro-identity">
      <h1 id="intro-title">{{ profile.name }}</h1>
      <p class="intro-role">Industrial PhD Student at Einride, Doctoral Researcher at Chalmers and GU.</p>
      <p class="muted">{{ profile.location }}</p>
      <div class="profile-links">
        {% for link in profile.links %}<a href="{{ link.url }}">{{ link.label }}</a>{% endfor %}
      </div>
  <div class="profile-emails" aria-label="Email addresses">
    {% for email in profile.emails %}<p><span class="muted">{{ email.label }}</span><a href="mailto:{{ email.address }}">{{ email.address }}</a></p>{% endfor %}
  </div>
    </div>
    <img class="profile-portrait" src="{{ profile.portrait | relative_url }}" alt="Portrait of Zhaoxin Meng" width="420" height="564" fetchpriority="high">
  </div>
  <div class="intro-details">
  <div class="intro-copy">
  <div class="intro-bio biography">
    {% for paragraph in profile.about %}<p>{{ paragraph }}</p>{% endfor %}
  </div>
  <p class="muted">My background spans robotics, autonomous driving, 3D perception, and multi-modal learning.</p>
  </div>
  <div class="affiliation-logos" aria-label="Research institutions and funding">
    {% for row in profile.affiliation_rows %}
    <div class="affiliation-row{% if forloop.last %} affiliation-row--programs{% endif %}">
    {% for key in row %}
    {% assign org = site.data.organizations[key] %}
    <a class="affiliation-logo" href="{{ org.url }}">
      <img src="{{ org.logo | relative_url }}" alt="" width="144" height="52">
      <span>{{ org.label }}</span>
    </a>
    {% endfor %}
    </div>
    {% endfor %}
  </div>
  </div>
</section>
<section id="news" class="profile-section" aria-labelledby="news-title">
  <div class="section-topline"><h2 id="news-title">News</h2><a href="{{ '/news/' | relative_url }}">All news →</a></div>
  {% assign latest_news = profile.news | sort: 'date' | reverse %}
  <ul class="news-list">
    {% for item in latest_news limit:6 %}
    {% include news-item.html item=item %}
    {% endfor %}
  </ul>
</section>
<section id="experience" class="profile-section" aria-labelledby="experience-title">
  <div class="section-topline"><h2 id="experience-title">Experience</h2><a href="{{ '/cv/' | relative_url }}">Full CV</a></div>
  {% include profile-experience.html %}
</section>
<section class="profile-section" aria-labelledby="research-title">
  <div class="section-topline"><h2 id="research-title">Selected publications</h2><a href="{{ '/publications/' | relative_url }}">All research</a></div>
  {% include profile-publications.html %}
</section>
<section id="education" class="profile-section" aria-labelledby="education-title">
  <div class="education-map-heading"><div><p class="education-eyebrow">Education</p><h2 id="education-title">My educational journey.</h2></div><p>China & Sweden · 2015 — Present</p></div>
  {% include education-pathway.html %}
</section>
<section class="profile-section" aria-labelledby="awards-title">
  <h2 id="awards-title">Awards</h2>
  {% include profile-awards.html %}
</section>
<section class="profile-section interests-section" aria-labelledby="interests-title">
  <div>
    <h2 id="interests-title">Personal interests</h2>
    <p>{{ profile.interests }}</p>
  </div>
</section>
