# KANSteer: Non-Linear Activation Steering in Text-to-Image Models

**Muhammad Atif Butt**<sup>1,2</sup>, **Paweł Skierś**<sup>3,4</sup>, **Joost van de Weijer**<sup>1,2</sup>, **Kamil Deja**<sup>3,4</sup>

<sup>1</sup> Computer Vision Center, Spain &nbsp; <sup>2</sup> Universitat Autònoma de Barcelona, Spain &nbsp; <sup>3</sup> Warsaw University of Technology, Poland &nbsp; <sup>4</sup> IDEAS Research Institute, Poland

> **Accepted at ICLR 2027** 🎉

Official repository of **Beyond the Linear Representation Hypothesis: Non-Linear Activation Steering in Text-to-Image Models**.

[![Project page](https://img.shields.io/badge/Project-Page-1f9e89.svg)](https://moatifbutt.github.io/projects/kansteer/)
[![Paper](https://img.shields.io/badge/Paper-arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.06945)

> 🚧 **Code will be released soon.** Star or watch this repository to be notified.

<p align="center"><a href="https://github.com/moatifbutt/kansteer/blob/main/assets/kansteer_promo.mp4"><img src="assets/kansteer_promo.gif" alt="KANSteer sliders for seasons, building decay, dog aging and facial emotion" width="540"></a><br><a href="https://github.com/moatifbutt/kansteer/blob/main/assets/kansteer_promo.mp4">Watch the full video</a></p>

## Overview

Activation steering usually adds one fixed direction to the activations of a model. Many visual concepts do not follow a straight line in activation space, so a fixed direction tends to hold the source attribute and then jump to the target, skipping the states in between.

KANSteer learns a **curve** through the intermediate states of a concept and steers along it with a single scalar strength. Across 52 ordered concepts on FLUX.1 and SANA, it traverses intermediate attributes more faithfully than existing linear and non-linear steering methods, and extends to attributes withheld from fitting.

<p align="center"><img src="assets/qualitative_results.jpg" alt="KANSteer compared with linear steering on eight concepts" width="90%"></p>

## Method

<p align="center"><img src="assets/method.jpg" alt="Overview of KANSteer" width="90%"></p>

1. **Generate** images for five ordered attributes of a concept from the same seed, and read the delta activations of one transformer block.
2. **Fit** two small Kolmogorov-Arnold Networks. The encoder `e` maps an activation to a scalar coordinate `z`, and the trajectory `γ` maps `z` back to activation space. A reconstruction loss matches the observed differences between attributes, and a monotonicity loss keeps the coordinates in order.
3. **Steer** by shifting the coordinate and adding the displacement along the curve, `x' = x + γ(e(x) + α) − γ(e(x))`.

Linear steering is the special case in which the trajectory is a straight line.

## Results

Averages over 52 concepts.

| Model | Method | dir-CLIP ↑ | CLIP-I ↑ | CLIP-T2I ↑ | LPIPS ↓ | FID ↓ | FVU ↓ |
|---|---|---|---|---|---|---|---|
| FLUX.1 | Linear | 0.102 | 0.833 | 0.524 | 0.457 | 51.86 | 0.647 |
| FLUX.1 | **KANSteer** | **0.137** | **0.853** | **0.561** | **0.397** | **27.15** | **0.491** |
| SANA | Linear | 0.091 | 0.849 | 0.539 | **0.313** | 32.82 | 0.745 |
| SANA | **KANSteer** | **0.115** | **0.898** | **0.575** | 0.357 | **29.10** | **0.513** |

The comparison with all baselines is on the [project page](https://moatifbutt.github.io/projects/kansteer/).

## Release plan

- [ ] Activation extraction and KANSteer fitting code
- [ ] Steering code for FLUX.1 and SANA
- [ ] Prompts for the 52 ordered concepts
- [ ] Evaluation scripts

## Citation

```bibtex
@article{butt2026beyond,
  title={Beyond the Linear Representation Hypothesis: Non-Linear Activation Steering in Text-to-Image Models},
  author={Butt, Muhammad Atif and Skier{\'s}, Pawe{\l} and Van De Weijer, Joost and Deja, Kamil},
  journal={arXiv preprint arXiv:2610.06945},
  year={2026}
}
```

## Contact

For questions, please open an issue or contact [Muhammad Atif Butt](mailto:mabutt@cvc.uab.es).
