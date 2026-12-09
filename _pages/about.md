---
layout: about
title: about
permalink: /
subtitle: <a href='https://dslab.postech.ac.kr/'>Data Systems Lab</a>. POSTECH. Ph.D. Student.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular

selected_papers: true # includes a list of papers marked as "selected={true}"
profile_links: true # shows labelled links under the profile photo
social: false # the links live under the photo instead of the page bottom

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a Ph.D. student at [Data Systems Lab](https://dslab.postech.ac.kr/) @ Pohang University of Science and Technology (POSTECH), under the supervision of Professor [Wook-Shin Han](https://wscrony.github.io/).

My research is on **efficient inference for long-horizon tasks**. When a model works through many steps, its context and its KV cache grow without bound, and what it carries forward comes to decide both what the work costs and whether it stays coherent.

I approach this at two levels. **Context management** asks what a model should retain, compress, or drop as its own history accumulates — a decision that has to be made before knowing exactly what the remaining steps will need. **KV cache management** asks the same question lower down: which cached states earn the memory they occupy, and when recomputing is cheaper than holding on.
