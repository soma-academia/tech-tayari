---
id: j-gpu
track: junior
code: C3
name: The GPU
part: The chip behind games and AI
cbe: nice
extra: ai
strand:
video:
video_title:
video_channel:
explainer: gpu-parallel
---

# C3 · The GPU

## Read

### 🔺 Built from triangles

Everything in a 3D game or 3D map is built from many small triangles. The job of the GPU (Graphics Processing Unit) is to place all those triangles and colour them, extremely fast.

### 🎨 Painting pixels

Your screen is made of tiny dots called pixels. A Full HD (high definition) screen has about 2 million; a 4K screen has about four times as many — that's why 4K is heavier work.

### 🐜 Many small workers

A GPU has thousands of tiny cores that each colour a few pixels at the same time. Doing many small jobs in parallel is what makes graphics fast.

### 💡 Shading and light

Small programs called shaders add light, shadow and shine. Some GPUs do ray tracing — following how light really bounces — for realistic reflections, but it is heavy work.

### 🔍 Upscaling tricks

Techniques like DLSS (Deep Learning Super Sampling) and FSR (FidelityFX Super Resolution) render a smaller image then cleverly enlarge it, giving more frames per second for less work. Beyond games, GPUs also speed up video editing.

### 🧠 From pixels to AI

Colouring millions of pixels means doing the same kind of small sum again and again. Training AI (Artificial Intelligence) is also a huge number of small sums, mostly multiplying and adding. In both jobs, thousands of the sums can be done at the same time. That is why a chip designed for graphics turned out to be so good at AI.

### 🏢 Where the AI chips are

The biggest AI systems are trained on thousands of GPUs and similar chips working together in large buildings called data centres. Most chatbots run there too. Your phone sends the question and shows the answer, so you don't need an expensive computer to use AI.

## Listen

- The GPU draws what you see on the screen.
- 3D scenes are built from many small triangles.
- The screen is made of pixels; 4K has about four times as many as Full HD.
- A GPU has thousands of tiny cores colouring pixels at the same time.
- Doing many small jobs at once is what makes graphics fast.
- Shaders add light and shadow; ray tracing follows real light — heavy work.
- Training AI also needs millions of small sums, so chips built for graphics are good at AI too.
- Most chatbots run in data centres, so a simple phone is enough to use them.

## Mission: Resolution test

- Open the display settings and note the screen resolution (e.g. 1920x1080).
- If you can, play a video or game and note how smooth it feels.
- Lower the resolution one step and see if it feels smoother. Put it back after.

Question: Your screen resolution and whether lowering it felt smoother.

## Quiz

### 3D scenes are built from many...
- [x] Triangles
- [ ] Circles
- [ ] Straight lines only
- [ ] Letters and numbers
Why: 3D models are made of many small, flat triangles joined together; the GPU places them and works out how to colour them.

### The tiny dots on a screen are called...
- [x] Pixels
- [ ] Cores
- [ ] Triangles
- [ ] Frames
Why: A screen is a grid of pixels; each one shows a single colour, and together they make up the whole picture.

### A 4K screen has about how many times the pixels of Full HD?
- [x] 4 times
- [ ] 2 times
- [ ] The same number
- [ ] 10 times
Why: Full HD is 1920 × 1080 and 4K is 3840 × 2160: double the width and double the height gives four times the pixels.

### A GPU is fast because it...
- [x] Does many small jobs at the same time
- [ ] Has one very powerful worker for each job
- [ ] Runs at a much higher GHz than the CPU
- [ ] Stores the whole game inside its own chip
Why: A GPU has thousands of small cores working in parallel, which suits graphics, where millions of pixels need similar maths.

### Ray tracing follows...
- [x] How light really bounces
- [ ] The path of the mouse pointer
- [ ] How sound moves around a room
- [ ] The edges of each triangle only
Why: Ray tracing follows rays of light as they bounce off surfaces, which gives realistic reflections, shadows and lighting.

### DLSS/FSR give more FPS by...
- [x] Rendering smaller, then enlarging it cleverly
- [ ] Adding extra VRAM to the graphics card
- [ ] Switching off every shadow in the game
- [ ] Lowering the screen's refresh rate to 30 Hz
Why: The GPU draws each frame at a lower resolution, which is less work, then upscales it smartly so it still looks sharp.

### You ask a chatbot a question on a simple phone. Where is the answer usually worked out?
- [x] On powerful chips in a data centre
- [ ] On a large GPU inside the phone
- [ ] In the mobile network mast nearby
- [ ] On the phone's memory card
Why: Most chatbots run on GPUs and similar chips in data centres; the phone only sends your question and shows the answer.

### Why are GPUs much better than CPUs at training AI models and processing 3D graphics?
- [x] They have thousands of cores built for parallel maths
- [ ] They have a few very fast cores for one task at a time
- [ ] They store all the data on their own hard disk
- [ ] They run at a higher clock speed than any CPU
Why: AI and 3D graphics break into millions of small, similar calculations that thousands of GPU cores can work on at once.

### The dedicated high-speed memory on a graphics card is called...
- [x] VRAM
- [ ] SSD
- [ ] BIOS
- [ ] Flash drive
Why: VRAM (video RAM) sits on the graphics card next to the GPU and holds textures, frames and models for quick access.

### What do shaders do?
- [x] Add light, shadow and shine to a scene
- [ ] Store games when the power is off
- [ ] Connect the screen to the internet
- [ ] Cool the graphics card when it gets hot
Why: Shaders are small programs that run on the GPU and work out how light, shadow and shine should look on each surface.
