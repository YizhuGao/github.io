---
permalink: /
title: "Yizhu Gao"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
  .author__avatar:has(img[src$="yizhu-gao-profile-photo3.jpg"]) {
    --portrait-width: 100px;
    --portrait-ratio: 0.686;
    position: relative;
  }
  .author__avatar img[src$="yizhu-gao-profile-photo3.jpg"] {
    display: block;
    width: var(--portrait-width);
    max-width: none;
    height: auto;
    aspect-ratio: var(--portrait-ratio);
    object-fit: cover;
    object-view-box: inset(43% 23% 0 23%);
    border-radius: .45rem;
    padding: 0;
    border: 0;
  }
  .author__avatar:has(img[src$="yizhu-gao-profile-photo3.jpg"])::after {
    content: '';
    position: absolute;
    inset: 0 auto auto 0;
    width: var(--portrait-width);
    aspect-ratio: var(--portrait-ratio);
    border-radius: .45rem;
    pointer-events: none;
    backdrop-filter: blur(3px);
    mask-image: linear-gradient(to right, black, transparent 24%, transparent 75%, black);
  }
  @media (min-width: 64em) {
    .author__avatar:has(img[src$="yizhu-gao-profile-photo3.jpg"]) { --portrait-width: 236px; }
  }
</style>

I am an Assistant Professor (Tenure-Track) of [Science Education](https://coe.uga.edu/academics/concentrations/science-education/) in the Department of Mathematics, Science, and Social Studies Education. I am also an Affiliated Faculty member in the [Measurement, Data Science, and Statistics](https://coe.uga.edu/academics/concentrations/measurement-data-science-statistics/) program in the Department of Educational Psychology at the University of Georgia. My research advances science education by developing AI-powered assessments that scaffold students’ engagement in scientific investigation and argumentation. By analyzing multimodal process data generated during interactive tasks, I integrate psychometric modeling and machine learning to characterize students’ scientific reasoning processes. Building on these diagnostic insights, I design AI agents that deliver personalized support to students.

<p id="cv"><a class="btn btn--primary" href="{{ '/files/Yizhu-Gao-CV.pdf' | relative_url }}">View CV (PDF)</a></p>

## Prospective PhD Students

I am actively recruiting PhD students for **Fall 2027** in both the Science Education program and the Measurement, Data Science, and Statistics program at UGA.

If you are interested in multimodal and interactive STEM assessment, modeling student reasoning from process data, or AI-supported learning and instruction, please send your CV and a brief statement of research interests to [yizhu.gao@uga.edu](mailto:yizhu.gao@uga.edu).
