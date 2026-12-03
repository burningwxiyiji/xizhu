---
layout: academic
permalink: /
title: "Xizhu Zeng — AI, Knowledge & Agency"
home: true
redirect_from:
  - /about/
  - /about.html
---

<section class="hero">
  <div>
    <p class="eyebrow">Sociology / AI &amp; Society</p>
    <h1>Xizhu Zeng</h1>
    <p class="intro">I study how AI reshapes normative knowledge and the agency of individuals, organizations, and sociotechnical systems.</p>
  </div>
  <div class="profile-contact">
    <img class="portrait" src="{{ '/images/xizhu-zeng-portrait.jpg' | relative_url }}" alt="Portrait of Xizhu Zeng" width="180" height="240">
    <a class="profile-email" href="mailto:{{ site.author.email }}"><span class="email-label">Gmail</span>{{ site.author.email }}</a>
  </div>
  <div class="hero-detail home-copy">
    <p>My central question is when greater access to knowledge translates into collective influence and institutional recognition. I approach this through the sociology of knowledge, organizations, and technology.</p>
    <div class="link-row"><a href="{{ '/research/' | relative_url }}">Explore my research</a><a href="{{ '/files/cv2026Xizhu.pdf' | relative_url }}">Download CV</a><a href="mailto:xizhuceng@gmail.com">Get in touch</a></div>
  </div>
</section>

<section class="section">
  <h2>About me</h2>
  <div class="home-copy">
    <p>I hold a Master of Laws in Sociology from East China University of Science and Technology (2025) and am preparing for doctoral study in sociology. My research combines fieldwork and interviews with survey analysis, experiments, and computational modeling.</p>
    <p>Over the past year, I have gained industry experience in project management and contributed to ByteDance projects as an Area Expert in Social Science and Creative Writing, working on LLM alignment, evaluation, and quality review.</p>
  </div>
</section>

<section class="section">
  <h2>Selected research</h2>
  <article class="project">
    <div class="project-meta">Interviews &amp; modeling<br>2024 / Manuscript in preparation</div>
    <div><h3><a href="{{ '/research/#textual-accumulation-and-its-mechanisms' | relative_url }}">Textual accumulation and online social action</a></h3><p>Connecting individual expression with collective dynamics through interviews and agent-based modeling.</p></div>
  </article>
  <article class="project">
    <div class="project-meta">Fieldwork<br>2023 / Research project</div>
    <div><h3><a href="{{ '/research/#local-practices-and-organizational-logics-of-digitalization' | relative_url }}">Digitalization and organizational life</a></h3><p>Examining how digital technologies reshape coordination and resource mobilization in grassroots governance.</p></div>
  </article>
  <a href="{{ '/research/' | relative_url }}">Research agenda and all projects</a>
</section>

<section class="section">
  <h2>Writing</h2>
  <p class="home-copy">Research notes, reading reflections, and observations on AI and social life.</p>
  {% if site.posts.size > 0 %}
  {% for post in site.posts limit:2 %}<p><a href="{{ post.url | relative_url }}">{{ post.title }}</a><br><span class="section-label">{{ post.date | date: '%B %-d, %Y' }}</span></p>{% endfor %}
  {% endif %}
  <a href="{{ '/writing/' | relative_url }}">Visit Writing</a>
</section>
