**Play it here → [https://hubarahman2001-lab.github.io/3d-box-stacking/](https://hubarahman2001-lab.github.io/3d-box-stacking/)**

# 3D Box Stacking

A 3D box-handling training game played with your hands through the webcam, or with the mouse or touch. Check each box for its colour labels, turn it round, slap on the labels that are missing, then stack the boxes in number order.

## What it's for

A training game for people who pick up and stack boxes. Trainees practise handling boxes the right way: checking its labels, turning it, putting the missing label on the right side and stacking it in the right place and order. Every mistake is explained on the spot, and each round ends with a score so people can practise and improve.

## How to play

Two ways to move, chosen in the menu. **Walk for me** (the normal one): the game walks, you handle the boxes. **I walk myself:** see below.

1. **Pick a box.** The hint says which kind comes next. Mouse or touch: click it, and you walk over and lift it. Camera: hold both hands over it until you walk there, then put your hands on its sides and squeeze in.
2. **Label table.** If a label is missing or the box is the wrong way round, you walk to the label table. Click to put it down (camera: move your hands apart).
3. **Turn it and label it** in the close-up, until both labels are on and it's the right way round.
4. **Stack it.** You walk to the build zone. Click (camera: move your hands apart) to put it on its number.

**Pause:** the button at the top, or P / Esc. M turns the sound off.

**Camera:** stand about one big step back, or sit, so it sees your face and both hands. The **Get ready** card measures your reach first. **Re-measure** (or C) does it again.

**I walk myself:** camera: turn your head to turn, walk on the spot or lean in to walk, tilt your hands to tip the box, push one hand forward to spin it. Mouse: W A S D or arrows to walk, Q / E spin, Z / X tip, R / F roll.

## Labels

Every box needs **two labels in its own colour, on two opposite sides**. Each round starts with a mix: some boxes have both, some have only one, some have none.

| Box | Label | Sides |
| --- | --- | --- |
| Heavy | Red | top + bottom |
| Medium | Orange | left + right |
| Light | Green | front + back |
| Fragile | Purple | top + bottom |

1. Lift the box and look at its sides. Missing a label? Carry it to the **label table** and put it down: the view moves in close.
2. **Turn it:** drag the box sideways or up and down, a quarter turn at a time. With the camera, hold a hand on one of the arrows (or pinch the box and drag). The four arrows round the box and the keys W A S D, Q / E, Z / X do the same.
3. **Slap it on:** drag a label from the rolls at the bottom onto the side it belongs on and let go. With the camera, hold your fingertips on a label until the ring is full, then hold it still over the side (pinching works too). Wrong colour or wrong side: the label falls off and it counts as a mistake.
4. When both labels are on and the box is the right way round, the view steps back and you can stack it.

A box with a label missing can't be stacked. **Step back** leaves the table early.

## The boxes and the rules (examples for now)

The boxes are cardboard boxes with "this way up" arrows on the sides, the name of each side, the type and weight printed on the front, and a glass sign on fragile ones. The see-through plan shows each box exactly the right way round.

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
| Front facing out | Putting a box down with its front not facing out of the stack |
| Two labels | Trying to stack a box with a label missing |
| Right colour | Putting on a label in another colour than the box's own |
| Right sides | Putting a label on a side it doesn't belong on |
| Heavy boxes low | Putting a box on top of a lighter box |
| Nothing on fragile | Putting anything on top of a fragile box |
| Number order | Using a spot before its turn: 1, 2, 3… (bottom layer first) |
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

Everything is at the top of the script in the readable copy of `index.html` (the public one is packed), in the block marked **EXAMPLE box types and rules**:

- `TYPES`: the box types. `key` is the letter used in the plans, `name` and `kg` are printed on the box, `fragile: true` adds the glass sign. `colour` and `color` are the label's colour, `labels` its two sides: `topBottom`, `leftRight` or `frontBack`.
- `RULES`: the wording of each rule (`text`, shown during play) and its tip (shown on the results screen).
- `LEVELS`: the plans, in the order they are played.
  - `layers`: one entry per layer, bottom layer first. A layer is either one row of box letters, `['H', 'H', 'M']`, or several rows front to back, `[['H', 'H'], ['M', '.']]`, where `.` means no box.
  - `rules`: which rules the plan checks (`order`, `wrongSpot` and the label rules always apply).
  - `bare`, `single`: the share of boxes that start with no labels, or with only one.
  - `tipped`: the share of boxes that start the wrong way round.
  - `extra`: spare boxes that aren't in the plan.
- `TUTORIAL`: the tutorial's plan.

Controls:

- `ROT_TILT`, `ROT_SPIN`, `ROT_HOLD`: how far to tilt your hands, how far to push one hand forward, and how long to hold it, to turn the box.
- `SQUEEZE`, `GRIP_TIME`, `RELEASE_APART`: how much to squeeze to lift, how long before it lifts, and how far apart to move your hands to put it down.
- `REACH_X`, `REACH_Y`, `CALIB_TIME`: how much hand movement covers the screen, and how long to hold still on the Get ready card.
- `REGRAB_WAIT`, `REGRAB_AWAY`: after putting a box down, how long before you can lift again, and how long your hands must be off the box first.
- `TURN_DEAD`, `TURN_FULL`: how far to turn your head to start turning, and to turn at full speed.
- `TAKE`, `PLACE`: how many seconds to hold a hand on a label or an arrow, and a label on the box.
- `PINCH_ON`, `PINCH_OFF`: how close thumb and first finger must be to pinch, and how far apart to let go.
- `BOB_START`, `BOB_FULL`, `BOB_KEEP`: how much your head must bob when you walk on the spot, and how long you keep walking after you stop.
- `LEAN_IN`, `LEAN_BACK` (and the `_FULL` ones): how far to lean or step in / back to walk forward / back.

## Privacy

Everything runs on your device. The camera picture is never recorded or sent anywhere. Only your hands' outline is shown on screen. The camera also finds your face (just its position, to see you walk and turn); nothing about it is kept. The camera is switched off when you go back to the menu. Names, results and the sound setting are stored in the browser on that laptop only.

Hand and face tracking use MediaPipe, and the 3D room uses three.js.

## Copyright

© 2026 Huba Rahman. All rights reserved. Do not copy, reuse or sell.

This is not open source. See [LICENSE](LICENSE).
