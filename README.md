[![Ruotian Zeng · 曾若天 · Physics-based simulation and computer graphics](cover.png)](https://zuotian1012.github.io/)

I study Artificial Intelligence at **Yuanpei College, Peking University**. I work on physics-based simulation and computer graphics, with a particular interest in how cloth folds, stretches and comes into contact with other surfaces.

[Personal website](https://zuotian1012.github.io/) · [Project demos](https://zuotian1012.github.io/#projects) · [zengruotian2024@stu.pku.edu.cn](mailto:zengruotian2024@stu.pku.edu.cn)

## [Progressive Dynamics for Cloth and Shells](https://github.com/zuotian1012/progressive_dynamics)

How can a simulation add detail to a moving mesh without losing its shape or motion? I’m studying nonlinear PSQ prolongation, contact checks during mesh refinement and different ways to update velocity. The repository includes a C++ mesh hierarchy builder, Python experiments and a modified libuipc CUDA backend.

[PSQ example](https://github.com/zuotian1012/progressive_dynamics/blob/main/examples/psq_demo.py) · [Validation results](https://github.com/zuotian1012/progressive_dynamics/blob/main/release/validation_full.json) · [Build guide](https://github.com/zuotian1012/progressive_dynamics/blob/main/docs/BUILD_RELEASE.md)

## [NeDO in High-Resolution Cloth Simulation](https://github.com/zuotian1012/nedo-research)

I studied how mesh resolution, contact forces and coarse corrections affect the Neural Deformable Optimizer (NeDO) by Zhou et al. I kept the network weights fixed and measured convergence and total time per simulation step.

Increasing the number of updates from 15 to 120 reduced the median relative residual in **15 of 16** cloth states. At step 92 on a 151 × 151 mesh, it rose from **12.99% to 27.04%**.

[Five-layer cloth demo](https://zuotian1012.github.io/#nedo) · [Findings](https://github.com/zuotian1012/nedo-research/blob/main/README.en.md) · [Repeated solves](https://github.com/zuotian1012/nedo-research/blob/main/research/reports/resk01/README.md) · [Reproduce the analysis](https://github.com/zuotian1012/nedo-research/blob/main/REPRODUCE.md)

## [Adaptive Jigsaw](https://github.com/zuotian1012/adaptive-jigsaw)

[![Adaptive Jigsaw · Learned visual features and conflict-driven self-correction](adaptive-jigsaw.webp)](https://zuotian1012.github.io/#adaptive-jigsaw)

I built a fixed-orientation jigsaw solver that matches pieces using CNN edge features, color and shape. When neighboring pieces conflict, it revisits the layout and, if needed, extracts the outlines again.

At the halfway training checkpoint, the solver reconstructed **1,446 of 1,500 JigShape puzzles exactly (96.40%)**. That’s 17 more than full search with the same gated CNN.

[Paper](https://github.com/zuotian1012/adaptive-jigsaw/blob/main/docs/adaptive-jigsaw.pdf) · [Results](https://github.com/zuotian1012/adaptive-jigsaw/blob/main/experiments/separated/half/scores.md) · [Correction cases](https://github.com/zuotian1012/adaptive-jigsaw/blob/main/experiments/separated/half/report.md) · [Reproduction guide](https://github.com/zuotian1012/adaptive-jigsaw/blob/main/half-run.md)

## Selected projects

| Project | What I explored |
| --- | --- |
| [**Genesis vs. Newton**](https://github.com/zuotian1012/genesis-vs-newton) | Compared robotics, cloth, fluids and other simulation demos on the same GPU. [Report and videos](https://github.com/zuotian1012/genesis-vs-newton/blob/main/report.md) |
| [**MMRest**](https://github.com/zuotian1012/MMRest) | Reproduced multimodal sentiment analysis experiments on MOSI and compared model components across three random seeds. |
| [**Dynamic NeRF**](https://github.com/zuotian1012/pku-cv-finalproj-nerf) | Reconstructed a moving LEGO scene and visualized its learned [deformation field](https://github.com/zuotian1012/pku-cv-finalproj-nerf/blob/main/task4/task4_deformation_heatmap.mp4). |
| [**Dress-1-to-3**](https://github.com/zuotian1012/dress1to3_repro) | Built a simplified garment draping prototype with manual patterns and PBD/XPBD cloth simulation. |

**Languages and tools** · C++ · Python · CUDA · GLSL · PyTorch · CMake · xmake
