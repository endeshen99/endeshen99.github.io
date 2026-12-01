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

<div class="project-log" markdown="1">

#### December 1, 2026

I ran the simple pick-and-place task, picking up the orange cube and placing it on the black tape, and benchmarked it with different LLM endpoints, with and without the pointing tool.

| Policy      | Bare                            | With pointing                 |
| ----------- | ------------------------------- | ----------------------------- |
| Fable 5.2   | 1/1, 30 calls, 9 min            | not run yet                   |
| GPT-6 Astra | 0/2, one partial                | 1/1, 23 calls, 2 min          |
| Gemini ER 2 | 0/1, declared done empty-handed | errored, finger onto the cube |

#### November 30, 2026

##### The plan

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

##### The LLM agent control loop

I set up a server and client that let LLMs control the Franka arm, and built a pointing (image annotation) tool, the kind of tool that Anthropic's report found helpful. I then used this harness to complete a simple pick-and-place task with the orange cube.

<div style="display: flex; gap: 0.75rem; overflow-x: auto; scroll-snap-type: x proximity; padding: 0.5rem 0.25rem; margin-top: 1rem;">
  <div style="flex: 0 0 260px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_cube_1.jpg" sizes="260px" class="img-fluid rounded z-depth-1" zoomable=true alt="The Franka gripper hovering open above a small orange cube on a wooden table." %}
  </div>
  <div style="flex: 0 0 260px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_cube_2.jpg" sizes="260px" class="img-fluid rounded z-depth-1" zoomable=true alt="The gripper lowered over the orange cube, fingers closing on it." %}
  </div>
  <div style="flex: 0 0 260px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_cube_3.jpg" sizes="260px" class="img-fluid rounded z-depth-1" zoomable=true alt="The arm carrying the orange cube in its gripper above the table." %}
  </div>
  <div style="flex: 0 0 260px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_cube_4.jpg" sizes="260px" class="img-fluid rounded z-depth-1" zoomable=true alt="The gripper holding the orange cube just above a small strip of black tape on the table." %}
  </div>
  <div style="flex: 0 0 260px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_cube_5.jpg" sizes="260px" class="img-fluid rounded z-depth-1" zoomable=true alt="The orange cube set down on the black tape, still between the gripper fingers." %}
  </div>
</div>
<div class="caption">Fable commanding the Franka to pick up the cube and place it on top of the black tape</div>

#### November 29, 2026

##### Derisking the hardware

I implemented the teleoperation code on top of franky / libfranka. I teleoperated the arm through the full pour-over, end to end, with an Oculus Quest, so the hardware is capable of this challenging task. The full teleoperation code is in [franka-stack](https://github.com/endeshen99/franka-stack).

<div style="display: flex; align-items: flex-start; gap: 0.75rem; overflow-x: auto; scroll-snap-type: x proximity; padding: 0.5rem 0.25rem; margin-top: 1rem;">
  <div style="flex: 0 0 280px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_teleop.jpg" sizes="280px" class="img-fluid rounded z-depth-1" zoomable=true alt="A white Franka robot arm mounted on a wooden table, reaching over a black mat that holds a pour-over dripper with a paper filter, a mug, a coffee scoop, and a black gooseneck kettle, with a can of ground coffee beside it." %}
    <div class="caption">The workspace</div>
  </div>
  <div style="flex: 0 0 280px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_pouring.jpg" sizes="280px" class="img-fluid rounded z-depth-1" zoomable=true alt="The Franka arm holding a black gooseneck kettle and pouring a thin stream of water into a dark mug on a black mat, next to a white pour-over dripper, a paper filter, and a bowl of ground coffee with a scoop." %}
    <div class="caption">Franka pouring water out of the kettle</div>
  </div>
  <div style="flex: 0 0 280px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_first_cup.jpg" sizes="280px" class="img-fluid rounded z-depth-1" zoomable=true alt="A mug of brewed coffee on a black mat beside a dripper holding a used paper filter and wet grounds, a bowl of ground coffee with a scoop, the black gooseneck kettle, and coffee grounds spilled across the mat." %}
    <div class="caption">The first cup of pour-over made by the Franka. It tastes watery and ground coffee is spilled, but not bad for a first cup!</div>
  </div>
</div>

</div>
