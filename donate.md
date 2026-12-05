---
title: Donate
permalink: /donate/
layout: default
sitemap: false
---

<div class="gplay-hidden">
The donations page moved to <a href="https://depau.eu/donate/">depau.eu/donate</a>.
</div>

<script>
  // No redirect for the Google Play build: it must not lead to donations.
  if (!new URLSearchParams(location.search).has("gplay")) {
    location.replace("https://depau.eu/donate/");
  }
</script>
