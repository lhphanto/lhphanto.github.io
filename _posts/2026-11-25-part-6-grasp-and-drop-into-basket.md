---
title: "[build my robot] Part 6: Grasping a Box and Dropping It into a Basket"
part: 6
excerpt: "The XLeRobot's left arm now picks a box off my desk and drops it into a basket: SlimSAM and Contact-GraspNet on the stereo camera, model-checked plans, and one supervised step per text prompt through an MCP server."
date: 2026-11-25
categories:
  - xlerobot
tags:
  - robotics
  - build-log
  - computer-vision
  - manipulation
  - grasping
  - llm-agents
toc: true
toc_sticky: true
---

{% include series-nav.html %}

<figure>
  <video controls playsinline preload="metadata"
         poster="{{ '/assets/videos/xlerobot_grasp_basket.jpg' | relative_url }}"
         style="width: 100%;">
    <source src="{{ '/assets/videos/xlerobot_grasp_basket.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>The left arm picks up a juice box and drops it into the basket (40× speed). On top is the terminal: I type short prompts like "go approach" and "go close", and Claude Code runs each step on the robot.</figcaption>
</figure>

After [mapping the living room]({% post_url 2026-11-13-part-5-stereo-slam-living-room %}),
I went back to the arms. The goal for this stage was simple to say: the robot looks at the
desk, picks up an object and drops it into a basket next to it. The object is a standing
juice box (about 3.3 × 4.9 × 13.6 cm), the basket is a black wastebasket.

It works now. The robot has done it four times under supervision, and the last two runs
needed no position corrections from me. Each motion still waits for my go; this post is
about how it works and what went wrong on the way.

The code is in [`build_xlerobot`](https://github.com/lhphanto/build_xlerobot):
the robot server in
[`xlerobot_mcp/`](https://github.com/lhphanto/build_xlerobot/tree/main/xlerobot_mcp) and the
skill in [`grasp/`](https://github.com/lhphanto/build_xlerobot/tree/main/grasp).

## How I drive the robot: an MCP server and text prompts

I don't control the arm with a teleop script or a trained policy. The robot runs an
[MCP](https://modelcontextprotocol.io/) server, and an agent (Claude Code, in my terminal)
calls its tools. I type what I want, the agent picks the tools, and the server decides
whether the request is allowed.

The server exposes small, checked tools rather than raw servo writes:

- **Camera:** `camera_snapshot` returns a side-by-side stereo frame.
- **Neck:** `neck_hold` and small `nudge_joint` steps.
- **Arm holding:** `left_arm_hold` turns torque on at the current pose, or off.
- **Reach:** `preview_left_reach` / `move_left_reach` move the gripper to a point in the arm's
  frame, with an approach angle and a jaw direction. The move only runs with the hash of a
  preview, so the agent can't execute something it didn't inspect first.
- **Gripper:** `left_gripper_open` and `left_gripper_close`. The close stops at contact, then
  squeezes up to 24 ticks further.

Every motion tool checks the joints against their limits, refuses moves of more than 400
ticks (about 35°) per joint, and refuses if the arm isn't where the caller says it is. That
last check catches stale plans: if anything moved the arm, the request fails instead of
moving from the wrong place.

My standing rules for the agent: nothing moves without my explicit go, safety gates are
never bypassed, and torque goes off only while I'm holding the arm.

## The skill, step by step

The arm has five joints plus the gripper. It can't reach every point at every angle, so a
lot of the work is in choosing grasps and moves it can actually do.

### 1. See the object

The camera on the neck is the
[calibrated stereo fisheye]({% post_url 2026-11-09-part-4-calibrate-stereo-fisheye-camera %}).
A separate camera-to-arm calibration, from an ArUco marker on the gripper in 8 poses
(mean residual 8.5 mm), turns camera points into the arm's frame: x forward, y left, z up.
It's only valid with the neck at the pose it was calibrated in, so every depth measurement
first checks the neck is within 6 ticks of it.

Before looking, the arm moves to a **ready pose** out of the camera's view of the desk. Then:

- **[SlimSAM](https://huggingface.co/Zigeng/SlimSAM-uniform-50)**, a compressed Segment
  Anything model, outlines the box from one or two clicks on the image (about 4 s on CPU).
- **Stereo depth** turns the masked pixels into about 8,000 3D points. A plane fit gives the
  desk height, and the points give the box's top, height and footprint.

### 2. Choose a grasp

**[Contact-GraspNet](https://github.com/elchun/contact_graspnet_pytorch)** (the PyTorch
port, on CPU, about 12 s) proposes 30 or so grasps on the point cloud. It assumes a Franka
Panda gripper, so I filter its grasps to what the SO101 can do:

- close to **top-down** (within 20° of straight down),
- jaws open enough for the box (the SO101 opens about 88 mm),
- reachable by the arm model.

Of the 30, usually 7–11 survive. Then I prefer the grasp nearest the middle of the box's
footprint over the highest score: on one run the best-scored grasp sat on a corner.

### 3. Plan the moves

The planners use the SO101 model with inverse kinematics. A top-down grasp is described by
three things: the gripper point (at the fingertips), how far the gripper **leans** from
straight down, and the **jaw line** (the direction the jaws close along).

`plan_grasp.py` picks the smallest lean (15–45°) for which the hover point, 5 cm above the
grasp, and the grasp itself are both reachable, then chains moves from the current pose so
that no joint moves more than 380 ticks per step. A typical grasp plan:

1. approach in 4–5 steps to the **hover**,
2. **open**,
3. **descend** 5 cm,
4. **close** to contact and squeeze, then **re-squeeze**.

`plan_basket.py` then plans the rest from the closed grip: a 4 cm **test lift**, lifts until
the box clears the basket rim, a **carry** in three steps, **lower** into the basket,
**open**, lift the empty gripper and a camera **view** of the basket.

### 4. One step per go, with a camera check after each

`grasp/step.py` runs a range of plan steps when I say go ("go approach", "go descend",
"go lift and carry"). Before each move it previews again from the live joint positions,
then executes. After each move it takes a snapshot and compares where the box is with where
the plan expects it:

- **OK**: within 3 cm.
- **CHECK**: seen somewhere else. The run stops and waits for me.
- **UNSEEN**: the arm hides the box from the camera. That's normal during the descent, so it
  doesn't stop the run.

Between ranges I look at the robot myself and can correct it in plain words: "go right
15 mm", "go retract 3 cm", "swing 5° further". The agent turns those into a small planned move
that keeps the lean and the jaw line.

## Four runs

| Run | Result | What I had to do |
|---|---|---|
| Nov 23 | Success on the second try | The first grip was too weak (a grip push of 4 ticks) and dropped the box; the second (9 ticks) carried it. |
| Nov 24 | Success | Three corrections: 15 mm right at the hover; over the basket, swing back and retract 5 cm. |
| Nov 25, afternoon | Success | None. But the box twisted and slipped in the jaws during the carry. |
| Nov 25, evening | Success | None. Deeper grip and a second squeeze held the box all the way. The video above is this run. |

A run takes 20–30 minutes, most of it me watching and typing go. (The video is sped up 40×.) Shoulder
temperature peaked at 49 °C on the first day and 33–34 °C on the last.

## Lessons learned

### 1. A held box hangs straight down

**Problem:** On November 24 the carry put the box about 6 cm too far out, and I had to pull
it back over the basket by hand twice.

**Cause:** The planner assumed the box sticks out of the jaws along the gripper's 30–40°
lean. The camera showed otherwise: gripped near its top, the box pivots in the jaws and
hangs straight down below the gripper.

**Fix:** The planners model the box hanging vertically. The next two runs went straight
over the basket.

### 2. Grip deep enough

**Problem:** With the gripper point 2 cm below the top, the jaws held only the top 2 cm of
a 13.6 cm box. The other 11.6 cm worked as a lever, and the box twisted out during the carry.

**Fix:** Grip 3.5 cm below the top and squeeze twice. For a tall object, grip depth mattered
more than squeeze strength.

### 3. Every close replaces the previous squeeze

**Problem:** I asked for "two more ticks" of squeeze, and the grip got weaker. The
holding load dropped from 64 to 24.

**Cause:** Each close re-contacts the box and sets the goal *squeeze* ticks past the new
contact. A 2-tick close replaced the earlier 24.

**Fix:** Always re-squeeze with the full 24 ticks.

### 4. The camera can't see what the arm hides

**Problem:** The camera sits behind and above the arm. At the hover, the descent and over the
basket, the arm hides most of the box. Early checks segmented the arm, a servo or the desk
sheet instead, and stopped the run with false alarms.

**Fix:** The check tries several seed points around the expected position, ignores depth
points above the gripper (that's the arm), rejects masks wider than 12 cm and reports
UNSEEN when nothing plausible is left. There are still false CHECKs from partial masks,
so I always look at the preview image before acting on one.

### 5. Small, checked steps beat one big move

The 400-tick limit, the preview-before-move and the expected-pose check refused plenty of
requests during development, for example reaches to an object at the edge of the workspace
that needed the shoulder to move too far in one go. A loaded arm also behaves differently:
the shoulder sags a few ticks, and the arm's yaw joint can fall behind its target. The step runner now re-runs a move once
when that happens, instead of me retyping it.

## What's still missing

- **An unexplained grasp offset.** On the first two days I corrected grasps by 15–20 mm in
  the same direction; the planner now adds that as a default offset. The same untouched box
  also measured 2.4 cm apart in two frames. The likely cause is the camera-to-arm
  calibration or the gripper model, but I haven't pinned it down.
- **The basket is given by hand.** Its position is a fixed point from the November 24 run.
- **No collision checking** against the desk or the basket.
- **Only one object.** Next are blocks and then books, which is where this build was
  heading from the start.

The bigger change I'd like next is fewer gos: let the robot run a whole plan when the
camera checks pass, and stop for me only when they don't.
