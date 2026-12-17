---
layout: about
title: About
permalink: /
hide_header: true
subtitle:

selected_papers: true
social: false

announcements:
  enabled: false   # rendered manually below so we control the page order
  scrollable: true
  limit: 10

latest_posts:
  enabled: false
---

{% assign hl = site.data.highlight %}
<div class="research-highlight">
  <div class="rh-body">
    <span class="rh-tag">Latest Research Highlight</span>
    <h2 class="rh-title"><a href="{{ hl.url }}" target="_blank" rel="noopener">{{ hl.title }}</a></h2>
    <p class="rh-authors">{{ hl.authors }}</p>
  </div>
  <a class="rh-img" href="{{ hl.url }}" target="_blank" rel="noopener">
    <img src="{{ hl.image | relative_url }}" alt="{{ hl.title }}">
  </a>
</div>
<script>
/* Research Highlight: size the text so the navy box is exactly as tall as the
   image. Tag, title and authors scale together, keeping their size ratios;
   the largest scale whose text still fits (height and width) wins. */
(function () {
  var box = document.querySelector('.research-highlight');
  if (!box) return;
  var body = box.querySelector('.rh-body');
  var img = box.querySelector('.rh-img img');
  var parts = [['.rh-tag', 0.85], ['.rh-title', 1.55], ['.rh-authors', 0.95]];  /* rem at scale 1 */
  var MIN = 0.6, MAX = 2.4;   /* limits on the scale */
  function setScale(s) {
    parts.forEach(function (p) {
      var el = body.querySelector(p[0]);
      if (el) el.style.fontSize = s == null ? '' : (p[1] * s).toFixed(3) + 'rem';
    });
  }
  function fits(h) {
    return body.getBoundingClientRect().height <= h + 0.5 && body.scrollWidth <= body.clientWidth + 1;
  }
  function fit() {
    setScale(null);
    if (getComputedStyle(box).flexDirection === 'column') return;  /* phones: stacked, CSS sizes */
    var h = img.getBoundingClientRect().height;
    if (!h) return;
    var lo = MIN, hi = MAX;
    for (var i = 0; i < 14; i++) {
      var mid = (lo + hi) / 2;
      setScale(mid);
      if (fits(h)) lo = mid; else hi = mid;
    }
    setScale(lo);
  }
  var queued = false;
  function schedule() {
    if (queued) return;
    queued = true;
    requestAnimationFrame(function () { queued = false; fit(); });
  }
  if (img.complete) schedule(); else img.addEventListener('load', schedule);
  window.addEventListener('resize', schedule);
  window.addEventListener('load', schedule);
  if (document.fonts && document.fonts.ready) document.fonts.ready.then(schedule);
})();
</script>

<h2 class="home-section"><a href="{{ '/news/' | relative_url }}" style="color: inherit;">News</a></h2>
{% include news.liquid limit=true %}

<h2 class="home-section">About BISPL</h2>

**BISPL** —the Bio Imaging, Signal Processing, and Machine Learning Lab at KAIST AI — is led by [Prof. Jong Chul Ye](/professor/), an IEEE Fellow. Our research spans **theory & reinforcement Learning (RL) for diffusion/flow Models, LLMs & agentic AI, vision-language-action (VLA) Models, world models, computer vision, AI for science & healthcare, and medical imaging**. 

Across these areas, we seek to uncover the mathematical beauty and fundamental principles  of modern AI and translate them into real-world impact. We ask not only how AI works, but why it works, developing new theories and algorithms from challenging practical problems. Building on deep expertise in **biomedical imaging, signal processing, inverse problems, and machine learning**, we turn real-world applications into sources of fundamental insight—and fundamental advances into transformative technologies.




Explore our [people](/people/), [publications](/publications/), and [latest news](/news/).
