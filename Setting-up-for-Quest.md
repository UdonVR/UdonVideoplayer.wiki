## Quest Limitations
Quest videoplayer's are limited by VRC, they do work but you cant do a whole lot with them.
In order to play a video on Quest it needs to be a `direct link to an MP4` or other supported video.

`Youtube links can not be played` at this time, this is a `VRChat limitation`.

## Setting up our player for Quest
In our testing we've found that the `Unity player` works better than AVPro, we recommend setting this as your default player for `both Quest and PC` if you decide to support Quest.

To do this open the `Player GameObject` at the root (top object) of the prefab and change `Default Video Player` from `AVPro Videoplayer` to `Unity Videoplayer`