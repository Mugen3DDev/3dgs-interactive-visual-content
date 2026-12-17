36Kr Industry Watch  ·  Spatial Intelligence and the Next Generation of AI Video

# AI Video Through the Lens of Fei-Fei Li’s Atlas: Learning 3D Space from 2D Video, Sumeru AI Closes the Loop with 3DGS Digital Humans

By Sumeru AI    Published in December 2026

On December 8, two major developments in visual AI came on the same day.

World Labs, founded by Fei-Fei Li, released the technical report for Atlas, its 14-billion-parameter world model, and announced plans to open-source it in early 2027. After generative pretraining on vast amounts of 2D image–text pairs and video, fine-tuning on a small amount of depth data enables the model to output high-precision depth maps and 3D Gaussian splatting (3DGS) assets directly. On the same day, Google released Nano Banana 3. Leading 2D image models are also beginning to separate images into independent layers, output depth and 3D surface normals, and connect directly to Blender and Unreal Engine pipelines.

Both developments point to the same trend. While 2D tools are moving toward 3D, Atlas has demonstrated the underlying approach of learning 3D space from vast amounts of 2D data at low cost.

At the recent 36Kr WISE 2026 Kings of Business conference, Sumeru AI’s Mugen3D received the “36Kr WISE 2026 Kings of Business — Company with the Greatest Commercial Potential” award. At the conference, the team asked whether a single 3D generation approach could produce visual content for both games and video. To that end, Mugen3D and Worlds have taken the same route as Atlas, training on 2D video to learn 3D space. The upcoming release of MugenMorph will enable AI-driven real-time conversations and facial animation for 3DGS digital humans, bringing controllable spaces and lifelike characters together.

![Figure 1. The Mugen3D team, recipient of the “36Kr WISE 2026 Kings of Business — Company with the Greatest Commercial Potential” award, presenting at the conference.](wise-2026-stage-en.png)

Figure 1. The Mugen3D team, recipient of the “36Kr WISE 2026 Kings of Business — Company with the Greatest Commercial Potential” award, presenting at the conference.

## 1\. High-quality video gets cheaper as 2D video hits a wall with spatial consistency

Over the past year, the cost of high-quality 2D AI video has fallen sharply. Based on estimates using the Volcengine Ark API, a five-second clip made with the enhanced version of Seedance 2.0, upscaled from 720p to 1080p, now costs about RMB 5.39. That is 56.5% less than generating it directly at 1080p for about RMB 12.39.

![Figure 2. The AI video market in 2026 and a cost comparison for five seconds of 1080p video, based on estimates using the Volcengine Ark API.](https://raw.githubusercontent.com/Mugen3DDev/3dgs-interactive-visual-content/94df8ad2052d9fcfbefdd96b88884489e9517a2f/articles/ai-video-2d-to-3d-20261210/image_02_en.png)

Figure 2. The AI video market in 2026 and a cost comparison for five seconds of 1080p video, based on estimates using the Volcengine Ark API.

High image quality is no longer scarce. What remains scarce is spatial consistency when the camera changes position. A 2D model essentially guesses the pixels frame by frame, without a stable internal 3D structure. When the camera tracks sideways, orbits a subject or cuts to a reverse angle, objects can change appearance and structures can shift. Faced with this “spatial amnesia,” creators are left tweaking prompts and rerolling the results.

WorldScore, accepted at ICCV 2025, compared 20 leading 2D and 3D/4D models. On the camera control metric, the highest score among the 2D models was just 40.22, below every 3D and 4D model tested. Controlling camera movement and spatial structure remains a major hurdle for the 2D approach.

![Figure 3. ICCV 2025 WorldScore results comparing strong camera control and 3D consistency with visual continuity errors and loss of control in 2D.](https://raw.githubusercontent.com/Mugen3DDev/3dgs-interactive-visual-content/94df8ad2052d9fcfbefdd96b88884489e9517a2f/articles/ai-video-2d-to-3d-20261210/image_04_en.png)

Figure 3. ICCV 2025 WorldScore results comparing strong camera control and 3D consistency with visual continuity errors and loss of control in 2D.

## 2\. Following the same approach as Atlas, training on vast amounts of 2D video to learn 3D space

Data and cost have been the main constraints on the growth of 3D generation. Most competitors have followed the conventional approach of training 3D models exclusively on 3D data. High-quality 3D assets are scarce and expensive to annotate, placing a hard limit on how well the models can generalize.

Section 3.3 of the Atlas technical report sums up its central finding as “Atlas predicts 3D by pretraining on 2D.” In the ablation study, mean absolute relative depth error (AbsRel, where lower is better) across five benchmark datasets was 0.136 without 2D pretraining. Text-to-image pretraining (T2I) brought it down to 0.0877. Adding novel view synthesis pretraining (T2I + NVS) more than halved the original error to 0.0630, a reduction of 53.7%. The final Atlas-3D model achieved an explicit depth reconstruction error as low as 25.5 × 10⁻³, outperforming several specialized 3D models. The next best result was 29.1 × 10⁻³.

![Figure 4. Atlas 14B ablation study. 2D pretraining reduced 3D depth error by 53.7%. Source: World Labs.](wise-2026-atlas-figure-en.png)

Figure 4. Atlas 14B ablation study. 2D pretraining reduced 3D depth error by 53.7%. Source: World Labs.

These results confirm a key principle. Learning implicit 3D structure from internet-scale 2D video and images scales much better than relying exclusively on 3D data. From the outset of its work on Mugen3D and Worlds, Sumeru AI chose the same route as Atlas, training on 2D video to learn 3D space. This approach addresses the shortage of 3D data and lowers training costs. It also helped Mugen3D earn the “36Kr WISE 2026 Kings of Business — Company with the Greatest Commercial Potential” award.

## 3\. Building the digital set before rolling the camera with Mugen3D and Worlds

With the underlying approach in place, video production is moving from guessing each frame to locking in the 3D set first and then positioning cameras freely. Examples include Adobe’s LooseControlVideo and real-time 3DGS rendering. Sumeru AI has put two core capabilities into practice.

Mugen3D (mugen3d.ai) lets users upload a single reference image in a browser and, within minutes, generate a 3D asset that retains its shape through a full 360° view. They can build a reusable space and freely choreograph push-ins, pullbacks, pans and tracking shots. They can render the video directly, export standard 3D formats or use the output as a base for repainting.

Worlds uses 3DGS for spatial reconstruction. Footage taken by walking around a space with an ordinary smartphone, even video compressed by WeChat, can be reconstructed into a high-resolution 4K digital set such as a 3D gym. Creators can return at any time, reposition the camera and reshoot.

In the team’s 3DGS scene trailer for Ten Days to the End, the camera moves continuously through a complex space without breaking visual continuity. When the video ends, the digital set remains available for reuse. Creators can change the camera position, framing or lighting and shoot again, breaking the cycle of rerolling one-off results.

[Ten Days to the End — 3DGS Scene Trailer](wise-dialogue-scene.mp4)

![Figure 5. A comparison of the core approaches to video generation, from today’s 2D generation to the emerging use of 3D to drive video.](https://raw.githubusercontent.com/Mugen3DDev/3dgs-interactive-visual-content/94df8ad2052d9fcfbefdd96b88884489e9517a2f/articles/ai-video-2d-to-3d-20261210/image_09_en.png)

Figure 5. A comparison of the core approaches to video generation, from today’s 2D generation to the emerging use of 3D to drive video.

## 4\. From static sets to lifelike characters, MugenMorph enables real-time conversations with 3DGS digital humans

A 3D space solves the problem of keeping the setting consistent. People, however, remain at the heart of short dramas, interactive games and virtual companionship. Traditional 3DGS applications have mostly been limited to walkthroughs of static scenes. When characters speak or respond with subtle changes of expression, the animation often looks stiff or the geometry breaks down.

To address this, Sumeru AI will soon release MugenMorph, which uses AI to enable real-time conversations and precise facial animation for 3DGS digital humans. Limited trial access is already available. While preserving the photorealism of 3DGS and consistent geometry across viewpoints, the system dynamically animates lip movements, expressions and microexpressions in response to the live conversation and the emotion in the speaker’s voice, bringing 3D characters to life.

![MugenMorph](wise-dialogue-face.gif)

This completes the loop between controllable 3D spaces and lifelike 3DGS digital humans. In the following video from the 36Kr WISE 2026 conference, the founder demonstrates the product’s core features and presents the long-term goal of unifying visual content for games and video.

[Founder’s Presentation at the 36Kr WISE 2026 Kings of Business Conference](wise-2026-presentation-en.mp4)

## 5\. Conclusion

From Atlas demonstrating that 2D pretraining can yield 3D capabilities to Google’s Nano Banana 3 extending into 3D, visual AI is reaching a turning point. At the model level, 2D video brings down the cost of 3D training. At the application level, Mugen3D delivers reusable sets, and the upcoming MugenMorph will add real-time conversation and facial animation for 3DGS digital humans. As creators gain full control of space, characters and camera movement in 3D, AI video is moving beyond rerolling results toward a common approach to visual production that brings film, television and games together.

## References and data notes

1\. World Labs’ official technical blog post on the Atlas world model

2\. World Labs’ full Atlas technical report (PDF)

3\. Hands-on demonstration of Google’s Nano Banana 3

4\. ICCV 2025 WorldScore project page

5\. Adobe Research LooseControlVideo project page

6\. Sumeru AI’s official website and product trial portal

9\. Data and awards. Mugen3D received the “36Kr WISE 2026 Kings of Business — Company with the Greatest Commercial Potential” award. The cost per clip is based on an illustrative calculation for a five-second 1080p video made with the enhanced version of Seedance 2.0 using the Volcengine Ark API. The WorldScore figures apply only to the 20 models evaluated in the ICCV 2025 paper.
