---
layout: page
title: Torquoselectivity stuff data dump (so far)!!!
description: work in progress
importance: 1
# Optional, uncomment to use:
# img: assets/img/cover.png       # thumbnail shown on the project card
# github: https://github.com/...  # adds a GitHub icon to the card
---

I am running calculations on 108 substituents for their $$\Delta\Delta G$$ for inward vs. outward rotation so I can combine these with their Sterimol parameters (measuring steric bulk) and their NPA values (quantifying electron-withdrawing ability) and look for a trend or fit them to a regression. Here is data on the $$\Delta\Delta G$$ values for 68/108 substituents.

liquid
  <table class="table table-sm">
    <thead><tr>{% for col in site.data.ddg_preview_1[0] %}<th>{{ col[0] }}</th>{% endfor %}</tr></thead>
    <tbody>
    {% for row in site.data.ddg_preview_1 %}
      <tr>{% for col in row %}<td>{{ col[1] }}</td>{% endfor %}</tr>
    {% endfor %}
    </tbody>
  </table>
