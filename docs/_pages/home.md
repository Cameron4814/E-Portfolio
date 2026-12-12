---
layout: splash
author_profile: false
permalink: /

title: "Hi, I'm Cameron Luo"

header:
  overlay_color: "#5e616c"
  # overlay_image: /assets/images/your-banner.jpg   # optional wide banner photo
  actions:
    - label: "About Me <i class='fas fa-chevron-right'></i>"
      url: "/about/"
    - label: "Resume <i class='fas fa-file-alt'></i>"
      url: "/resume/"
excerpt: >
  Undergraduate geophysics student at UT Austin.
  [Placeholder: one sentence about what you work on or care about.]

intro:
  - excerpt: "[Placeholder: a short welcome paragraph. Who you are, what this site is for, and what a visitor should look at first.]"

feature_row:
  - title: "Experience"
    excerpt: "Undergraduate research in computational geophysics, focusing on seismic interpretation."
    url: "/experience/"
    btn_class: "btn--primary"
    btn_label: "View experience"
  - title: "Projects"
    excerpt: "A collection of my research and personal projects."
    url: "/projects/"
    btn_class: "btn--primary"
    btn_label: "View projects"
  - title: "Posts"
    excerpt: "Notes and updates on my research, coursework, and projects."
    url: "/posts/"
    btn_class: "btn--primary"
    btn_label: "Read posts"
---

{% include feature_row id="intro" type="center" %}

{% include feature_row %}
