# How to build the animation
Plan the programs like this. Write only what the video needs.

1. **Shot list** (data only): start words, place, light, characters, movements, camera, options such as flickering lights.
2. **Voice times:** the start and end of every paragraph, measured from the recording. Turn the start words of a shot into seconds.
3. **Draw one shot:** Blender opens the place and the characters, moves them and the camera, and saves pictures plus motion and distance data.
4. **Clean:** few samples and a noise filter that also looks at the neighboring pictures.
5. **Fill in:** to save time draw every third picture and make the two between from the motion data.
6. **Soundtrack** from the same shot list, so steps, servos and flickers land on the movement.
7. **Join:** shots, writing, glitches, sound.

## Movements worth having
Sing (sway and jaw), look (a fast snap), slow look, tilt, lean, jaw, walk, turn, wave, twitch, appear when the light comes back, and one lunge for the jumpscare. Give each one a start and an end time in the shot.

## Learned the hard way
- When filling in pictures, the nearest thing always wins. Mixing both neighbors makes see-through edges on everything that moves.
- Draw every picture around fast moves: snaps, twitches, waves, the lunge.
- A slow camera hides mistakes. A fast one shows them all.
- Waves need more than a second to rise and to fall, or the arm doubles.
- Prove on one tiny picture that the setup works before starting a hundred shots.
- Watch the disk: motion data is big. Delete it after each finished shot.
- Save finished shots somewhere safe at once; cloud computers disappear.
