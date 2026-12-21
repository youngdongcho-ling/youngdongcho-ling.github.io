---
layout: page
title: presentations
permalink: /presentations/
description:
nav: true
nav_order: 3
---
<style>
  html[data-theme="dark"] .publications abbr.badge[style*="ddd6fe"] { background-color: #4c3f91 !important; }
  html[data-theme="dark"] .publications abbr.badge[style*="c6f0d8"] { background-color: #2e6b4a !important; }
  html[data-theme="dark"] .publications abbr.badge[style*="fde0c5"] { background-color: #8a4b1f !important; }
  html[data-theme="dark"] .publications abbr.badge[style*="dbe4f0"] { background-color: #3d5068 !important; }
  html[data-theme="dark"] .publications abbr.badge,
  html[data-theme="dark"] .publications abbr.badge a { color: #f0f0f0 !important; }
</style>

<h3 style="color: var(--global-theme-color); margin-top: 2em;">Refereed</h3>
<div class="publications">
{% bibliography --file presentations --query @*[talk_type=refereed]* %}
</div>


<h3 style="color: var(--global-theme-color); margin-top: 1em;">Invited</h3>
<div class="publications">
{% bibliography --file presentations --query @*[talk_type=invited]* --group_by none %}
</div>
