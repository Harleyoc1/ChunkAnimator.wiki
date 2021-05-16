The config can be found in the following location within your Minecraft directory: `/config/chunkanimator-client.toml`. It allows you to customise the animations in the following ways.

## Mode
This describes how the chunks should be animated. There are currently five modes (0-4), which are detailed below. The default is `0`, in which the chunks animate from below. 

0. Chunks animate from below. 
1. Chunks animate from above. 
2. Chunks animate from below if below the horizon, or from above if above it. 
3. Chunks slide in horizontally from their respective cardinal direction relative to the player.
4. Same as mode 3, but if the chunk is “diagonal” from the player it slides from the relative direction perpendicular to the player.

## Easing Function
This describes which function should control the motion of the chunks. There are currently 11 functions supported (0-10), which be compared [here](https://easings.net), with the names of each below. The default is `6`, which is sine.

0. Linear
1. Quadratic
2. Cubic
3. Quartic
4. Quintic
5. Expo
6. Sine
7. Circle
8. Back
9. Bounce
10. Elastic

## Duration
This describes the length of the animation, in milliseconds. The default is `1,000`.

## Disable Around Player
If this is enabled the chunks in close range of the player will not be animated, and will instead appear instantly like normal. This is disabled by default (`false`). 

## Other Config Options
If you’d like to see new config options, such as more animations modes, please [open a feature request](https://github.com/Harleyoc1/ChunkAnimator/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=).