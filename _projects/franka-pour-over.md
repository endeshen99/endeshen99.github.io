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

#### December 7, 2026

##### Reading the literature

I started the Franka project a little over a week ago to gain experience with real robots and to find my next research direction. Today I took a break from the arm to read some recent papers that I find exciting. I am also working with [Barry Yao](https://barry-menglong-yao.github.io/), whom I met at CoRL in Austin this year, to shape our next project, and the papers below are the ones I think will be most useful for it.

###### Simulation and world models

**[Sim-and-Real Co-Training: A Simple Recipe for Vision-Based Robotic Manipulation](https://arxiv.org/abs/2503.24361).** This paper shows that co-training with simulation can lift real-world performance, using both task-specific and task-agnostic simulation demonstrations. The experiments mostly train from scratch, so how much this applies to robot foundation models remains to be investigated. The taxonomy of the different aspects of simulation will be really helpful here: coverage, dynamics and physics, perception and rendering, actuation and inference, and so on.

**[PhysTwin: Physics-Informed Reconstruction and Simulation of Deformable Objects from Videos](https://arxiv.org/abs/2503.17973).** This paper tackles one of the hard cases for simulation, deformable objects: it builds a simulated twin of objects such as ropes and cloth from a few videos, combining a spring-mass physics model with Gaussian splatting for rendering.

**[Ctrl-World: A Controllable Generative World Model for Robot Manipulation](https://arxiv.org/abs/2510.10125).** This paper shows how a world model can be leveraged for both evaluating and training robot policies.

**[RPG: Reconstruct, Practice, Go Real](https://arxiv.org/abs/2610.02204).** With an agent in the loop writing skills in simulation, the skills transfer to real-world tasks.

###### Agents in the loop

**[Cléo: From Robot-Use To Robot-Dev Agents](https://cleo.blog).** Similar to RPG, but the trajectories are further distilled into lower-latency robot policies, which gives fast, forceful, reactive and precise control.

**[Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252).** Agents can help curate data and lift downstream performance. The experiments were mostly in simulation, with thin evidence on real robots.

**[Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents](https://arxiv.org/abs/2607.08448).** The more progressive angle, coming from LLMs and tool use: the VLA is limited to lower-level actions and motions, and a higher-level VLM calls it when it deems that necessary, which also makes retries more robust.

#### December 6, 2026

##### Re-training with the correct action statistics

**The finding.** Every fine-tune so far normalized its actions with the statistics shipped with π0.5-DROID. DROID's actions are commanded joint velocities in rad/s, with a 99th percentile of 0.45 to 0.80 per joint. Ours are joint deltas over a 200 ms step, with a 99th percentile of 0.07 to 0.14, and the correction frames, which are slow human motions, 0.01 to 0.07. So our training targets sat in the inner tenth of the normalized range, and the corrections in the inner few percent.

**The reruns.** Four runs, all 2,000 steps at batch 32, with F's recipe unless stated. The replay metric is as before, on demo frames and on four correction segments: displacement error in degrees / direction cosine / magnitude ratio.

| Run           | Change                                   | Data                | Demo frames        | Correction frames  |
| ------------- | ---------------------------------------- | ------------------- | ------------------ | ------------------ |
| No motion     | Predicting no motion at all              |                     | 1.25               | 0.46               |
| F (reference) | DROID stats                              | Demos               | 0.93 / 0.74 / 1.9x | 0.88 / 0.25 / 2.2x |
| W (reference) | DROID stats, warm start                  | Demos + corrections | 0.96 / 0.74 / 1.9x | 0.54 / 0.19 / 1.5x |
| 1             | Own stats                                | Demos               | 0.56 / 0.78 / 1.3x | 0.98 / 0.25 / 5.0x |
| 2             | Own stats                                | Demos + corrections | 0.81 / 0.72 / 1.1x | 0.31 / 0.46 / 1.0x |
| 3             | Own stats, action expert trained in full | Demos + corrections | 0.70 / 0.76 / 1.5x | 0.25 / 0.56 / 1.4x |
| 4             | Run 3 at half the learning rate          | Demos + corrections | 0.94 / 0.68 / 1.4x | 0.40 / 0.38 / 1.9x |

Run 1 is the best fit to the demos and run 3 the best overall. I evaluated run 3 on the arm: compared with the previous runs, it approached the cube much more closely, and in some cases attempted a grasp and missed.

#### December 4, 2026

##### Collecting correction data

Our best run, F, reaches the cube but hovers 25 cm above it and never closes the gripper. With 13 demos from one cube position, the policy knows the nominal path but not how to recover once it is off it, so I let the policy drive, take over when it fails, and train on the human segments, DAgger-style.

**Takeover mode.** Squeezing the Quest grip hands the arm from the policy to me, in the same teleoperation as the demos, and releasing it hands control back. Every frame is stamped with who was in control, so only the human segments become training episodes. The design borrows from RaC, Sirius and HIL-SERL.

**Correction round 1.** 13 episodes in about 30 minutes with F driving, and 11 of the 13 cubes were placed with help. The policy did the coarse reach and the carry; I did the last 10 cm, the grasp, and the release at the tape. That gave 37 human segments (205 s of human control), merged with the 13 demos into a new dataset, cube_v2.

**Run W.** Warm-starting F on cube_v2 for 1,000 steps kept the demo fit intact (0.96 vs 0.93 degrees) and cut the error on the corrected states from 0.88 to 0.54 degrees. But direction agreement on those frames did not improve (0.19 against F's 0.25). On the arm it placed 0 of 3, with a chattering gripper.

| Policy                                    | Demo frames        | Correction segments |
| ----------------------------------------- | ------------------ | ------------------- |
| No motion                                 | 1.25               | 0.46                |
| F                                         | 0.93 / 0.74 / 1.9x | 0.88 / 0.25 / 2.2x  |
| W (F warm-started on cube_v2, 1,000 steps) | 0.96 / 0.74 / 1.9x | 0.54 / 0.19 / 1.5x |

Each cell is the 8-step displacement error in degrees / direction cosine / predicted-over-recorded magnitude, from open-loop replay.

##### Building the digital cousin

To generate corrections without me at the arm, I rebuilt the station in MuJoCo: the FR3, the table plane from the real calibration with its 1.6 degree tilt, both cameras at their calibrated poses, and the cube and tape at the demo positions.

<div style="max-width: 720px; margin: 1rem auto;">
  {% include figure.liquid loading="lazy" path="assets/img/projects/real_vs_sim.jpg" sizes="720px" class="img-fluid rounded z-depth-1" zoomable=true alt="A two-by-two grid. Top row: the real shoulder and wrist camera views of the wooden table with the orange cube and the tape mark. Bottom row: the same two views rendered in MuJoCo, with the cube and tape in matching positions on a plainer table against a dark background." %}
  <div class="caption">The real station and its MuJoCo cousin from the policy's two cameras at the start of an episode. Geometry matches to the millimetre; texture, lighting and background do not.</div>
</div>

#### December 3, 2026

All runs below were trained on the 13 teleoperated demos only, before any human correction data was collected. Although this is far fewer than the recommended number of episodes, I wanted to test the fine-tuning pipeline end to end.

##### Fine-tuning of π0.5

| Run      | What it tested                                                   | Data                   | Steps | Replay error (deg)  | Result                                                 |
| -------- | ---------------------------------------------------------------- | ---------------------- | ----- | ------------------- | ------------------------------------------------------ |
| baseline | Stock openpi LoRA recipe                                         | cube_v1, 15 Hz         | 3000  | 1.03 (1.17 at 2000) | Weak fit; arm drifted up and away                      |
| D        | Freeze order: encoder frozen, LLM LoRA, action expert full       | cube_v1                | 2000  | 1.40                | Worse than baseline                                    |
| B        | 5 Hz actions                                                     | cube_v1 at 5 Hz        | 2000  | 1.42                | No help                                                |
| C        | Absolute joint targets (own stats)                               | cube_v1 absolute       | 2000  | 1.32                | No help                                                |
| E        | 5 Hz + absolute targets                                          | cube_v1 5 Hz absolute  | 2000  | 1.75                | Worst π0.5 run                                         |
| F        | Baseline at 2x learning rate (2.5e-5)                            | cube_v1                | 2000  | 0.94                | Best; on the arm it reached and hovered, never closed  |
| G        | F + encoder and action expert unfrozen                           | cube_v1                | 2000  | 0.94                | Same as F                                              |
| H        | Phase windows with subtask prompts                               | cube_v1 windows        | 2000  | 1.26                | Hurt the whole-task fit                                |

Reference points: predicting no motion scores 1.25, and zero-shot π0.5-DROID scores 17.97.

In the end, the policy learned to descend instead of flailing around like the DROID baseline. However, it has yet to learn to grab precisely and complete the full task end to end.

##### Fine-tuning of GR00T

| Run | What it tested                  | Data          | Steps | Replay error (MAE) | Result               |
| --- | ------------------------------- | ------------- | ----- | ------------------ | -------------------- |
| A1  | GR00T N1.5, projector + head    | cube_v1 GR00T | 2000  | 0.0018             | Not tested yet |
| A2  | GR00T at 5 Hz                   | 5 Hz GR00T    | 2000  | 0.0155             | Worse than A1        |
| A3  | GR00T with LLM tuned            | cube_v1       | 0     | Out of memory on 40 GB | Dropped          |

#### December 2, 2026

##### Diagnosing the embodiment flaw

The DROID dataset uses a different kind of gripper, the Robotiq 2F-85. At Mission Robotics, we only have the stock Franka gripper. This might explain the poor performance of the VLAs out of the box. Moreover, the current wrist camera cannot see the gripper, which might be really bad for fine manipulation!

<div style="max-width: 720px; margin: 1rem auto;">
  {% include figure.liquid loading="eager" path="assets/img/projects/wrist_camera_view.png" sizes="720px" class="img-fluid rounded z-depth-1" zoomable=true alt="Three moments from one rollout, at 19.1, 23.9 and 28.6 seconds. The top row is the shoulder camera, showing the arm reaching down to the table. The bottom row is the wrist camera at the same moments, showing mostly the table surface, with the gripper out of view." %}
  <div class="caption">The wrist camera cannot see the gripper when it's closed, let alone the cube that it grabs.</div>
</div>

##### Designing the new wrist camera mount

I used the current 3D-printed parts to design a new wrist mount, suited to the stock Franka gripper and the ZED Mini stereo camera.

In the spirit of narrowing the embodiment gap, I chose to abandon the Intel RealSense D405 wrist camera and upgrade to the ZED Mini, which the [DROID spec](https://droid-dataset.github.io/droid/hardware-setup/shopping-list.html) uses.

<div style="display: flex; align-items: flex-start; gap: 0.75rem; overflow-x: auto; scroll-snap-type: x proximity; padding: 0.5rem 0.25rem; margin-top: 1rem;">
  <div style="flex: 0 0 284px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/wrist_mount_sources.jpg" sizes="284px" class="img-fluid rounded z-depth-1" zoomable=true alt="A ZED Mini stereo camera in a black 3D-printed bracket, a small camera in a yellow 3D-printed mount, and a digital caliper on a wooden table." %}
    <div class="caption">The sources that inspired the design</div>
  </div>
  <div style="flex: 0 0 284px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/wrist_mount_iteration_1.png" sizes="284px" class="img-fluid rounded z-depth-1" zoomable=true alt="A 3D rendering of the first wrist camera mount design: an angled camera tray attached to a block that clamps onto the gripper." %}
    <div class="caption">Iteration #1 (<a href="{{ '/assets/stl/wrist_mount_iteration_1.stl' | relative_url }}">STL</a>)</div>
  </div>
  <div style="flex: 0 0 284px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/wrist_mount_iteration_2.png" sizes="284px" class="img-fluid rounded z-depth-1" zoomable=true alt="A 3D rendering of the second wrist camera mount design, similar to the first with the camera tray shifted." %}
    <div class="caption">Iteration #2 (<a href="{{ '/assets/stl/wrist_mount_iteration_2.stl' | relative_url }}">STL</a>)</div>
  </div>
</div>

##### Before and after

<div style="display: flex; align-items: flex-start; gap: 0.75rem; overflow-x: auto; scroll-snap-type: x proximity; padding: 0.5rem 0.25rem; margin-top: 1rem;">
  <div style="flex: 0 0 308px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/wrist_mount_before.jpg" sizes="308px" class="img-fluid rounded z-depth-1" zoomable=true alt="The old wrist camera: a small camera in a yellow 3D-printed mount on the side of the Franka hand, set back from the gripper fingers." %}
    <div class="caption">Before</div>
  </div>
  <div style="flex: 0 0 548px; scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/wrist_mount_after.jpg" sizes="548px" class="img-fluid rounded z-depth-1" zoomable=true alt="The new wrist camera: a ZED Mini stereo camera in a black 3D-printed mount under the Franka hand, angled toward the gripper fingers." %}
    <div class="caption">After</div>
  </div>
</div>

#### December 1, 2026

##### π0.5 and GR00T N1.7 benchmark

Perhaps not surprisingly, the VLAs don't work well out of the box.

<div style="max-width: 520px; margin: 1rem auto;">
  <figure>
    <img src="{{ '/assets/gif/franka_cube_policy_attempt.gif' | relative_url }}" class="img-fluid rounded z-depth-1" width="520" height="292" loading="lazy" alt="Animation of the Franka gripper starting with a finger beside the orange cube, then lifting away without the cube.">
  </figure>
  <div class="caption">GR00T's movements when prompted to pick up the cube</div>
</div>

Varying the setup didn't help here. I tried two different viewpoints, as in the DROID dataset, and inverting the video stream from the wrist camera. Both policies struggled to find the cube, and instead flailed around and grasped air.

##### LLM benchmark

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
  <div style="flex: 0 0 min(428px, 85%); scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_teleop.jpg" sizes="428px" class="img-fluid rounded z-depth-1" zoomable=true alt="A white Franka robot arm mounted on a wooden table, reaching over a black mat that holds a pour-over dripper with a paper filter, a mug, a coffee scoop, and a black gooseneck kettle, with a can of ground coffee beside it." %}
    <div class="caption">The workspace</div>
  </div>
  <div style="flex: 0 0 min(428px, 85%); scroll-snap-align: start;">
    {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_pouring.jpg" sizes="428px" class="img-fluid rounded z-depth-1" zoomable=true alt="The Franka arm holding a black gooseneck kettle and pouring a thin stream of water into a dark mug on a black mat, next to a white pour-over dripper, a paper filter, and a bowl of ground coffee with a scoop." %}
    <div class="caption">Franka pouring water out of the kettle</div>
  </div>
</div>

<div style="max-width: 520px; margin: 1rem auto;">
  {% include figure.liquid loading="lazy" path="assets/img/projects/franka_pour_over_first_cup.jpg" sizes="520px" class="img-fluid rounded z-depth-1" zoomable=true alt="A mug of brewed coffee on a black mat beside a dripper holding a used paper filter and wet grounds, a bowl of ground coffee with a scoop, the black gooseneck kettle, and coffee grounds spilled across the mat." %}
  <div class="caption">The first cup of pour-over made by the Franka. It tastes watery and ground coffee is spilled, but not bad for a first cup!</div>
</div>

</div>
