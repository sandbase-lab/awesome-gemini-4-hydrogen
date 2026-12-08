# Gemini 4 Hydrogen prompts

English · [简体中文](zh-CN/prompts.md) · [← Back to the collection](../README.md)

55 Gemini 4 Hydrogen videos whose creators shared the prompt. Open one to read the prompt, watch the video and **Recreate** it with Gemini 4 Hydrogen on SandBase Lab. New to prompting Gemini 4 Hydrogen? Start with the [prompt guide](prompt-guide.md).

Each entry quotes the creator's post as published on X, where the prompt is shared. Some creators describe the task rather than pasting the whole prompt, and some put the full text in a reply: open the post on X to read the thread. Posts keep the creator's language.

- [3D scenes](#3d-scene) (12)
- [Motion graphics](#motion-graphics) (8)
- [Product UI](#ui-demo) (1)
- [Explainers](#explainer) (1)
- [Tests & comparisons](#comparison) (33)

<a id="3d-scene"></a>

## 3D scenes

### Voxel Chinese mountain temple at sunrise

[@camperaigg](https://x.com/camperaigg/status/2120938275594756296) · 0:24 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120938275594756296/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120938275594756296?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
🚨 Gemini 4 Hydrogen TESTING Part 1

🏔️ I asked Gemini 4 Hydrogen to build a voxel Chinese mountain temple at sunrise.

One prompt, three quick sign-offs. I never touched Blender. 🤯

⏱️ 42 mins
🤖 Gemini 4 Hydrogen High

What it built from scratch 👇

🧱 Generated 399,949 beveled voxels in pure NumPy & Geometry Nodes—a Paifang gate, double-tiered Main Hall, 3-tier pagoda, lantern bridge, 7 snow-laden pines, and a plum blossom tree
🌊 Simulated 14,010 dynamic voxel particles per frame: a 3-tier waterfall, plunge-pool foam, gorge mist, rising incense smoke, and drifting snow
⛰️ Sculpted a V-saddle into the distant Shan Shui peaks so the rising sun breaks cleanly over the ridge at 15.0 seconds—triggering the pagoda's swinging bronze bell
🔍 Caught and fixed its own bevel pinhole light leaks (1.003x cubes + 26-neighbor culling) and a broken ShaderNodeVectorMath link in the sky shader
🎞️ Rendered all 1,440 frames in Blender 4.5 Cycles (OptiX, 16-bit AgX), graded with warm sunrise halation, and verified 0 edit clicks & 0 flash hazards

📦 24 s · 1080p60 · 399,949 voxels/frame · 12 real recordings · 0 edit clicks
```

### Falling ice crystal simulation in Three.js

[@camperaigg](https://x.com/camperaigg/status/2120979135975809516) · 0:18 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120979135975809516/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120979135975809516?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
🚨 Gemini 4 Hydrogen TESTING Part 2

❄️ I asked Gemini 4 Hydrogen to make an ice crystal falling in pure Three.js.

One shot, 18 seconds, zero external models or textures. 🤯

⏱️ 13 minutes (including 1080p60 GPU renders)
💸 $4.64 in API costs
🤖 Gemini 4 Hydrogen Xhigh

What it engineered from scratch 👇

💎 Built a procedural 8,448-triangle 3D stellar dendrite with terraced hexagonal plates, 60° side branches, and internal 3D micro-bubbles
🌈 Wrote a custom GLSL ice shader with two-pass RGB chromatic dispersion (IOR 1.31), backlit subsurface scatter, and 96-tap optical DOF
🌨️ Drove 4,900 snowflakes and an 80,000-triangle forest floor from a single time-dilation clock (1.0× → 0.024× slow-mo → 1.0×)
🪨 Ground starts as dark wet basalt & 520 pine needles, then visibly swells under diamond-sparkling snowdrifts as the crystal lands
🔍 Caught & fixed Fibonacci DOF stippling on bokeh orbs, square-grid noise seams in clouds, and a NaN bug in its audio ducking bus

📦 18 s · 1080p60 · 8,448-tri dendrite · 4,900 snowflakes · 0 edit clicks
```

### A pelican riding a bicycle in 3D

[@Shohank9n1](https://x.com/Shohank9n1/status/2121089280583901375) · 0:29 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121089280583901375/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121089280583901375?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen (Xhigh)

Prompt: A 3D animated scene of a pelican riding a bicycle.

In my opinion, the Hydrogen model still needs significant improvements, especially in animation realism, movement, and overall output quality.
```

### Three.js animation test with swarm mode

[@DanjiTosaka](https://x.com/DanjiTosaka/status/2121330663106474327) · 0:31 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121330663106474327/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121330663106474327?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Testing Scott idea with Gemini 4 Hydrogen swarm mode + Three.js✨ 

I'm sharing the prompt here 👇
```

### Interactive 3D industrial robot arm in Three.js

[@HarshithLucky3](https://x.com/HarshithLucky3/status/2121590376544997507) · 0:55 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121590376544997507/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121590376544997507?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Industrial Robot Arm ("KRYPTON")

single-file HTML + Three.js, zero external 3D models

Gemini 4 Krypton in Arena (under "gemini-4-hydrogen")

> interactive 3D industrial robot arm named "KRYPTON"
```

### Mitochondrial motor simulation created with Gemini 4

[@SidraMiconi](https://x.com/SidraMiconi/status/2121745863827697687) · 0:26 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121745863827697687/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121745863827697687?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen lets you pull apart the motor in your mitochondria.
You drive its ring: 8 protons and 3 ATP per full turn.

At thinking level "high", it wrote the whole app in one call from one prompt, and I made one small camera fix afterwards.
One prompt. 201 seconds. About 36 cents.
The shape comes from real cryo-EM coordinates; the motion is simplified.
@DemisHassabis @SundarPichai
```

### A pelican riding a bicycle along the coast

[@Aki_LIG](https://x.com/Aki_LIG/status/2121960943361896596) · 2:48 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121960943361896596/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121960943361896596?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogenやばいんですけど。。
ペリカンテストでこんなの見たことない。

プロンプトは、以前6.1 Terraに与えたのと全く同じ。
出力がまるで違います。

プロンプト👇
「Three.jsを使って3Dシーンを作成：ペリカンが自転車に乗って海岸沿いの道路を進む。 ペリカンが本当に自転車に乗って、両足でペダルを漕ぎ、翼でハンドルを操り、車輪が漕ぐのに合わせて回転する。動作は自然で滑らか。 シーンは生き生きとして詳細豊かで、自然環境、動的効果、光影、インタラクティブ機能を備える。 あなたの3Dモデリング、アニメーション、ビジュアルデザインの能力を最大限に発揮して、洗練された、すぐに実行可能なウェブ作品を完成させて。」
```

### Cute character animation using video minimax model

[@nyapan_mohy](https://x.com/nyapan_mohy/status/2122253350808744004) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-argon/2122253350808744004/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122253350808744004?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Cute版 サムネで既にかわいい

なお、全部 「Gemini 4 Hydrogen」がやりました！！！
なにがって、わたしが「こんなことやりたい！」以外全てです。ええ、全て。

プロンプトはリプ

Cool版と完全に同じ背景・衣装ルールを保ったまま、ウィンク・猫口（:3）・頬ぷく・星目・全力ジャンプなど、設定画に載っていない可愛い表情＆アクションの振り幅を 16:9 開始フレーム＋30ショットプロンプトで引き出しています。

▼ 技術構成（Cute版）
・Pipeline: ComfyUI video_minimax_h3_i2v (fl2va + 8step Turbo LoRA)
・Quantization: Diffusion int8_convrot / TE nvfp4_awq
・Spec: 1344×768 (768p 16:9) / 24fps / 15.08s / ネイティブ音声付き
・Seed / Time: 420002 / A100 80GB で 14m32s
・工夫点: 設定画のクール表情に引っ張られないよう、先にウィンク＆ロックポーズの Cute 用 16:9 開始フレームを作って I2V 投入
```

### Interactive TP-7 recorder built with code

[@FiniYang](https://x.com/FiniYang/status/2122255731411849691) · 0:14 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122255731411849691/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122255731411849691?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
🔥 Gemini 4 Hydrogen 一句话搓出 TP-7 掌上录音机！（🔊 开声音）
现在是真的喜欢 Cargon 和 Hydrogen 😍

全程零模型、零贴图，纯代码单轮盲测直出
结果连底下的工程刻度垫和橙色螺旋音频线都是它自己加的戏 😂

正中间的金属转盘放着合成器 Lo-Fi 自己会转
鼠标按住直接物理刹停，正反拨动就能搓碟变调，橙色实体键按下去还有清脆咔哒声

Prompt 放评论区了 ⬇️
#Gemini4Hydrogen #Threejs #WebGL #VibeCoding
```

### Sci-Fi Mech Assembling and Launching in Three.js

[@alohaproxy](https://x.com/alohaproxy/status/2122609183837049037) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122609183837049037/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122609183837049037?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen is actually INSANE!!!!!!

I gave it a massive Three.js challenge: build a cinematic sci-fi mech that assembles itself piece by piece, powers up its reactor, and launches into the sky with plasma thrusters, shockwaves, and explosions.

It generated the entire thing in under 5 minutes.

Built with @AiHubMix 

Here's what it cooked, details/prompt below💀👇
```

### 3D zoom from Earth to Statue of Liberty

[@analogalok](https://x.com/analogalok/status/2128403657976905948) · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2128403657976905948/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2128403657976905948?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
The model is MiniMax M4 (early preview: M78) and I’m 🤯

Huge thanks to @MiniMax_AI for the early access!

I gave MiniMax Agent ONE prompt on default reasoning: build a realistic single HTML Earth to Statue of Liberty zoom.

It worked autonomously for ~2 hours and 40 minutes straight without me touching the keyboard once:

- Pulled NYC Open Data + OSM footprints and packed 70,441 actual buildings across NYC and the NJ waterfront
- Spawned a sub-agent to sculpt the statue, saw it stall, killed its own sub-agent, searched the web, found a real 1M-triangle 3D scan, baked AO, and simplified it to 299k triangles
- Spun up headless Chromium to visually inspect its own frames, caught issues and fixed all of them.

1 prompt. 295+ tool calls. 173 thinking turns. 2 context compactions.

Output: one single 4.39 MB HTML file.

Huge leap over MiniMax M3.1 Flash and night and day compared to M2.

Honestly, the more I test frontier models on prompts like this, the more I wonder if we’re all just living inside someone’s single HTML file.

putting minimax M4 head to head against the current heavy weights such as the Gemini 4 Neon, Gemini 4 Hydrogen, Step 5, DeepSeek V4.1 Flash 1017, and Qwen 4 Max with one shot html prompts.

dropped the entire prompt in the replies.

Which one should I run first? Should i include any more models in the arena?
```

### Real-time Three.js robot scene generated by code

[@NotEnoughDash](https://x.com/NotEnoughDash/status/2129304190069412327) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2129304190069412327/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2129304190069412327?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen spent 15 minutes and 24 seconds in Google AI Studio building this real-time Three.js robot scene from a single prompt.

Everything - the geometry, multi-layer rust shaders, graffiti decals, and 10-second animation loop - was generated straight in code at 60 fps with no downloaded 3D models or HDRIs.

Full prompt in the first reply.
```

<a id="motion-graphics"></a>

## Motion graphics

### Pelican riding bicycle SVG animation

[@DrstaOne](https://x.com/DrstaOne/status/2120937028015833193) · 0:31 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120937028015833193/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120937028015833193?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen First SVG: 

<<Pelican riding bicycle>>
```

### Earth zoom in to Statue of Liberty animation

[@analogalok](https://x.com/analogalok/status/2120970144885456948) · 0:29 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120970144885456948/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120970144885456948?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen is crazy!!! 

Check out this one shot animation. 

Prompt: 

Create a very realistic high quality earth as seen from the space. camea should auto zoom in to the statue of liberty. Make sure the entire zoom is smooth, the earth, clouds, city and the statue is highly detailed and realistic. single html file. use any libs via cdn.

Check out the video in replies for Gemini 4 hydrogen vs Gemini 3.8 flash comparison
```

### SVG animation of a border collie brewing coffee

[@Sin_Yiyao](https://x.com/Sin_Yiyao/status/2121030290369827023) · 0:24 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121030290369827023/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121030290369827023?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen  全程7分钟
帮我做一个 SVG 动画：拟人化的边牧从磨咖啡到手冲咖啡的动画。要精美细腻有特色，
打败了gpt 6.1 sol( 疑似6.2灰度，知道fable)
为啥写这个测试，
- 边牧造型的嘴筒子非常不容易显，特征也容易画错。
- 手的关节动作比骑自行车复杂，并且有大量物品交互
- 需要考虑正确的物品遮挡
```

### SVG animation of a pelican riding a bicycle

[@qingzhoucloud](https://x.com/qingzhoucloud/status/2121068143502397863) · 0:14 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121068143502397863/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121068143502397863?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
不正常的一次Gemini 4 Hydrogen 的鹈鹕测试

我想了半天找到了原因，主要是我在提示词后面加了一句：【尽你最大的能力】就导致不好看了，原本是想要更出色一些，实际上颜色和鹈鹕也不好看了，动作有些变形，可理解为ai过度发力导致.....

提示词：提示词：创建一个 HTML，内容是 SVG 绘制一个鹈鹕骑自行车的 2D 动画，你不需要任何测试，不要有任何限制，【尽你最大的能力】
```

### Music video titled Bloom in Color

[@DavidLi36143625](https://x.com/DavidLi36143625/status/2121972204665770012) · 0:57 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121972204665770012/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121972204665770012?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Today's Sharing

Bloom in Color

New Music Video made with @Grok @Imagine

Image: Grok Imagine Image 2.0 (via AI SDK)
Video: Grok Imagine Video 1.5 Lite (via AI SDK)
Scene/Prompt Design: Gemini 4 Hydrogen
Music: Suno
Pipeline Coding: DeepSeek

Each model does one part of the pipeline.
See the full prompt set used in the reply section below.
```

### Elysium of porcelain and gold music video

[@DavidLi36143625](https://x.com/DavidLi36143625/status/2127262417864605789) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2127262417864605789/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2127262417864605789?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Today's Sharing

Elysium of Porcelain and Gold

New Instrumental Music Video made with @Grok @Imagine

Scene/Prompt Design: Gemini 4 Hydrogen
Image/Video: Grok Imagine
Music: Suno

See the full prompt set used in the reply section below.

Note: This video project was inspired by the quoted post. Thanks to @RockGrokAI for sharing the prompt.
```

### Fight at the wet market realistic video

[@DavidLi36143625](https://x.com/DavidLi36143625/status/2127951395286593653) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2127951395286593653/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2127951395286593653?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Today's Sharing

Fight at the Wet Market

New Realistic Fighting Video made with @Grok @Imagine

Image/Video: Grok Imagine
Scene/Prompt Design: Gemini 4 Hydrogen

See the prompt set used in the reply section below.
```

### Realistic sword fighting scene video

[@DavidLi36143625](https://x.com/DavidLi36143625/status/2129975076145803681) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2129975076145803681/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2129975076145803681?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Today's Sharing

At the Mercy of Her Blade

New Realistic Fighting Video made with @Grok @Imagine

Image/Video: Grok Imagine
Scene/Prompt Design: Gemini 4 Hydrogen

See the prompt set used in the reply section below.
```

<a id="ui-demo"></a>

## Product UI

### A gym app landing page in React

[@J70427237](https://x.com/J70427237/status/2125547117490102599) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2125547117490102599/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2125547117490102599?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
I generated a landing page for a gym app using Antigravity with its default Gemini 4 Hydrogen model.

Here's the prompt I used:

"Build a landing page for a gym app with React Expo Go."

Here's what I got.

Honestly, I think it looks a little bloated. What do you guys think?
```

<a id="explainer"></a>

## Explainers

### Educational lesson transformed into an engaging video

[@smalkalbani](https://x.com/smalkalbani/status/2121844887033458954) · 0:20 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121844887033458954/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121844887033458954?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
حول درس إبنك الجامد إلى فيديو مثير للتعلم

استخدمت Gemini 4 hydrogen

الـ Prompt 👇
```

<a id="comparison"></a>

## Tests & comparisons

### Ghibli style tandem ride SVG generation comparison

[@marcthecreatorr](https://x.com/marcthecreatorr/status/2120956699951628637) · 0:28 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120956699951628637/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120956699951628637?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen vs Opus 5.5 (Tandem Ride SVG)

same prompt: create an SVG of a girl and her cat on joined bikes, golden hour, ghibli style

• opus 5.5 in claude code:  ~1 hr, ~$18 api cost
• gemini 4 hydrogen in cursor: ~15 mins, ~$0.9 api cost

opus took its time with the detailing (night mode, music) while hydrogen got the whole scene done faster for less than a dollar. 

which model did it better?
```

### Comparison of single-page website designs

[@SaiNemani1](https://x.com/SaiNemani1/status/2120960537639182703) · 1:04 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120960537639182703/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120960537639182703?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen is a BIG UPGRADE to Gemini 3.8 Flash in terms of intelligence, and speed!

Left: Gemini 4 Hydrogen HIGH
Right: Gemini 3.8 Flash HIGH

Prompt: "Make a single code page beautiful and creative website."
```

### Lion biking and juggling interactive SVG comparison

[@SahilPanhotra](https://x.com/SahilPanhotra/status/2120978349967458704) · 0:48 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2120978349967458704/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2120978349967458704?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
GEMINI 4 HYDROGEN VS GEMINI 4 CARBON

same interactive svg prompt: lion biking, juggling across 4 seasons + web audio sfx.

Carbon (bottom) actually nailed the crossing juggling arcs and even added winter breath puffs. 

Hydrogen (top) straight up faked the juggling by floating the balls in place though its season wipes and container clipping are way cleaner.

Carbon for raw detail & physics. Hydrogen for fast UI logic.
```

### Shakeable interactive snow globe generated by AI models

[@PokeBenchTV](https://x.com/PokeBenchTV/status/2121108468484460948) · 0:58 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121108468484460948/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121108468484460948?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
I gave Gemini 4 Hydrogen the same prompt as the others. Build a snow globe you can shake.

It finished so fast I could prompt it a few more times to improve it and still be done before the others.

Sol and Opus both built a lighthouse. I didn't tell them what to put inside.

Which one are you keeping on your desk?
```

### Four Gemini models building a 3D trebuchet game

[@StatsWire](https://x.com/StatsWire/status/2121226579141386285) · 0:45 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121226579141386285/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121226579141386285?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Same prompt. 4 Gemini models. One challenge.

Build a playable 3D Medieval Trebuchet Castle Siege with 300–600+ rigid-body stone blocks.

Here are the results:

Gemini 3.8 Flash (High)
4m 16s | 43.4K output tokens | 2,061 LOC

Gemini 4 Argon (High)
14m 27s | 45.9K output tokens | 2,149 LOC

Gemini 4 Carbon (High)
23m 33s | 83.6K output tokens | 3,049 LOC

Gemini 4 Hydrogen (Extra High)
10m 03s | 76.3K output tokens | 2,780 LOC

Flash was the fastest. Carbon generated the most code. Hydrogen finished in less than half Carbon's time.
```

### Multi-style running cat stop motion comparison

[@TypingMindApp](https://x.com/TypingMindApp/status/2121228272495419480) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-argon/2121228272495419480/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121228272495419480?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen just dropped...

So we gave it, GPT-6.1 Sol, Claude Sonnet 5.5 and Claude Opus 5.5 the same prompt: stop motion of a cat running in place, every frame drawn in a different art style 🐈

Opus 5.5 is still the best here, but Hydrogen comes surprisingly close for only $0.9.
```

### Stickman versus cursor animation model comparison

[@DanielZambrini](https://x.com/DanielZambrini/status/2121289822677483740) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121289822677483740/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121289822677483740?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini Hydrogen 4 vs Fable 5.2 - Stickman Vs Cursor

The objective here is just to show that while being a smaller model, Hydrogen can still produce a fairly good result.

Fable is obviously better, but if I were in a hurry and wanted to save cash, I would still be fine with Hydrogen

Prompt in the first comment
```

### Comparison of night Tokyo scene generation models

[@sprinntt](https://x.com/sprinntt/status/2121378834687610966) · 0:19 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121378834687610966/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121378834687610966?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Night Tokyo 04, one prompt, four labs

- Claude Fable 5.2 (medium): $7.11 - 20 min
- GPT-6 Astra (xhigh): $2.11 - 13 min
- Gemini 4 Hydrogen (xhigh): $2.25 - 20 min
- Gemini Orchestrator (Argon + Hydrogen): $1.29 - 14 min

Astra looks plain here but has the most detail up close

Which one would you keep?
```

### Comparing four AI models on cloud video generation

[@EnvolDev](https://x.com/EnvolDev/status/2121701704139956250) · 0:25 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2121701704139956250/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121701704139956250?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Fable 5.2 vs Gemini 4 Hydrogen vs Opus 5.5 vs GPT-6 Astra ☁️

Gemini 4 Hydrogen made the whole film for $6.21. 🤯
But it's the least good of all. 😬

Same prompt: Rio Above the Clouds
Opus 5.5: $60.89 · 2h 19m 35s
Fable 5.2: $76.04 · 1h 59m 11s
Gemini 4 Hydrogen: $6.21 · 1h 33m 48s
GPT-6 Astra: $16.89 · 34m 06s

And this time it ran on Extra High. In my last test, it could only run on High. So no excuses.

I know I can't compare it to frontier models like Fable 5.2 or Opus 5.5.
But the result was not good at all.

GPT-6 Astra cost only $10.68 more, finished almost 1 hour faster, and made a better film.

I'm not impressed at all by Hydrogen on this one. 🤦

What do you guys think? 👀
```

### Comparing Three.js lava flow across Gemini models

[@teddyaisi](https://x.com/teddyaisi/status/2121977175612219870) · 0:20 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2121977175612219870/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2121977175612219870?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Carbon vs Gemini 4 Argon vs Gemini 4 Hydrogen

The Three.js task: thick lava swells, splits its dark crust and folds down rock steps in a violet basalt gorge at twilight. 

Which version best conveys the lava’s weight as it bulges and spills over each ledge? 👇
```

### Comparing three AI models on an Earth visualization

[@Dain0x](https://x.com/Dain0x/status/2122075114883690862) · 0:43 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-argon/2122075114883690862/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122075114883690862?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
3 AI MODELS. ONE EARTH. ONE PROMPT
THE DIFFERENCE IS HARD TO IGNORE.

The creator says all three received the same prompt.

→ Top: Gemini 4 Hydrogen
→ Middle: GPT-6.2 Sol
→ Bottom: Claude Fable 5.2

Watch the globe, then watch the details:
the lighting, the camera, the way the interface holds together as the view changes.

For me, Fable wins this visual comparison.
The depth and lighting make the whole scene feel more convincing.

One example doesn’t settle which model is best.
But it does make a good blind test:

Hide the names. Which one would you pick?
```

### Comparing four AI models on cathedral prompt

[@EnvolDev](https://x.com/EnvolDev/status/2122105333887934810) · 0:25 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2122105333887934810/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122105333887934810?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen vs Gemini 4 Carbon vs GPT-6.1 Sol vs Muse Spark 1.3 🧊

Google vs OpenAI vs Meta. One prompt. 🤯

Same prompt: Cathedral of Ice
Gemini 4 Hydrogen: $4.27 · 1h 23m 40s
Gemini 4 Carbon: $8.83 · 2h 39m 10s
GPT-6.1 Sol: $3.11 · 54m 19s
Muse Spark 1.3: $5.56 · 2h

GPT-6.1 Sol was the cheapest and the fastest of all four. 😱

Almost 3x cheaper and almost 3x faster than Gemini 4 Carbon.

Which one would you pick? 👀
```

### Comparing AI models for an electric motor simulation

[@analogalok](https://x.com/analogalok/status/2122221106304352257) · 0:13 · [Watch](https://www.sandbase.ai/lab/media/x/qwen4-max/2122221106304352257/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122221106304352257?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Qwen 4 Max Vs Qwen 3.8 Max Vs Gemini 4 Hydrogen

Prompt:
create a very realistic animation of how an electric motor works showing everything clearly even the magnetic field, electrons etc. single html file. use any libs via cdn

Gemini 4 Hydrogen did the best overall job on 3D realism and visual clarity, modeling a proper curved horseshoe magnet, detailed commutator, and phase by phase physics explanations without visual clutter. 

Qwen 4 Max offered the richest lab dashboard, adding a physical DC battery, live waveform graph, and friction controls though its dense glowing overlays crowded the center. Qwen 3.8 Max had the simplest 3D scene but stood out for its helpful synchronized 2D schematic view.
```

### Comparison of models building Minecraft from code

[@x_Kuro_](https://x.com/x_Kuro_/status/2122345434567905500) · 0:16 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122345434567905500/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122345434567905500?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Qwen4-Max vs Gemini 4 Hydrogen vs Claude Fable 5.2

same prompt: build Minecraft in a single HTML file. one shot, no edits

Claude and Gemini nailed it. Qwen's whole world rendered black 💀

turns out it was one line. it read its own textures upside down. one fix and its world was actually the prettiest

which one would you trust with your game?
```

### Testing three AI models on a walking simulation

[@noclipepe](https://x.com/noclipepe/status/2122349082723176738) · 0:58 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122349082723176738/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122349082723176738?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
I forced Fable 5.2, Qwen 4 Max and Gemini 4 Hydrogen to learn how to walk

Same prompt. Real neural networks + genetic algorithm.

Gemini beat Fable by 10 cm. On its knees.
Fable is the only one that actually walks.

Fable 5.2
· 29 generations
· best: 7.4 m
· 1h 34m to build

Gemini 4 Hydrogen
· 27 generations
· best: 7.5 m
· 36m 43s to build

Qwen 4 Max
· 32 generations
· best: 6.1 m
· 1h 6m to build
```

### Comparing four AI models creating an animated SVG

[@RezAIT00](https://x.com/RezAIT00/status/2122353119749361808) · 0:18 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122353119749361808/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122353119749361808?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Qwen 4 Max vs Fable 5.2 vs GPT Astra vs Gemini 4 Hydrogen

Same prompt: an animated SVG of a pelican riding a zebra riding a horse

One took 6 minutes. One took 34.

Can you guess which model made which?

Answers will be revealed ~2 hours :)
```

### Comparison of cathedral of ice generation models

[@realdrovex](https://x.com/realdrovex/status/2122424452885717358) · 0:25 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2122424452885717358/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122424452885717358?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen vs Gemini 4 Carbon vs GPT-6.1 Sol vs Muse Spark 1.3 🧊

Google vs OpenAI vs Meta. One prompt. 🤯

Same prompt: Cathedral of Ice
Gemini 4 Hydrogen: $4.27 · 1h 23m 40s
Gemini 4 Carbon: $8.83 · 2h 39m 10s
GPT-6.1 Sol: $3.11 · 54m 19s
Muse Spark 1.3: $5.56 · 2h

GPT-6.1 Sol was the cheapest and the fastest of all four. 😱

Almost 3x cheaper and almost 3x faster than Gemini 4 Carbon.

Which one would you pick? 👀
```

### Four AI Models Compare a Horse Galloping Through Water

[@SamgreyAi](https://x.com/SamgreyAi/status/2122440859891409372) · 0:12 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2122440859891409372/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122440859891409372?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen just built a horse out of Minecraft blocks and called it a day 

Same prompt, 4 AI workflows: a horse galloping through water.

Same horse, same lake, but the gap between the results is brutal 

The horse racing department is cooked

🥇 Fable 5.2 → low-poly horse in a low-poly world, huge water splashes and a gallop that actually looks heavy

🥈 Gemini 4 Carbon → warm sunset canyon, smooth horse and a very cinematic look

🥉 GPT-6 Astra → beautiful mountains and forest, but a low-poly horse inside a realistic world

💀 Gemini 4 Hydrogen → somehow a black voxel horse that looks like it escaped from Minecraft

The interesting part isn’t the horse

It’s how the legs, the splashes and the reflections work together

Pretty lighting can’t save you if the water doesn’t react to every hoof

Fable made the whole scene feel like one world, while Astra’s horse and background look like they belong to different games

At this point AI doesn’t need better horses

It needs to learn how water works 

Which horse would you pick?
```

### Four models generating humpback whale breach in Three.js

[@teddyaisi](https://x.com/teddyaisi/status/2122544449968373997) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2122544449968373997/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122544449968373997?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Claude Fable 5.2 vs Gemini 4 Carbon vs GPT-6-Astra vs Gemini 4 Hydrogen

Same prompt. Build a 20-second Three.js humpback whale breach off Icelandic basalt stacks, from bursting out of the swell and rolling mid-air to a broadside slam and final tail lift.

Claude Fable 5.2 (Top left): $19.07 · 71m29s · xhigh
Gemini 4 Carbon (Top right): $13.11 · 163m18s · high
GPT-6-Astra (Bottom left): $11.10 · 72m45s · xhigh
Gemini 4 Hydrogen (Bottom right): $4.27 · 37m27s · xhigh

Fable 5.2 runs 4.5x Hydrogen's API spend for better lighting and a cleaner final beat. 

Which one would you actually pay for?👇
```

### Single-Cylinder Engine Cross-Section Compared Across Four Models

[@kinderlayer](https://x.com/kinderlayer/status/2122651038029086720) · 0:12 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122651038029086720/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122651038029086720?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
ok this is getting out of hand - four models built the same engine, and one of them costs way more to run than the rest.

same prompt, four models, a single-cylinder engine firing in cross-section. fuel flowing, piston driving, cams spinning.

Claude Fable 5.2 · GPT-6 Astra · Gemini 4 Argon · Gemini 4 Hydrogen

one packed it with detail and fuel spray. one went clean and industrial. one got busy with twin gears up top. one stripped it leaner and sharper.

the catch: the fancier the model, the more it burns to run. I didn’t touch a frame and I’m not telling you which one costs the most - you call it: which engine looks like the one actually worth paying for?

drop your pick
```

### Three.js 3D roc animation comparison

[@vincent_ddup](https://x.com/vincent_ddup/status/2122941884192407650) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2122941884192407650/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2122941884192407650?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
同一个模型为什么差异会这么大？GPT 6.2 到底是什么样的一种存在？

早上做了一版鹕骑自行车海滨浴场版本。
我有一个非常详细的提示词，给到 6.2 Sol 做了一版之后，再稍微调整了一版细节，两版出来的效果就在上一篇帖子发布的录屏。
我觉得非常的惊艳！！！

但是刚刚我用一个同样的很简洁的提示词，让它做一个大鹏展翅的 3D 动画，结果就做成这个样子。
1. 第一版本是用 GPT 6.2 Astra 做的。
2. 第二个版本是用 Gemini 4 Hydrogen 做的。

提示词如下：

给我用 three.js 设计一个大鹏展翅的 3D 动画。并适配手机版本。
```

### Peacock dance animation comparison across four models

[@CodeByPoonam](https://x.com/CodeByPoonam/status/2123028120483901925) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2123028120483901925/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2123028120483901925?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
$20 CLAUDE OPUS 5.5 VS FREE HY4 FLASH ON MY PEACOCK DANCE TEST

Same prompt. Same settings. One shot.

· Tencent Hy4 flash (WorkBuddy):  free
· Gemini 4 Hydrogen: $1.50/mo
· GPT-6 Astra: $20/mo
· Claude Opus 5.5: $20/mo

Pick your winner.. Full Breakdown with Prompt👇
```

### Electric motor animation comparison across three models

[@isagi1000x](https://x.com/isagi1000x/status/2123166994426220812) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2123166994426220812/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2123166994426220812?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Qwen 4 Max vs Qwen 3.8 Max vs Gemini 4 Hydrogen. 

I gave all three models the exact same prompt:

Prompt:
"Create a very realistic animation showing how an electric motor works. Clearly visualize everything, including magnetic fields, electrons, and the internal components. Deliver it as a single HTML file using any libraries via CDN."

Here's how they compared:

 Gemini 4 Hydrogen — Best Overall

It delivered the strongest combination of 3D realism and visual clarity. A properly curved horseshoe magnet, detailed commutator, and phase-by-phase physics explanations, all without overwhelming the scene with visual clutter.

 Qwen 4 Max — Best Interactive Dashboard

It went all out on the lab experience, adding a physical DC battery, live waveform graph, and friction controls. However, the glowing overlays made the center of the animation feel a little crowded.

 Qwen 3.8 Max — Best Learning Companion

It had the simplest 3D environment, but made up for it with a helpful synchronized 2D schematic that made understanding the motor's operation easier.

My verdict:

- Best 3D realism and clarity: Gemini 4 Hydrogen.
- Richest interactive experience: Qwen 4 Max.
- Best supporting educational view: Qwen 3.8 Max.

Three models. One prompt. Three very different approaches to explaining the same physics.

Which result would you pick?
```

### A rainy city street web page comparison

[@aapakari](https://x.com/aapakari/status/2124623671562273248) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2124623671562273248/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2124623671562273248?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
One prompt, two models: "a rainy city street at night", as one web page.

Gemini 4 Hydrogen (high): 1 min 48 s, $0.20
Grok 4.7 (high): 20 min 14 s, $0.72

Hydrogen was 11x faster at under a third of the price.

Which one would you ship?
```

### Harbor Ferris wheel animation performance comparison

[@aapakari](https://x.com/aapakari/status/2125196960399303126) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2125196960399303126/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2125196960399303126?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
One prompt: animate a harbor Ferris wheel at night with fireworks and reflections.

Gemini 4 Hydrogen (Antigravity, high) · 1m 29s · $0.17
NEW HungerG stealth model (OpenCode, default) · 2m 25s · currently free

Hydrogen ran 1.6x faster with brighter reflections; HungerG used 6.5x more reasoning tokens. Which wins?
```

### A coral reef with schools of fish

[@aapakari](https://x.com/aapakari/status/2125560102988186051) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2125560102988186051/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2125560102988186051?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
One prompt, two models: "a coral reef with schools of fish", as one web page.

Gemini 4 Hydrogen (high): 1 min 20 s, $0.17
LongCat 2.5 (default setting): 5 min 43 s, $0.036

Hydrogen finished 4 minutes sooner for 13 cents more.

Which one would you ship?
```

### Animated SVG of a lighthouse in a storm

[@sergeo_n](https://x.com/sergeo_n/status/2125606026011365475) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2125606026011365475/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2125606026011365475?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen vs Gemini 4 Neon

Same prompt, pure code, no video generation

An animated SVG of a lighthouse in a storm, waves moving, light rotating.

Top: Hydrogen
Bottom: Neon

> Both took 10 minutes.
> Hydrogen cost $1.57 to run.
> Neon cost $1.64 to run.

7 cents and zero minutes between them.
So the only difference is on screen.

Watch both loops and tell me: where did Neon's extra 7 cents go, because I cannot see it.
```

### Campfire in pine forest webpage model comparison

[@aapakari](https://x.com/aapakari/status/2125914972915900424) · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2125914972915900424/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2125914972915900424?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
One prompt, two models: "a campfire in a pine forest at night", as one web page.

Gemini 4 Hydrogen (high): 1 min 21 s, $0.17
MiniMax M3.1 Flash (default setting): 1 min 01 s, $0.014

MiniMax was faster and over 12x cheaper.

Which one would you ship?
```

### Three.js ocean suspension bridge model comparison

[@sergeo_n](https://x.com/sergeo_n/status/2125963571548828025) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2125963571548828025/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2125963571548828025?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
Gemini 4 Hydrogen vs Gemini 4 Neon, round 2

Same prompt, Three.js only, no skills:
a cinematic 3D suspension bridge over an ocean strait,
30 seconds, sunset into night, live traffic, moving water.

Top: Neon, 13 minutes
Bottom: Hydrogen, 11 minutes

Hydrogen was faster.
And its water actually looks and moves like water.
Could it be the harnes?

Round 1 was a 7 cent draw.
Round 2 is not close.

Watch the ocean in both, then tell me: is Neon losing its edge, or did Hydrogen just get lucky with this prompt?
```

### Camera passing through glass in a snow globe

[@SKYEVAL_AI](https://x.com/SKYEVAL_AI/status/2126182622577774853) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2126182622577774853/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2126182622577774853?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
The Ultimate AI Video Challenge: Passing the camera THROUGH glass. ❄️
 
Gemini 4 Carbon VS Gemini 4 Hydrogen VS Gemini 4 Neon
 
Same prompt: Orbit a snow globe beside a warm fire, then push the camera through the glass into the winter scene inside.
 
Here is how they handled the physics:
 
Gemini 4 Neon (Winner):

• The Win: The only model that actually attempted the camera transition. Gorgeous low poly 3D world with fantastic atmospheric lighting.

• The Catch: It slightly clips the geometry during the transition, but it's the most visually coherent attempt overall.
 
Gemini 4 Carbon:

• The Fail: The glass reflection causes extreme overexposure and glare, washing out all structural details. It also skips the transition, jumping straight inside.
 
Gemini 4 Hydrogen:

• The Fail: Ignored the complex lighting requirements (glass refraction/warm firelight), resulting in a flat, low detail render. Like Carbon, it also hard cuts straight inside, skipping the glass-piercing shot.
 
The Verdict:
Prompting for complex spatial transitions is still a huge blind spot. Carbon and Hydrogen opted for a hard cut to avoid rendering the glass, while Neon was the only one brave enough to animate the push through.
 
Watch the 15s side by side video below to see exactly when they break. 👇
 
Which model's approach do you prefer?
 
#Gemini #AIVideo #GenerativeAI #TechBenchmark #AI
```

### Running lion HTML animation comparison across models

[@Kresnik_00](https://x.com/Kresnik_00/status/2127393268900188331) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-hydrogen/2127393268900188331/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2127393268900188331?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
심심해서 해 보았습니다. 작업리더는 opus5.5였어요

진행 방식
- 모델마다 "노을 지는 사바나에서 갈기 있는 수사자가 왼쪽에서 오른쪽으로 달리는 800x800 HTML 애니메이션"을 한 번에 짜게 했어요. 외부 이미지와 라이브러리는 금지했고, 렌더링해 보고 고치는 것도 금지했어요
- 결과물은 손대지 않았어요. 각 HTML을 30fps로 프레임마다 찍어서 이름표만 붙였어요

모델 별 특징
- Fable: 사자를 가장 크게 그렸고 화면 가운데에서 계속 달려요. 다리 움직임도 가장 자연스러워 보여요
- Opus, Sol, Grok: 사자가 화면을 가로질러 지나가는 방식이라 사자가 안 보이는 순간이 있어요. Sol은 사자가 작고 화면 끝에 있는 시간이 길어요
- Astra: 사자가 작고 단순하지만 달리는 동작은 깔끔해요
- Gemini Hydrogen: 다리가 관절 인형처럼 꺾여서 로봇 사자 같아요
```

### Comparison of 3D pinball games in Three.js

[@selcamx](https://x.com/selcamx/status/2127562400023146821) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2127562400023146821/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2127562400023146821?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
gemini 4 carbon doubles in price tomorrow (dec 1), so i gave carbon and hydrogen the exact same 1-shot three.js prompt: working 3d pinball with auto-flippers

gemini 4 carbon: 10m 55s ($1.41)
gemini 4 hydrogen: 1m 59s ($0.25)

carbon built a full multiball cabinet and hit a 5x combo by frame 75
```

### An interactive 3D underwater town

[@SKYEVAL_AI](https://x.com/SKYEVAL_AI/status/2128051570063417734) · [Watch](https://www.sandbase.ai/lab/media/x/gemini-4-carbon/2128051570063417734/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/gemini-4-hydrogen/2128051570063417734?utm_source=github&utm_medium=docs&utm_campaign=awesome-gemini-4-hydrogen&utm_content=prompt-index)

```text
SKYEAVL Showcase: 3D underwater town.

We put three Gemini models in the same 3D environment to see who actually understands spatial logic.
 
Gemini 4 Carbon VS Gemini 4 Neon VS Gemini 4 Hydrogen

Same prompt. 3D underwater town. But who built the best interactive mechanics?
 
We tested them to see if they can generate truly explorable 3D environments. Here is how they performed:
 
Gemini 4 Carbon
Supported basic keyboard movement and simple navigation.

Time: 625.4s

Tokens: 46922
 
Gemini 4 Neon
Strong spatial awareness. Allowed full camera rotation and supported swimming mechanics in the deep sea area.

Time: 501.7s

Tokens: 52060
 
Gemini 4 Hydrogen
The most immersive exploration loop. Successfully implemented E key interactions for deeper engagement.

Time: 243.4s

Tokens: 38137
 
Rendering a 3D model is easy. Making it interactive is the real challenge.
 
Look at the data. Gemini 4 Hydrogen built the most complex mechanics with the shortest time and the lowest token usage. That is a massive generation gap.
 
Watch the side by side Three.js comparison below.
 
Which model wins this round for you?
 
#Gemini #Threejs #3D #WebDev #GameDev
```
