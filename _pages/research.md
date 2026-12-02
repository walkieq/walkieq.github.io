---
title: "Research"
permalink: /research/
excerpt: "Research on hardware-aware learning, compilers, and low-latency FPGA inference at the Bristol ECS Research Lab."
---

At the **Efficient Computing and Systems (ECS) Research Lab** at the University of Bristol, we design machine learning systems for settings where each inference must finish within a fixed time and fit on a limited amount of hardware.

## Hardware-aware learning and quantization

We incorporate hardware costs into training so that a model can learn where precision matters. [HGQ](https://arxiv.org/abs/2405.00645) learns fine-grained bit widths for neural networks. [HGQ-LUT](https://arxiv.org/abs/2604.22293) extends this approach to models that map directly onto FPGA lookup tables. Our TrustQAT work explores how quantization-aware training affects the reliability of a model's confidence estimates.

## Compilers and hardware generation

We build open-source tools that turn trained models and dataflow kernels into efficient FPGA implementations. [Alkaid](https://github.com/calad0i/alkaid) generates RTL or HLS-ready code for static dataflow kernels. [da4ml](https://github.com/calad0i/da4ml) optimizes fixed-point arithmetic, including in the [hls4ml](https://github.com/fastmachinelearning/hls4ml) workflow. [FQTree](https://github.com/ecs-bristol/FQTree) brings fine-grained quantization and hardware generation to boosted decision trees.

## Ultra-low-latency inference for science

We develop inference architectures for scientific instruments with fixed timing budgets. For particle physics, [LL-GNN](https://doi.org/10.1145/3640464) and [JEDI-linear](https://arxiv.org/abs/2508.15468) explore FPGA graph neural networks for event selection. [SCRAMJet](https://arxiv.org/abs/2611.00086) explores how a quantized transformer can meet the latency constraints of the HL-LHC Level-1 trigger.

## Featured projects

{% include featured-research.html %}

## Collaborate with us

I welcome collaborations with academic and industry teams working on FPGA accelerators, hardware-aware training, compiler toolchains, or real-time scientific instruments. If you have a workload with a specific timing or resource constraint, [email me](mailto:{{ site.author.email }}) with a brief description and the target platform.

[Selected publications]({{ '/publications/' | relative_url }}) · [Student opportunities]({{ '/join-us/' | relative_url }})
