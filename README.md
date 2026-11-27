# 3D Box Stacking

A 3D box-handling training game played with your hands through the webcam. Walk around the room, pick up the boxes with both hands, turn them the right way round and stack them in the build zone exactly like the see-through plan shows, following the stacking rules.

**Play:** https://hubarahman2001-lab.github.io/3d-box-stacking/

## What it's for

A training game for people who pick up and stack boxes. Trainees practise handling boxes the right way: picking the right box, turning it the right way round and stacking it in the right place and order. Every mistake is explained on the spot, and each round ends with a score so people can practise and improve.

## How to play

Stand about **one big step back (1–1.5 m)** from the laptop, ideally with the laptop raised to chest height, so the camera sees you from the waist up. When the game starts it shows a **Get ready** card: hold both open hands in front of your chest and keep still for a moment. The game measures your reach, so your hands can reach the whole screen from where you stand. Press 📏 **Re-measure** (or C) if someone else takes over or you move.

- **Lift:** point at a box you can reach and two hand outlines appear on its sides. Put your hands there, then squeeze in.
- **Carry:** the box goes where you point. It turns with you as you walk.
- **Turn the box:** tilt your hands like a steering wheel to **tip** it over, or push one hand towards the screen to **spin** it. Bring your hands back level before the next turn. The hint at the top tells you which way, for example "tilt your hands to the RIGHT" or "push your LEFT hand towards the screen".
- **Put down:** move your hands apart. Over a glowing spot in the plan it clicks into place.
- **Walk:** point at a box that's too far away and hold still, or carry a box and hold it over the build zone. A ring fills up and you walk there.
- **Turn yourself:** put your hands in the **TURN** zones at the left or right edge of the screen.
- **Yellow arrow:** when what you need isn't on screen, hold your hands on it to go to the next box, or to the spot the box you're carrying goes in.
- **Pause:** ❚❚ at the top, or P / Esc. 🔊 / M turns the sound off.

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
| ⬆️ This side up | Putting a box down on its side or upside down |
| 🏷️ Label facing out | Putting a box down with its label not facing out of the stack |
| 🏋️ Heavy boxes low | Putting a box on top of a lighter box |
| 🍷 Nothing on fragile | Putting anything on top of a fragile box |
| 🧱 Bottom up | Starting a layer before the one under it is finished |
| 📍 Right spot | Putting a box on a spot meant for a different box |

Each plan lists its rules in the corner of the screen. A mistake shows a ⚠️ message saying what went wrong. A box on the right spot but the wrong way round gets a red outline and doesn't count until it's picked up, turned and put back. A box on the wrong spot is moved out of the build zone.

Seven plans, in order: the Tutorial, then Wall, Tower, Pyramid, L-shape, Cube and Big pyramid. They start easy, with only a few rules and fewer boxes starting the wrong way round, and add more as they go. The tutorial walks through every move step by step.

## Results

Trainees type their name in the menu. Each finished plan gives:

- **Stars:** ★★★ no mistakes, ★★☆ one or two, ★☆☆ three or more.
- **Time**, and a personal best: the fastest build with no mistakes.
- **A list of the mistakes**, with a tip for each one.

Everything is saved on the laptop. **📋 Results** in the menu shows a trainee's past rounds (or everyone's, if no name is typed), and can clear them.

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
- `DWELL`: how long to hold still to walk somewhere. `TURN_EDGE`: how wide the turn zones are.

## Privacy

Everything runs on your device. The camera picture is never recorded or sent anywhere. Only your hands' outline is shown on screen. The camera is switched off when you go back to the menu. Names, results and the sound setting are stored in the browser on that laptop only.

Hand tracking uses MediaPipe, and the 3D room uses three.js.
