**Live → [https://hubarahman2001-lab.github.io/3d-box-stacking/](https://hubarahman2001-lab.github.io/3d-box-stacking/)** (goes live once the repo is public and GitHub Pages is on)

# 3D Box Stacking

A 3D box-handling training game played with your hands through the webcam. Walk around the room, pick up the boxes with both hands, turn them the right way round and stack them in the build zone exactly like the see-through plan shows, following the stacking rules.

**Play:** https://hubarahman2001-lab.github.io/3d-box-stacking/

## What it's for

A training game for people who pick up and stack boxes. Trainees practise handling boxes the right way: picking the right box, turning it the right way round and stacking it in the right place and order. Every mistake is explained on the spot, and each round ends with a score so people can practise and improve.

## How to play

Play **standing** (about one big step back, so the camera sees your face and both hands) or **sitting** at the laptop. When the game starts it shows a **Get ready** card: look at the screen and hold both open hands in front of your chest for a moment. That's your "standing still" position. **↻ Re-measure** (or C) does it again, for example if you sit down or move.

You move like in real life:

- **Walk forward:** walk on the spot (standing), or lean in towards the laptop (sitting). Stepping in also works.
- **Walk back:** step or lean back.
- **Turn:** turn your head left or right. Look straight at the screen again to stop.
- **Lift:** put your hands on both sides of a box you can reach (outlines show where), then squeeze in, like gripping a real box.
- **Carry:** the box stays between your hands and comes with you as you walk.
- **Turn the box:** twist it with your hands. Tilt them like a steering wheel to **tip** it over, or push one hand towards the screen to **spin** it. The box follows your hands and clicks round a quarter turn. Bring your hands back level before the next turn. The hint at the top says which way.
- **Put down:** hold it over its glowing spot and move your hands apart. Then drop your hands for a moment before reaching for the next box, so nothing gets picked up by mistake.
- **Yellow arrow:** when the next box (or the spot for the box you carry) isn't on screen, an arrow at the edge shows which way to turn.
- **Pause:** The pause button at the top, or P / Esc. The speaker button or M turns the sound off.

Mouse instead of camera: hold on a box to carry it, Q / E or the mouse wheel to spin it, Z / X to tip it, click a far box or the yellow arrow to walk to it, W A S D or the arrow keys to walk and turn. On a touch screen, hold the box with one finger and tap the Tip / Spin buttons with another.

## The boxes and the rules (examples for now)

The boxes are cardboard boxes with "this way up" arrows on the sides, a white label on the front with the type and weight, and a glass sign on fragile ones. The see-through plan shows each box exactly the right way round.

The game comes with **example** box types and rules. Replace them with your company's real ones (see "Changing it" below):

| Box | Weight |
| --- | --- |
| Heavy | 20 kg |
| Medium | 10 kg |
| Light | 4 kg |
| Fragile | 3 kg |

| Rule | What counts as a mistake |
| --- | --- |
| This side up | Putting a box down on its side or upside down |
| Label facing out | Putting a box down with its label not facing out of the stack |
| Heavy boxes low | Putting a box on top of a lighter box |
| Nothing on fragile | Putting anything on top of a fragile box |
| Bottom up | Starting a layer before the one under it is finished |
| Right spot | Putting a box on a spot meant for a different box |

Each plan lists its rules in the corner of the screen. A mistake shows a warning message saying what went wrong. A box on the right spot but the wrong way round gets a red outline and doesn't count until it's picked up, turned and put back. A box on the wrong spot is moved out of the build zone.

Seven plans, in order: the Tutorial, then Wall, Tower, Pyramid, L-shape, Cube and Big pyramid. They start easy, with only a few rules and fewer boxes starting the wrong way round, and add more as they go. The tutorial walks through every move step by step.

## Results

Trainees type their name in the menu. Each finished plan gives:

- **Stars:** ★★★ no mistakes, ★★☆ one or two, ★☆☆ three or more.
- **Time**, and a personal best: the fastest build with no mistakes.
- **A list of the mistakes**, with a tip for each one.

Everything is saved on the laptop. **Results** in the menu shows a trainee's past rounds (or everyone's, if no name is typed), and can clear them.

## Running it

It is one file, `index.html`. The camera only works when the page is opened from a web address (for example GitHub Pages) or from localhost, in Chrome or Edge on a laptop.

## Changing it

Everything is at the top of the script in `index.html`, in the block marked **EXAMPLE box types and rules**:

- `TYPES`: the box types. `key` is the letter used in the plans, `name` and `kg` are printed on the box, `fragile: true` adds the glass sign.
- `RULES`: the wording of each rule (`text`, shown during play) and its tip (shown on the results screen).
- `LEVELS`: the plans, in the order they are played.
  - `layers`: one entry per layer, bottom layer first. A layer is either one row of box letters, `['H', 'H', 'M']`, or several rows front to back, `[['H', 'H'], ['M', '.']]`, where `.` means no box.
  - `rules`: which rules the plan checks (`order` and `wrongSpot` always apply).
  - `tipped`: the share of boxes that start the wrong way round.
  - `extra`: spare boxes that aren't in the plan.
- `TUTORIAL`: the tutorial's plan.

Controls:

- `ROT_TILT`, `ROT_SPIN`, `ROT_HOLD`: how far to tilt your hands, how far to push one hand forward, and how long to hold it, to turn the box.
- `SQUEEZE`, `GRIP_TIME`, `RELEASE_APART`: how much to squeeze to lift, how long before it lifts, and how far apart to move your hands to put it down.
- `REACH_X`, `REACH_Y`, `CALIB_TIME`: how much hand movement covers the screen, and how long to hold still on the Get ready card.
- `REGRAB_WAIT`, `REGRAB_AWAY`: after putting a box down, how long before you can lift again, and how long your hands must be off the box first.
- `TURN_DEAD`, `TURN_FULL`: how far to turn your head to start turning, and to turn at full speed.
- `BOB_START`, `BOB_FULL`, `BOB_KEEP`: how much your head must bob when you walk on the spot, and how long you keep walking after you stop.
- `LEAN_IN`, `LEAN_BACK` (and the `_FULL` ones): how far to lean or step in / back to walk forward / back.

## Privacy

Everything runs on your device. The camera picture is never recorded or sent anywhere. Only your hands' outline is shown on screen. The camera also finds your face (just its position, to see you walk and turn); nothing about it is kept. The camera is switched off when you go back to the menu. Names, results and the sound setting are stored in the browser on that laptop only.

Hand and face tracking use MediaPipe, and the 3D room uses three.js.

## Copyright

© 2026 Huba Rahman. All rights reserved. Do not copy, reuse or sell.

This is not open source. See [LICENSE](LICENSE).
