---
layout: page
title: Description of this torquoselectivity project
description: yea
importance: 2
# Optional, uncomment to use:
# img: assets/img/cover.png       # thumbnail shown on the project card
# github: https://github.com/...  # adds a GitHub icon to the card
---

So I realized I didn't provide ANY information with the data dump. So this is a very vibecoded project (thanks, Claude), so please bear with me on that. Anyways, I am optimizing geometries with r2SCAN-3c and calculating single-point energies with ωB97X-D3/def2-TZVP, RIJCOSX. I'm using 16 cores for this. After getting the energy values, I'm using the Morpheus Python library to calculate Sterimol parameters and using JANPA to get NPA charges. After this, (hopefully) I'll be able to use this data to create a regression.
