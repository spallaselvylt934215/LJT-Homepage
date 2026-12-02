---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* PhD in Computer Science (2024-Present) at Hong Kong University of Science and Technology
  * Supervisor: Professor Junxian He
* B.Eng. (2020-2024) at Shanghai Jiao Tong University
  * Received Zhiyuan Honor Scholarship at Shanghai Jiao Tong University
  * Graduated June 2024

Research Experience
======
* Research Intern, MINIMAX (February 2025 - Present)
* Research Intern, Tencent WXG (June 2024 - September 2024)
  * Supervisor: Zifei Shan
* Research Intern, Shanghai AI Lab (June 2023 - December 2023)
  * Supervisor: Prof. Yu Cheng

Skills
======
* Natural Language Processing
* Machine Learning
* LLM Reasoning and Reinforcement Learning
* Hallucination in Vision-Language Models (VLM)
* LLM Truthfulness and Interpretability

Publications
======
  <ul>
  {% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}
  </ul>