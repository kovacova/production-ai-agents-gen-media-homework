# Production AI Agents for Generative Media: Homework

My homework for the DataTalksClub course [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation).

## Homework 1: GPU Media Worker

**Idea:** Pip, the small glowing guardian spirit of *Hollow*, shown in 10 moods. It's the start of a consistent mascot set.

![Pip in 10 moods](hw1/runs/pip-grid.png)

| | |
|---|---|
| Model | Sana 1600M (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`) |
| Modality | Image, 512×512 |
| Run | Nebius Serverless AI Endpoint, called from my laptop |
| GPU | L40S, preemptible, `eu-north1`, $0.81/h |
| Median generation time | **4.03 s** per image (10 images, one run, warm-up excluded) |
| Projected cost per asset at N = 1000 | **≈ $0.00097** |

The cost per asset at N = 1000 is `F / N + c`:
- `F` is the startup plus model load, about 300 s (an estimate) at $0.81/h, so $0.0675 per run.
- `c` is the median generation time at $0.81/h, so $0.000906 per image.

- Notebook: [hw1/hw1-pip.ipynb](hw1/hw1-pip.ipynb)
- Images and timings: [hw1/runs/](hw1/runs/) ([metrics.json](hw1/runs/metrics.json))

## Homework 2: Media Agent

**Idea:** an agent that starts its own GPUs to make Leo's birthday card (a red bicycle), and a judge agent that reviews keyframes before any video is made.

![One of the keyframe options for Leo's card](hw2/out/jobs/images-20261214-102545/image-0.png)

| | |
|---|---|
| Agent model | GLM-5.3-Flash on Nebius Token Factory, with fallbacks |
| Image model | Sana 1600M, 832×480 |
| Run | Nebius Serverless AI Endpoint and Job, started by the agent |
| GPU | H100, spot, `eu-north1`, $2.07/h |

| Question | Answer |
|---|---|
| Q1. Tool calls in the Endpoint run | **3** (`start_endpoint`, `generate_image`, `stop_endpoint`) |
| Q2. Keyframe options made | **4** |
| Q3. Cost per image in the Job | **≈ $0.03** (208 s for 4 images, $0.119 per Job) |
| Q4. PASS count with the shorter brief | **2** |
| Q5. Verdicts matching the reference | **15** of 15 |
| Q6. Reviews with one batch | **2** (no PASS, so no video) |

- Notebooks: [hw2/hw2-03-gpu-tools.ipynb](hw2/hw2-03-gpu-tools.ipynb) (Q1–Q3) and [hw2/hw2-04-judge-loop.ipynb](hw2/hw2-04-judge-loop.ipynb) (Q4–Q6)
- Generated images and timings: [hw2/out/](hw2/out/) ([metrics.json](hw2/out/jobs/images-20261214-102545/metrics.json))
- The helper scripts and the images in [hw2/judge-fixtures/](hw2/judge-fixtures/) come from the course.
