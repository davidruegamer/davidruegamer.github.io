---
layout: default
permalink: /cv/
title: Curriculum vitae
description: David Rügamer’s academic appointments, honors, conference and editorial service, invited talks, research funding, publications and teaching at LMU Munich.
---

{% assign cv = site.data.academic_cv %}
<article class="academic-cv" id="cv-top">
  <header>
    <a href="{{ '/' | relative_url }}"><i class="fa-solid fa-arrow-left" aria-hidden="true"></i> David Rügamer</a>
    <h1>Curriculum vitae</h1>
  </header>

  <nav aria-label="CV sections">
    <a href="#affiliations">Affiliations</a>
    <a href="#experience">Experience</a>
    <a href="#recognition">Recognition</a>
    <a href="#talks">Invited talks</a>
    <a href="#funding">Funding</a>
    <a href="#publications">Publications</a>
    <a href="#teaching">Teaching</a>
  </nav>

  <section id="affiliations">
    <h2>Current affiliations</h2>
    {% include cv/entries.liquid entries=cv.affiliations %}
  </section>

  <section id="experience">
    <h2>Previous affiliations since 2021</h2>
    {% include cv/entries.liquid entries=cv.experience %}
  </section>

  <section id="recognition">
    <h2>Appointments, honors, awards, and professional recognition</h2>
    {% include cv/entries.liquid entries=cv.recognition %}
    <p>I have reviewed manuscripts for {{ cv.journals | array_to_sentence_string | escape }}.</p>
    {% assign conference_reviews = "" | split: "" %}
    {% for review in cv.conference_reviews %}
      {% capture conference_review %}{{ review.conference }} ({{ review.years }}){% endcapture %}
      {% assign conference_reviews = conference_reviews | push: conference_review %}
    {% endfor %}
    <p>I have reviewed for the conferences {{ conference_reviews | array_to_sentence_string | escape }}.</p>
  </section>

  <section id="talks">
    <h2>Invited talks and workshops since 2020</h2>
    {% include cv/entries.liquid entries=cv.talks %}
  </section>

  <section id="funding">
    <h2>Funding and grants</h2>
    <p>I have secured an estimated €3 million in project funding, including support for doctoral researchers.</p>
    <p>My research has received support from the German Research Foundation (DFG), the Federal Ministry of Research, Technology and Space (BMFTR) through the Munich Center for Machine Learning (MCML), Hightech Agenda Bavaria, baiosphere, Airbus, and NVIDIA.</p>
  </section>

  <section id="publications">
    <h2>Publications</h2>
    <a href="https://scholar.google.com/citations?user={{ site.scholar_userid }}&amp;hl=en&amp;sortby=pubdate"><i class="ai ai-google-scholar" aria-hidden="true"></i> View my publications on Google Scholar</a>
  </section>

  <section id="teaching">
    <h2>Teaching at LMU Munich since summer 2023</h2>
    {% for term in cv.teaching %}
      <div class="cv-term">
        <h3>{{ term.date }}</h3>
        <ul>
          {% for course in term.courses %}
            <li>{{ course | escape }}</li>
          {% endfor %}
        </ul>
      </div>
    {% endfor %}
  </section>

  <a href="#cv-top"><i class="fa-solid fa-arrow-up" aria-hidden="true"></i> Back to top</a>
</article>

<script>
  // Keep section headings clear of the bar as its links wrap.
  if ("ResizeObserver" in window) {
    const cv = document.getElementById("cv-top");
    const nav = cv.querySelector("nav");
    const updateOffset = () => cv.style.setProperty("--cv-nav-offset", "calc(" + nav.offsetHeight + "px + 1.125rem)");
    updateOffset();
    new ResizeObserver(updateOffset).observe(nav);
  }
</script>
