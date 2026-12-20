---
layout: page
title: Jonghyeok Lee
subtitle: H. Milton Stewart School of Industrial and Systems Engineering, Georgia Institute of Technology
cover-img: /assets/img/jonghyeok_lee_cover.jpg
---

<br/>

## About

I am a Ph.D. student in Operations Research at the H. Milton Stewart School of Industrial and Systems Engineering (ISyE) at Georgia Tech, where I am fortunate to be advised by [Prof. Yao Xie](https://www2.isye.gatech.edu/~yxie77/). My research broadly lies at the intersection of statistics, machine learning, and optimization.

My primary research interests are uncertainty quantification and sequential detection for time-series and high-dimensional data. In particular, I develop conformal prediction methods that account for temporal dependence and sequential change-point detection methods for identifying structural changes in high-dimensional data streams. I am also interested in distributionally robust optimization and statistical estimation via variational inequalities.

Prior to Georgia Tech, I received my B.S. in Statistics and Mathematical Sciences from Seoul National University. I am supported by the Korea Foundation for Advanced Studies (KFAS) Overseas Ph.D. Scholarship.


## News

{% comment %}Add new items at the top, using one Markdown bullet per announcement.{% endcomment %}
{% capture news %}
- **Dec. 2026** — Our paper “[Conformal Prediction for Time Series with Deep Sequence Models](https://arxiv.org/abs/2610.02357)” was accepted at **ICLR 2027**!

- **Dec. 2026** — I presented our paper “[Beyond Maximum Likelihood: Variational Inequality Estimation for Generalized Linear Models](https://arxiv.org/abs/2511.03087)” at **NeurIPS 2026**.

- **Oct. 2026** — I gave an invited talk titled “Conformal Prediction for Time Series: From Kernel Weighting to Deep Sequence Models” at the [Georgia Tech CSIP Seminar](https://csip.ece.gatech.edu/fall-2026/jonghyeok-lee/).

- **Oct. 2026** — Our new preprint “[Quickest Change-Point Detection in Generalized Linear Models with Variational Estimation](https://arxiv.org/abs/2610.16616)” is available on arXiv.

- **Sep. 2026** — Our paper “[Multi-Rank Subspace Change-Point Detection with Application in Monitoring Robotic Swarms](https://doi.org/10.1080/07474946.2026.2725684)” was published online in *Sequential Analysis*.

- **Aug. 2026** — I gave an invited talk titled “Multi-Rank Subspace Change-Point Detection with Application in Monitoring Robotic Swarms” at the **Joint Statistical Meetings (JSM)**.

- **Jun. 2026** — I gave an invited talk titled “Time-Series Conformal Prediction with Optimal Weights” at the **International Workshop in Sequential Methodologies (IWSM)** and received an NSF Travel Grant.

- **May 2026** — I gave an invited talk titled “Conformal Prediction for Time Series via Kernel-Based Optimal Weighting” at the **ASA/IMS Spring Research Conference (SRC)** and received a Student Travel Award.

- **Mar. 2026** — I gave an invited talk titled “Beyond Maximum Likelihood: Variational Inequality Estimation for Generalized Linear Models” at the **INFORMS Optimization Society Conference**.
{% endcapture %}

{% assign news_limit = 5 %}
{% capture news_bullet %}
- {% endcapture %}
{% assign items = news | strip | split: news_bullet %}

{{ items | slice: 0, news_limit | join: news_bullet }}

{% if items.size > news_limit %}
<style>
  .older-news > summary {
    display: list-item;
    width: fit-content;
    padding: 0.4rem 0;
    color: #006ca5;
    cursor: pointer;
    font-weight: 600;
  }
  .older-news > summary:hover,
  .older-news > summary:focus-visible { text-decoration: underline; }
  .older-news[open] .show-older,
  .older-news:not([open]) .hide-older { display: none; }
</style>

<details class="older-news" markdown="0">
<summary><span class="show-older">Show older news</span><span class="hide-older">Hide older news</span></summary>
{{ items | slice: news_limit, items.size | join: news_bullet | prepend: "- " | markdownify }}
</details>
{% endif %}

## Contact

```
Email: jlee4177[at]gatech.edu
```
