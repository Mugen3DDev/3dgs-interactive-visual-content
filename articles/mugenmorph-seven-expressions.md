# I recently found a digital human tool on GitHub that runs locally for free and turns one photo into talking-head videos with 7 different emotions

While looking into AI digital humans and audio-driven facial animation, I recently came across an interesting project on GitHub called **MugenMorph**.

With just a portrait photo and a voice recording, you can generate a talking-head video of a digital human locally, with synchronized lip movements, facial expressions, and head movements.

What appealed to me most is that the project has made its inference code, model weights, and emotion presets publicly available. **It’s free for personal, noncommercial use.**

If you enjoy experimenting with AI models on your own machine, I think it’s worth a look.

⭐ GitHub repository · [SumeruAI/MugenMorph](https://github.com/SumeruAI/MugenMorph)

## The same photo and recording can convey 7 different emotions

This was the feature I found most interesting when I read the project’s README.

Often, we already have a voice recording we’re happy with, but the facial expressions we get from the digital human don’t quite match what we had in mind.

MugenMorph offers a straightforward way to address this.

You can keep the original photo and audio and simply change the emotion setting to get different facial expressions from the same character.

It currently supports these 7 emotions.

| Emotion | Parameter |
| --- | --- |
| Neutral | `neutral` |
| Happiness | `happy` |
| Anger | `angry` |
| Sadness | `sad` |
| Fear | `fear` |
| Disgust | `disgust` |
| Surprise | `surprise` |

I find this feature particularly interesting for prototyping NPC dialogue in games, making short films with virtual characters, and previewing animated storyboards.

For example, suppose you’ve already recorded a character’s lines, but you haven’t decided whether the character should look happy or surprised.

Now you can simply change the setting, generate different versions of the facial performance, and pick the one that best fits the story.

## A motion generation model with just 73.1 million parameters

Another thing that caught my interest was the model architecture.

According to the technical overview on GitHub, MugenMorph is an audio-driven autoregressive facial animation model. The **motion generation model has just 73.1 million parameters**.

Here’s a simplified view of how it works.

```text
Input a portrait photo and a voice recording
          ↓
HuBERT extracts speech features
          ↓
Generate a continuous sequence of facial movements
          ↓
Apply the emotion preset
          ↓
LIA-X renders the animated portrait
          ↓
Output a talking-head video
```

Beyond lip sync, I’m also interested in how stable the motion remains in longer videos.

A common issue with talking-head generation is that as the video gets longer, the character’s head pose can gradually drift, facial movements can start to repeat, or expressions can begin to look unnatural.

MugenMorph also has a dedicated [demo of motion stability in long talking-head videos](https://github.com/SumeruAI/MugenMorph#motion-stability-in-long-2d-videos) on GitHub.

If you’re looking into talking-head generation or audio-driven facial animation, this part is worth a look.

## What do you need to run it locally?

When I come across a project like this on GitHub, my first questions are usually how much VRAM it needs and how hard it is to set up.

According to the project’s README, these are the current system requirements.

- Linux
- Python 3.11
- An NVIDIA GPU with a driver that supports CUDA 13.0
- FFmpeg

The project reports the following peak VRAM usage for video generated at 512 × 512 resolution and 30 FPS on an RTX 4090.

| Scenario | Peak VRAM usage |
| --- | --- |
| Using the sample photo included with the project | 5.5 GiB |
| Using a custom photo for the first time | 10.9 GiB |
| Reusing the same photo | 5.5 GiB |

Setup is straightforward, too.

```bash
git clone https://github.com/SumeruAI/MugenMorph.git
cd MugenMorph

bash scripts/setup.sh --full
```

Run the example.

```bash
bash scripts/video.sh
```

The generated video is saved to `output/video.mp4`.

To use your own photo and recording, change the corresponding parameters in `scripts/video.sh`.

```text
--portrait portrait.jpg
--audio speech.wav
--style happy
```

I also noticed a small detail while reading through the project’s scripts.

The default setting for motion generation is `seed=random`. To compare different emotion presets, you can use a fixed random seed, such as `seed=42`, and change only the emotion setting.

That way, random variations in movement have less of an influence on the comparison.

## What can you use this project for?

Beyond the usual AI talking-head videos, I think there are a few other applications worth exploring.

**Game development and AI NPCs**

Use different character portraits and voice recordings to animate NPC dialogue and test how the character performances and story work together. This is especially useful for prototyping indie games.

**AI video and virtual hosts**

Use the same character design with different voice recordings to create virtual host demos, game commentary, and picture-in-picture videos featuring a digital human.

**Online education and knowledge sharing**

Turn lecture recordings into videos of a virtual instructor with facial expressions and lip-synced animation to use alongside slides and teaching demos.

**Film, animation, and multilingual dubbing**

Use audio in different languages to regenerate a digital human’s lip movements. You can also use the tool for early character performance tests and animated storyboard previews.

MugenMorph also supports audio-driven animation for digital humans built with 3D meshes or 3D Gaussian Splatting (3DGS), as well as real-time conversation.

The GitHub repository currently provides **offline inference code for generating 2D talking-head videos**. The other capabilities are available through the corresponding products and APIs.

## Final thoughts

Over the past year, more and more AI video generation and digital human tools have come out. For developers who enjoy building their own workflows, there’s still a lot of appeal in being able to access the source code, download the model weights, run the model locally, and adjust the parameters freely.

Local inference is especially convenient when you need to try out different voice recordings, facial expressions, and emotions for the same character over and over.

If you’re also looking into AI digital humans, talking heads, lip sync, or virtual character animation, you can check out the project on GitHub.

⭐ GitHub · [SumeruAI/MugenMorph](https://github.com/SumeruAI/MugenMorph)

🤗 Model weights · [Hugging Face / MugenMorph](https://huggingface.co/aftdf/MugenMorph)

📖 Setup instructions in Chinese · [README.zh-CN](https://github.com/SumeruAI/MugenMorph/blob/main/README.zh-CN.md)

If you find the project useful, feel free to give it a star ⭐ to make it easier to follow future updates.

For those of you working on digital human generation, what matters most to you right now — accurate lip sync, natural facial expressions, or stable motion in longer videos?

I’d love to hear your thoughts.
