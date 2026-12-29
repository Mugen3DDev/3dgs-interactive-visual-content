# A reproducible MugenMorph test for speech-driven 2D facial animation

**Goal.** Compare the facial motion generated from one portrait and one recording across seven emotion presets. Keep the audio, face, model files and seed fixed within each comparison. Save every render so that the next contributor can inspect the same moment.

This note accompanies [SumeruAI/MugenMorph](https://github.com/SumeruAI/MugenMorph). It describes a proposed offline test, with no new benchmark results. A useful first case is an NPC reacting to the player’s return. The recording stays the same while a reviewer considers whether the character expected the player to come back.

![Two separate MugenMorph examples. The woman on the left is labeled Calm and the man on the right is labeled Happy.](https://raw.githubusercontent.com/Mugen3DDev/3dgs-interactive-visual-content/main/articles/mugenmorph-seven-expressions.jpg)

*Still from the [MugenMorph emotion demos](https://github.com/SumeruAI/MugenMorph#emotion-control-in-2d-portraits). Each clip keeps its own portrait and voice recording fixed. To compare expressions, follow one person through a clip. Both portraits and voices are synthetic.*

## What the demo establishes

Each linked clip lets you compare expression changes within the same speaker. Comparing the left portrait to the right one introduces a different face and voice. If you’re evaluating lip sync, start by watching one clip through and choose a moment with a clear mouth closure or a pause.

## Prerequisites and first output

The [quick start](https://github.com/SumeruAI/MugenMorph#quick-start) calls for Linux, Python 3.11, an NVIDIA GPU with a driver that supports CUDA 13.0, and FFmpeg with the `libx264` and `aac` encoders. I’d start with the bundled files so that a problem with my recording can’t get in the way of testing the installation.

```bash
git clone https://github.com/SumeruAI/MugenMorph.git
cd MugenMorph
bash scripts/setup.sh --full
bash scripts/video.sh
```

Open `output/video.mp4`. The example produces a 512 × 512 video at 30 frames per second. That number describes playback. To find out how long the render takes, time it on the machine you plan to use. The script also saves the generated motion in `output/video-motion.npy`.

The [README](https://github.com/SumeruAI/MugenMorph#quick-start) reports peak GPU memory on an RTX 4090 for 512 × 512 output. The sample portrait peaked at **5.5 GiB**. The first pass with a custom portrait reached **10.9 GiB**, and reuse of that portrait came back to **5.5 GiB**. These are measurements for a particular setup. Budget for the first custom run if you plan to use your own character.

## Data flow and expected files

The [project credits](https://github.com/SumeruAI/MugenMorph#credits) explain how the pieces fit together. HuBERT extracts speech features from the audio. On the image side, YuNet finds the face and PersonaLive prepares a neutral portrait. This gives the animation stage a consistent starting pose.

MugenMorph uses an autoregressive motion generator. That means motion at one point in the sequence depends on earlier motion. The recording supplies the speech signal, and you choose an emotion preset for the take. LIA-X renders the portrait using the generated movement. The published **73.1 million parameters** refer to the motion generator alone. The speech encoder, portrait preparation and rendering also require resources.

That distinction matters for troubleshooting. If the face already looks wrong before the first word, I’d check the source image and the prepared portrait. If the mouth looks right at first and the performance changes later, I’d keep the full sequence and mark the time where it becomes distracting.

Keep the original audio, prepared inputs where applicable, the generated motion and the rendered video together. A file extension like `.npy` describes how an array is stored. Anyone planning a rig integration should first verify the array’s semantics, coordinate system and time base in the relevant implementation.

## Minimal reproduction

Open [`scripts/video.sh`](https://github.com/SumeruAI/MugenMorph/blob/main/scripts/video.sh) and edit the settings inside the file. The wrapper only accepts an optional `--gpu ID` on the command line. Set `--portrait` and `--audio` to your files, then change `seed=random` to `seed=42`. Any supported fixed seed will do. Keep a copy of the original script.

Start with `--style neutral`. Set `--output` to `output/neutral-42.mp4` and `--motion-output` to `output/neutral-42.npy`. Run `bash scripts/video.sh`. For the next pass, replace `neutral` with `happy` in the style and both filenames. Repeat with `surprise`. Separate filenames keep the previous take available for comparison.

The example otherwise chooses a new motion seed. Changing the style and the seed together makes it hard to tell which change affected the result. The [seed log](https://github.com/SumeruAI/MugenMorph/blob/main/src/mugenmorph/seeds.py) defaults to `output/seeds.jsonl`. Keep it with the clips if you want to revisit a take.

For a batch on the bundled sample, here is an adaptation of the [entry point](https://github.com/SumeruAI/MugenMorph/blob/main/scripts/video.sh) for the default virtual environment. Run from the repository root after the example succeeds. The loop stops on the first failed invocation. Use a fresh output location if these filenames already exist.

```bash
# From the repository root after setup
export PYTHONPATH="$PWD/src"
for style in neutral happy surprise
do
  .venv/bin/python -m mugenmorph.video --root "$PWD" \
    --audio assets/samples/speech.wav \
    --portrait assets/portraits/example.jpg \
    --style "$style" --seed 42 --batch-size 1 --device cuda:0 \
    --motion-output "output/$style-42.npy" \
    --output "output/$style-42.mp4" || break
done
```

For the full set, extend the loop to include `angry`, `sad`, `fear` and `disgust`. To evaluate sensitivity to sampling, run the same styles with a second seed and update both output filenames accordingly. Compare styles within each seed before interpreting differences across seeds.

## Review protocol

1. Play the MP4 with its original audio at normal speed. Mark a distinctive speech sound and record the timestamp.
2. Mute the video and describe the expression immediately before and after the pause. Ask another reviewer to do this without seeing the filenames.
3. Put the clip into the intended frame. For a dialogue portrait, include the response choices. For a presenter, include the slide.
4. Recheck the first and last pauses of a longer recording. Compare with the project’s [long-form examples](https://github.com/SumeruAI/MugenMorph#motion-stability-in-long-2d-videos).
5. Preserve a short observation for each issue. “The smile starts before the reveal at 00:03.4” is an example of a report format. It is not a measured result from these demos.

## What to include in a report

| Field | Record |
| --- | --- |
| Source | Code revision, model revision, input IDs and usage rights |
| Runtime | GPU, driver, Python, dependencies and FFmpeg |
| Settings | Emotion, motion seed, resolution and output frame rate |
| Context | First custom portrait or reuse, display size and timestamp |
| Evidence | Matching MP4 and motion file, seed log and expected behavior |

If the input contains someone else’s likeness or voice, reproduce the behavior with a shareable sample before posting files in a public issue. A timestamp and the exact settings can be more useful than a screenshot with no audio.

## Scope and license

A picture-in-picture teacher, a recorded product walkthrough or a mock livestream can all use a finished 2D clip. An interactive character has different requirements. A player can interrupt an AI NPC. A museum visitor might turn an object and ask about the other side. Either situation needs software to decide what to say, produce speech and coordinate playback.

[The wider MugenMorph product](https://overseas.sumeruai.com/audio-to-face/) also supports speech-driven facial animation for 3D meshes and 3D Gaussian Splatting (3DGS) avatars. The public GitHub example covers offline 2D talking-head generation. If you need a rig in a game engine, a live conversation or a new camera angle, evaluate that 3D workflow separately.

The [original code](https://github.com/SumeruAI/MugenMorph), [motion weights and emotion presets](https://huggingface.co/aftdf/MugenMorph) are available at no charge for noncommercial use with attribution under [CC BY-NC 4.0](https://github.com/SumeruAI/MugenMorph/blob/main/LICENSE.md). Once the files are installed, running the local example has no per-render API fee. You supply the hardware. Check [third-party terms](https://github.com/SumeruAI/MugenMorph/blob/main/licenses/README.md) separately, including the upstream PersonaLive restrictions. For a paid project, resolve the relevant permissions first and use portraits and recordings you have the right to animate.
