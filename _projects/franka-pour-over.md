---
layout: page
title: Franka pour-over project
description: Teaching a Franka arm to make pour-over coffee. A running log of the project.
img: assets/img/projects/franka_pour_over_teleop.jpg
importance: 1
related_publications: false
---

<!-- TODO: one or two sentences on the goal and the setup (robot, policy, what counts as success). -->

<!-- Newest first. Copy the block below for each new entry:

#### Month D, YYYY

What changed, what worked, what didn't.

To add a photo:
{% raw %}{% include figure.liquid loading="lazy" path="assets/img/franka_pour_over_1.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="..." %}{% endraw %}

To add a video:
{% raw %}{% include video.liquid path="assets/video/franka_pour_over_1.mp4" class="img-fluid rounded z-depth-1" controls=true autoplay=false %}{% endraw %}
-->

#### November 30, 2026

Decomposing the pour-over task and adding benchmarks. The task splits into six subtasks:

- Place the dripper on the mug
- Place a filter paper in the dripper
- Scoop grounds into the filter
- Switch the kettle on
- Pour: lift the kettle, bloom, main pour, return the kettle
- Remove the dripper

Baselines to measure on each subtask, with no fine-tuning:

- Teleoperation
- π0.5 / GR00T N1.7
- Astra / Fable

#### November 29, 2026

Implemented the teleoperation code on top of franky / libfranka. I teleoperated the arm through the full pour-over, end to end, with an Oculus Quest, so the hardware is capable of this challenging task. The full teleoperation code is in [franka-stack](https://github.com/endeshen99/franka-stack).

<div style="max-width: 520px; margin: 1rem auto;">
  {% include figure.liquid loading="eager" path="assets/img/projects/franka_pour_over_teleop.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A white Franka robot arm mounted on a wooden table, reaching over a black mat that holds a pour-over dripper with a paper filter, a mug, a coffee scoop, and a black gooseneck kettle, with a can of ground coffee beside it." %}
  <div class="caption">The workspace</div>
</div>

<div style="max-width: 520px; margin: 1rem auto;">
  {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_pouring.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The Franka arm holding a black gooseneck kettle and pouring a thin stream of water into a dark mug on a black mat, next to a white pour-over dripper, a paper filter, and a bowl of ground coffee with a scoop." %}
  <div class="caption">Franka pouring water out of the kettle</div>
</div>

<div style="max-width: 520px; margin: 1rem auto;">
  {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_first_cup.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A mug of brewed coffee on a black mat beside a dripper holding a used paper filter and wet grounds, a bowl of ground coffee with a scoop, the black gooseneck kettle, and coffee grounds spilled across the mat." %}
  <div class="caption">The first cup of pour-over made by the Franka. It tastes watery and ground coffee is spilled, but not bad for a first cup!</div>
</div>
