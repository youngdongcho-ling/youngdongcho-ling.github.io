---
layout: page
title: presentations
permalink: /presentations/
description:
nav: true
nav_order: 3
---

<h3 style="color: var(--global-theme-color); margin-top: 2em;">Refereed</h3>
<div class="publications">
{% bibliography --file presentations --query @*[talk_type=refereed]* %}
</div>


<h3 style="color: var(--global-theme-color); margin-top: 1em;">Invited</h3>
<div class="publications">
{% bibliography --file presentations --query @*[talk_type=invited]* --group_by none %}
</div>
