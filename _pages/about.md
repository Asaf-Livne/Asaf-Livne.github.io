---
layout: about
title: About
permalink: /

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular

selected_papers: false # rendered in the body below (the theme's heading links to a /publications/ page this site doesn't have)
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # rendered in the body below (the theme's heading links to a /news/ page this site doesn't have)
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

I'm a PhD candidate in Electrical Engineering at Tel Aviv University, advised by [Prof. Shai Avidan](https://www.eng.tau.ac.il/~avidan/). My research revolves around generative image and video models, focusing on diffusion and flow models.

<style>
  /* Light-blue links (theme default is purple in light mode, cyan in dark mode). */
  :root {
    --global-theme-color: #3d9ae2;
    --global-hover-color: #3d9ae2;
  }
  html[data-theme="dark"] {
    --global-theme-color: #6db8f2;
    --global-hover-color: #6db8f2;
  }
  @media (min-width: 576px) {
    .profile {
      width: 25%;
    }
  }
</style>

<div style="clear: both"></div>

## News

{% include news.liquid limit=true %}

## Publications

<div class="publications">
{% bibliography --group_by none %}
</div>

<div id="pz-overlay" hidden><img alt="Full-resolution figure"></div>

<style>
  .preview-zoom { cursor: zoom-in; }
  /* Icon links for papers (arXiv / BibTeX / code / project page), styled like the lab website. */
  .publications .links { display: flex; gap: 0.5rem; flex-wrap: wrap; }
  .publications .links a.pub-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 2rem;
    height: 2rem;
    font-size: 0.95rem;
    color: var(--global-theme-color);
    background: color-mix(in srgb, var(--global-theme-color) 12%, transparent);
    border-radius: 6px;
    cursor: pointer;
    text-decoration: none;
    transition: background 150ms ease, color 150ms ease;
  }
  .publications .links a.pub-icon:hover {
    background: var(--global-theme-color);
    color: #fff;
    text-decoration: none;
  }
  #pz-overlay {
    position: fixed;
    inset: 0;
    z-index: 2000;
    display: flex;
    align-items: center;
    justify-content: center;
    background: color-mix(in srgb, var(--global-bg-color) 88%, transparent);
    cursor: zoom-out;
    opacity: 0;
    transition: opacity 300ms ease;
  }
  #pz-overlay[hidden] { display: none; }
  #pz-overlay.pz-open { opacity: 1; }
  #pz-overlay img {
    width: min(900px, 65vw);
    height: auto;
    max-height: 65vh;
    object-fit: contain;
    background: #fff;
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.18);
    border-radius: 4px;
    transform-origin: 0 0;
  }
  #pz-overlay img.pz-anim { transition: transform 300ms cubic-bezier(0.2, 0, 0.2, 1); }
</style>

<script>
  (function () {
    var overlay = document.getElementById("pz-overlay");
    var big = overlay.querySelector("img");
    var thumb = null;
    var busy = false;

    /* Transform that maps the big image's box onto the thumbnail's box. */
    function toThumb() {
      var a = thumb.getBoundingClientRect();
      var b = big.getBoundingClientRect();
      return "translate(" + (a.left - b.left) + "px," + (a.top - b.top) + "px) scale(" + a.width / b.width + "," + a.height / b.height + ")";
    }

    function open(t) {
      if (busy) { return; }
      busy = true;
      thumb = t;
      big.src = t.getAttribute("data-full");
      var ready = big.decode ? big.decode() : Promise.resolve();
      ready.catch(function () {}).then(function () {
        overlay.hidden = false;
        big.classList.remove("pz-anim");
        big.style.transform = toThumb();
        thumb.style.visibility = "hidden";
        void big.offsetWidth;
        big.classList.add("pz-anim");
        overlay.classList.add("pz-open");
        big.style.transform = "none";
        setTimeout(function () {
          /* Drop the transform entirely so the final view is rasterized at true size (sharp). */
          big.classList.remove("pz-anim");
          big.style.transform = "";
          busy = false;
        }, 320);
      });
    }

    function close() {
      if (busy || overlay.hidden) { return; }
      busy = true;
      big.classList.add("pz-anim");
      void big.offsetWidth;
      big.style.transform = toThumb();
      overlay.classList.remove("pz-open");
      setTimeout(function () {
        overlay.hidden = true;
        big.classList.remove("pz-anim");
        big.style.transform = "";
        big.removeAttribute("src");
        if (thumb) { thumb.style.visibility = ""; }
        busy = false;
      }, 320);
    }

    document.addEventListener("click", function (e) {
      var t = e.target.closest("img.preview-zoom");
      if (t && overlay.hidden) { open(t); return; }
      if (!overlay.hidden) { close(); }
    });
    document.addEventListener("keydown", function (e) { if (e.key === "Escape") { close(); } });
    window.addEventListener("scroll", function () { if (!overlay.hidden) { close(); } }, { passive: true });
  })();
</script>
