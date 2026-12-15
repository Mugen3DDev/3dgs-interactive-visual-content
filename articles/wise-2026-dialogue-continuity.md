# Testing dialogue across camera cuts on a 3D Gaussian splat set

A director asks for the same reply from a closer angle. On playback, the actor seems to answer late. There are at least three places to look: a change in camera timing, a delay in the facial animation, and a pause that was already in the performance. Here is a way to separate them with one recorded line.

At 36Kr’s WISE 2026, our team at Sumeru AI raised a production question. What would it take to use a 3D asset in both a video and an interactive scene? A practical first test is whether a camera cut can leave a performance intact.

![The question at WISE 2026 about 3D production for games and video](wise-dialogue-slide.png)

*English adaptation of our WISE slide. The question was translated and the slide recreated with generative AI.*

## Evidence and scope

The scene clip and the facial animation below are separate first-party demonstrations. The test that follows is a proposed review procedure. The clips do not establish that the character ran inside this scene, or give an end-to-end latency measurement.

[Watch the Ten Days to the End scene study (English, 23 seconds, MP4)](https://raw.githubusercontent.com/Mugen3DDev/3dgs-interactive-visual-content/main/articles/wise-dialogue-scene.mp4)

In the *Ten Days to the End* scene, pick a foreground edge and a distant feature visible along the camera move. Track their occlusion order as the camera moves. With 3D Gaussian splatting (3DGS), a view outside the captured area can reveal missing detail. Returning to the original camera helps distinguish a viewpoint issue from a change of scene state.

![MugenMorph silent facial animation excerpt from WISE 2026](wise-dialogue-face.gif)

*Silent crop from the MugenMorph demonstration at WISE. This loop shows changes in the face. Use the original synchronized audio to judge speech timing.*

[Watch technical highlights from WISE 2026 (synthetic English narration, 18 seconds, MP4)](https://raw.githubusercontent.com/Mugen3DDev/3dgs-interactive-visual-content/main/articles/wise-dialogue-performance.mp4)

## Keep the variables separate

The [MugenMorph interface](https://mugen3d.ai/api) maps audio to 52 ARKit blendshape coefficients. A particular rig still needs a mapping from those channels to its own controls. A dialogue system also has to produce a reply. Measure that turn separately from how the face follows the audio.

1. **Set a baseline.** Choose one scene revision, a fixed character transform, two saved cameras, and one line with a visible lip closure. Keep the source audio and its start time unchanged. Record the frame rate and the audio sample rate.
2. **Render both cameras for the entire line.** Hold the face still on the first pass. Check the background, eye line and foreground overlap at the same timestamps. A landmark should move across the screen when the camera moves. It should return to the same projection when the identical camera and scene state are restored.
3. **Run a fixed close-up.** Replay the same audio with the same facial controls. Mark one closure, one stressed vowel and the first quiet frame after the line. Compare them to a reference performance. Lip closure may precede the audible release of a consonant.
4. **Cut between the full takes.** Switch cameras on the shared timeline. If the close-up starts at its own frame zero, the cut may replay the beginning of a word. Check the playhead before adjusting the rig.
5. **Test live interaction last.** Log the end of user speech, the first audible reply and the first visible movement on a common clock. Compare independent runs. A prerecorded clip cannot establish response latency.

## Minimal review log

| Field | Record |
| --- | --- |
| Reproduction | Scene revision, camera ID, rig version, take ID |
| Common clock | Frame rate, sample rate, time origin |
| Speech | Source audio time, expected articulation, observed frame |
| Cut | Frame before and after, jaw pose, background landmark |
| Interaction | User turn end, first response audio, first facial motion |

For a constant frame rate, the time of frame *n* relative to the first frame is *n / fps*. At 24 fps a two-frame offset is about 83 ms. This is a conversion example, not a pass threshold. For variable frame rate footage, use presentation timestamps.

## Where Atlas fits

[World Labs’ Atlas report](https://worldlabs.ai/blog/atlas-paper) studies how 2D pretraining affects 3D prediction. In the 5B depth ablation, mean AbsRel across five datasets fell from 0.136 to 0.0630 with image generation and novel-view synthesis pretraining. A depth error metric cannot tell an editor whether a character finished a word before the reverse shot. That is why this checklist includes a timing log.

Prepared by the Mugen3D team at Sumeru AI. AI assisted with translation, editing and English media localization.
