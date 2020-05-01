# Instructions: "Substituting video for audio in the current application"

There are several places in the application that audio is used and will eventually be substituted for video. These places are the homepage the art exhibit and the student experience, and all of the individual student VR scenes. The individual student VR scenes have a different layout for the audio so they will be described next.

Here we describe how to substitute video in for the audio elements in the index art exhibit and student experience pages. On these pages there is an actual audio tag that can simply be swapped out for a video tag. Make sure that you update the `src` to an mp4 or other video file instead of the MP3 audio.

The individual VR scenes are more complicated. At the moment the audio is not shown as a specific element in the page. Instead of the speaker icon in the bottom-right corner you would need to include an actual `<video...>` tag. In order for the video to show up in the window it would need to be styled with `position:absolute;right: 0px;bottom:0px`. You may use the current implementation of placement of the speaker icon as an example of how to place the video element in the scene.

