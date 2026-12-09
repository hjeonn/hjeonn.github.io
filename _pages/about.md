---

permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html

---

Hi, I'm Haein Jeon. I'm a postdoctoral researcher at the [Language & Knowledge Intelligence Lab](https://lki.ewha.ac.kr/) at Ewha Womans University (PI: Professor Hyunsoo Cho). I received my Ph.D. in Artificial Intelligence from Kyungpook National University in February 2026, advised by Professor Bo-Yeong Kang at the [AIR Lab](https://air.knu.ac.kr/).

My research interests are:

- **Language models and linguistic theory.** How language models learn linguistic patterns during training, how later training such as instruction tuning changes them, and how their behavior compares with people's.
- **Interpretability and analysis of models.** What information a model keeps in its internal representations, and whether it actually uses that information to produce its answers.
- **Applied AI.** Applying AI to problems in specific fields.
  - **AI for education.** Using AI to support teaching and learning, such as intelligent tutoring systems.
  - **AI for science.** Using AI to analyze experimental data and scientific literature in fields such as materials science.

## News

{% for item in site.data.news limit:5 %}
- **{{ item.date }}** {{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}
{% endfor %}


## Research Interests

Language Models · Linguistic Generalization · Learning Dynamics · Interpretability and Analysis · Applied AI (AI for Education, AI for Science)

---

**Contact**: hijeon(at)ewha(dot)ac(dot)kr
