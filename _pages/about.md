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
    <img src="{{ hl.image | relative_url }}" alt="{{ hl.title }}" fetchpriority="high">
  </a>
</div>
<script>
/* Research Highlight: size the text so the navy box is exactly as tall as the
   image. Tag, title and authors scale together, keeping their size ratios;
   the largest scale whose text still fits (height and width) wins.
   The banner stays transparent (class rh-fitting) until the first fit with the
   web fonts in place, so unfitted text never shows; at most 1.5 s. The fit
   needs only the image's pixel size, which arrives with the first bytes of
   the file, not the whole image. */
(function () {
  var box = document.querySelector('.research-highlight');
  if (!box) return;
  var body = box.querySelector('.rh-body');
  var img = box.querySelector('.rh-img img');
  var parts = [['.rh-tag', 0.85], ['.rh-title', 1.55], ['.rh-authors', 0.95]];  /* rem at scale 1 */
  var MIN = 0.6, MAX = 2.4;   /* limits on the scale */
  var shown = false;
  box.classList.add('rh-fitting');
  function setScale(s) {
    parts.forEach(function (p) {
      var el = body.querySelector(p[0]);
      if (el) el.style.fontSize = s == null ? '' : (p[1] * s).toFixed(3) + 'rem';
    });
  }
  function imgHeight() {
    if (!img.naturalWidth) return 0;
    /* reserve the image's height before it has finished loading */
    if (!img.style.aspectRatio) img.style.aspectRatio = img.naturalWidth + ' / ' + img.naturalHeight;
    return img.getBoundingClientRect().height;
  }
  function fits(h) {
    return body.getBoundingClientRect().height <= h + 0.5 && body.scrollWidth <= body.clientWidth + 1;
  }
  function fit() {   /* true once the text has its final size */
    setScale(null);
    if (getComputedStyle(box).flexDirection === 'column') return true;  /* phones: stacked, CSS sizes */
    var h = imgHeight();
    if (!h) return false;
    var lo = MIN, hi = MAX;
    for (var i = 0; i < 14; i++) {
      var mid = (lo + hi) / 2;
      setScale(mid);
      if (fits(h)) lo = mid; else hi = mid;
    }
    setScale(lo);
    return true;
  }
  function reveal() {
    if (shown) return;
    shown = true;
    box.classList.remove('rh-fitting');
  }
  /* Web fonts change text width, so fit only with the real ones in place.
     The banner's own faces are requested now (their @font-face rules come from
     stylesheets in <head>, which are loaded before this script runs) and
     checked each frame; icon fonts elsewhere on the page are not waited for. */
  var fontSpecs = ['.rh-tag', '.rh-title a', '.rh-authors'].map(function (q) {
    var el = body.querySelector(q);
    if (!el) return null;
    var cs = getComputedStyle(el);
    return [cs.fontStyle + ' ' + cs.fontWeight + ' 16px ' + cs.fontFamily, el.textContent];
  }).filter(Boolean);
  var canCheck = !!(document.fonts && document.fonts.check && document.fonts.load);
  if (canCheck) fontSpecs.forEach(function (f) { document.fonts.load(f[0], f[1]).catch(function () {}); });
  function fontsLoaded() {
    if (!canCheck) return true;
    try {
      return fontSpecs.every(function (f) { return document.fonts.check(f[0], f[1]); });
    } catch (e) { return true; }
  }
  function poll() {   /* each frame until the image's size and the fonts are known */
    if (shown) return;
    if (fontsLoaded() && fit()) reveal(); else requestAnimationFrame(poll);
  }
  poll();
  setTimeout(function () { fit(); reveal(); }, 1500);   /* never stay hidden longer, even if the image or a font fails */
  img.addEventListener('error', function () { fit(); reveal(); });
  var queued = false;
  function refit() {   /* after a resize or a late font/image: fit again, and show only when ready */
    if (queued) return;
    queued = true;
    requestAnimationFrame(function () {
      queued = false;
      if (fit() && fontsLoaded()) reveal();
    });
  }
  img.addEventListener('load', refit);
  window.addEventListener('resize', refit);
  window.addEventListener('load', refit);
  if (document.fonts) {
    if (document.fonts.ready) document.fonts.ready.then(refit);
    document.fonts.addEventListener && document.fonts.addEventListener('loadingdone', refit);
  }
})();
</script>

<h2 class="home-section"><a href="{{ '/news/' | relative_url }}" style="color: inherit;">News</a></h2>
{% include news.liquid limit=true %}

<h2 class="home-section">About BISPL</h2>

**BISPL** —the Bio Imaging, Signal Processing, and Machine Learning Lab at KAIST AI — is led by [Prof. Jong Chul Ye](/professor/), an IEEE Fellow. Our research spans **theory & reinforcement Learning (RL) for diffusion/flow Models, LLMs & agentic AI, vision-language-action (VLA) Models, world models, computer vision, AI for science & healthcare, and medical imaging**. 

Across these areas, we seek to uncover the mathematical beauty and fundamental principles  of modern AI and translate them into real-world impact. We ask not only how AI works, but why it works, developing new theories and algorithms from challenging practical problems. Building on deep expertise in **biomedical imaging, signal processing, inverse problems, and machine learning**, we turn real-world applications into sources of fundamental insight—and fundamental advances into transformative technologies.




Explore our [people](/people/), [publications](/publications/), and [latest news](/news/).
