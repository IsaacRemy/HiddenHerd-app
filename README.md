# Hidden Herd: how to try it

A mixed-reality shadow puzzle. A pale sculpture floats in your room and a lamp throws its shadow on your wall. Turn it until
the shadow is an animal. Then find who else is hiding in the same sculpture.

| | |
|---|---|
| File | `HiddenHerd-1.0.0.apk`, version 1.0.0, signed release build |
| Size | 23,670,308 bytes (23.7 MB) |
| SHA-256 | `637c1c24c051030b509573ea6af880df705a5fa6dd3a9341793402f1ae3d4c45` |
| Needs | PICO OS 6. Tested on PICO Emulator 6.3.0 for Windows, in its default bedroom |
| Asks for | Spatial data (to find your wall). No internet, camera, microphone or storage |

**It has not been tested on a real headset.** Everything here was checked in the emulator only.

## Install
Download [HiddenHerd-1.0.0.apk](https://github.com/IsaacRemy/HiddenHerd-app/releases/download/v1.0.0/HiddenHerd-1.0.0.apk). No account needed.

With the emulator running:
```
adb install HiddenHerd-1.0.0.apk
adb shell am start -n com.hiddenherd.app/.LaunchActivity
```
Or open Hidden Herd from the headset's app list. To start over as a new player: `adb uninstall com.hiddenherd.app`, then install again.

## Controls
- **Turn the sculpture:** look at it, pinch and drag. Left and right turns it, up and down tips it.
- **Press a button:** look at it and pinch. If nothing happens, the first pinch only moved the gaze there: pinch again.
- We tested with the emulator's own look-and-pinch input, sent by a script. We did not test controllers.

## What to try, about 5 minutes
1. **The question.** At the start the headset asks for spatial data. Choose **Allow**. The room dims and the game finds the wall
   in front of you, in a few seconds.
2. **Level 1.** Drag the sculpture a little to the left: the elephant locks in, comes off the wall in colour and joins you in the room.
   Keep turning, about a quarter turn: the same sculpture is also a giraffe. Then press **Next sculpture**.
3. **Hint** turns a sculpture part of the way if you are stuck. **Reset** puts it back.
4. **Carve your own.** Press **Menu**, then **Carve your own**. Pick two animals, for example Octopus and Tiger, and press **Carve**.
   The app makes a new sculpture that hides both. Before you press Carve you can add a third: the ones that fit show how well.
   For Octopus and Tiger, that's Shark or Kangaroo.
5. **Level 8.** Every level is open from the start: **Menu**, then **8**. A second lamp shines down from above, so one pose
   can be two animals at once, one on the wall and one on the bed.
6. **The ending.** Find all 21 animals, then finish level 8, to see the whole herd celebrate.

## If you say no to spatial data
Choose **Don't allow** and the game brings its own paper screen. All the levels and Carve mode are still there. To use your wall later,
allow spatial data for Hidden Herd in the headset's settings, then press **Menu** and **Find my wall**.

## Good to know
- **If the emulator's own room is black,** the game uses its paper screen even after you choose Allow. We saw this after two emulator starts
  and it wasn't the app: close the emulator fully, start it again and wait until you can see the bedroom.
- **The emulator may have no sound.** It had none on our PC. The game has notes that build up as you get close to an animal, so if it's
  silent you are missing part of it. We have not heard the sound inside the app ourselves.
- The game keeps your level and your herd when you close it. The sculpture you were on starts again.
- How smooth it is depends on the PC. In the emulator we saw 30 to 50 frames a second.
