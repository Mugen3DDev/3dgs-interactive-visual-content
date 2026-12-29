# Compare seven emotion presets in MugenMorph with a fixed motion seed

Use one portrait and one speech recording to compare facial expressions in [MugenMorph](https://github.com/SumeruAI/MugenMorph). The offline 2D release generates a lip-synced talking-head video. It includes [motion weights and seven emotion presets](https://huggingface.co/aftdf/MugenMorph).

![Two MugenMorph demo clips showing a calm expression on one portrait and a happy expression on another.](mugenmorph-seven-expressions.jpg)

*Each [GitHub demo](https://github.com/SumeruAI/MugenMorph#emotion-control-in-2d-portraits) keeps its own portrait and recording fixed as the expression changes. The portraits and voices in the demos are AI-generated.*

## Run the bundled example

The [setup guide](https://github.com/SumeruAI/MugenMorph#quick-start) calls for Linux, Python 3.11, an NVIDIA driver that supports CUDA 13.0 and FFmpeg with the `libx264` and `aac` encoders.

```bash
git clone https://github.com/SumeruAI/MugenMorph.git
cd MugenMorph
bash scripts/setup.sh --full
bash scripts/video.sh
```

The default run writes `output/video.mp4` and `output/video-motion.npy`. The MP4 is 512 × 512 at 30 fps.

## Compare expressions

Edit [`scripts/video.sh`](https://github.com/SumeruAI/MugenMorph/blob/main/scripts/video.sh) in the MugenMorph checkout. Change `seed=random` to `seed=42`. Keep `--portrait` and `--audio` fixed. For each row below, set the three indicated arguments inside the script, save it, then run `bash scripts/video.sh`.

| `--style` | `--output` | `--motion-output` |
| --- | --- | --- |
| `neutral` | `output/neutral.mp4` | `output/neutral.npy` |
| `happy` | `output/happy.mp4` | `output/happy.npy` |
| `surprise` | `output/surprise.mp4` | `output/surprise.npy` |

The other presets are `angry`, `sad`, `fear` and `disgust`. A fixed seed reduces random variation. If you want to revisit a previous take, look for the motion seed in [`output/seeds.jsonl`](https://github.com/SumeruAI/MugenMorph/blob/main/src/mugenmorph/seeds.py).

In an NPC dialogue prototype, compare the clips at the same size and with the next line of dialogue in place. Check lip timing during speech, then compare the eyebrows, mouth corners and head movement during pauses.

## Memory and scope

The [README](https://github.com/SumeruAI/MugenMorph#quick-start) reports peak VRAM of **5.5 GiB** for the sample portrait on an RTX 4090 at 512 × 512. A custom portrait peaked at **10.9 GiB** on first use and **5.5 GiB** on reuse.

The GitHub release covers offline 2D video generation. MugenMorph’s 3D mesh, 3D Gaussian splatting (3DGS) and live conversation features are separate.

You can run the [code and weights](https://github.com/SumeruAI/MugenMorph) locally at no charge for noncommercial projects, with no per-render API fee. The original code, [motion weights and emotion presets](https://huggingface.co/aftdf/MugenMorph) use [CC BY-NC 4.0](https://github.com/SumeruAI/MugenMorph/blob/main/LICENSE.md), which requires attribution and limits use to noncommercial purposes. [Third-party components](https://github.com/SumeruAI/MugenMorph/blob/main/licenses/README.md) have their own terms.

*Prepared by the Mugen3D team from the public repository and demos, with AI assistance for the English text.*
