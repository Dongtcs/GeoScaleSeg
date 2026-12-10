<div align="center">
  <h2><strong>GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing</strong></h2>
  <h5>
    <em>
      Dongchen Si<sup>1</sup>,
      Di Wang<sup>1,2,†</sup>,
      Mingzhen Xu<sup>1</sup>,
      Erzhong Gao<sup>3</sup>,
      Jing Zhang<sup>1</sup>,
      Bo Du<sup>1,2,†</sup>
    </em>
    <br><br>
    <sup>1</sup> Wuhan University, China,<br/>
    <sup>2</sup> Zhongguancun Academy, China,<br/>
    <sup>3</sup> University of Science and Technology of China
  </h5>
  <h5>
    <sup>†</sup> Corresponding authors
  </h5>
  <p>
    <a href="https://arxiv.org/abs/2612.09637">
  <img src="https://img.shields.io/badge/arXiv-2612.09637-b31b1b?logo=arxiv" alt="Paper">
</a>
  </p>
</div>

## 🔥 News

<!-- - **2026-10-08:** ✅ Code and pretrained model weights are now publicly available! -->
- **2026-12-10:** 🚀 Code release coming soon!

## 📚Contents

- [📚Contents](#contents)
- [🔍Introduction](#Introduction)
- [🛠️Methodology](#️methodology)
- [🎨Visualization](#️Visualization)
- [🔗Citation](#citation)

## 🔍Introduction

Remote sensing imagery exhibits wide-ranging ground sampling distances, leading to drastic differences in object scales and spatial details. However, existing instruction-driven segmentation models largely overlook GSD variations, limiting their cross-resolution localization and boundary delineation capabilities. To bridge this gap, we introduce GeoScaleSeg-1M, the first million-scale multi-GSD instruction segmentation dataset curated via an automated mask-filtering and reasoning-guided generation pipeline. Spanning GSDs from 0.05m to 153m, GeoScaleSeg-1M contains 768K images, 50 categories, 2.24M mask instances, and 1M image-mask-instruction triplets, alongside GeoScaleSeg-Bench for holistic cross-scale evaluation. Furthermore, we propose GeoScaleSeg, a scale-aware vision-language model employing a dual-branch teacher-student training paradigm with single-branch inference. To align cross-scale representations, GeoScaleSeg incorporates Hierarchical Region-Balanced Spatial Consistency  to stabilize macro-level backbone features for small and multi-scale targets, and Semantic-Conditioned Affinity Distillation to preserve micro-level boundary structures within the pixel decoder. Extensive experiments show that GeoScaleSeg achieves state-of-the-art performance on GeoScaleSeg-Bench and demonstrates strong zero-shot and multi-task generalization. 

## 🛠️Methodology

![GeoScaleSeg architecture](figure/model_01.png)

<p align="center">
  <strong>Figure 1. Overall framework of GeoScaleSeg.</strong>
  The upper part illustrates the model architecture and processing pipeline, while the lower part details the two proposed key modules, HRSC and SCAD.
</p>
GeoScaleSeg is a scale-aware vision-language model for instruction-driven remote sensing segmentation. It adopts a weight-sharing dual-branch teacher–student framework during training and a single-branch architecture for inference, built upon Swin Transformer V2-L, Qwen3-1.7B, and a Mask2Former-based decoder.

To achieve cross-scale consistency, GeoScaleSeg introduces two complementary modules: Hierarchical Region-Balanced Spatial Consistency (HRSC), which enhances hierarchical semantic consistency across different object scales, and Semantic-Conditioned Affinity Distillation (SCAD), which preserves fine-grained spatial structures and object boundaries through semantic-guided affinity distillation.

## 🎨 Visualization

<p align="center">
  <img src="figure/qualitative_results.png"
       width="100%"
       alt="Qualitative Segmentation Results">
</p>
<p align="center">
  <strong>Figure 2. Qualitative segmentation results of GeoScaleSeg across different ground sampling distances.</strong>
  The results demonstrate the model's segmentation capability across diverse remote sensing scenes and object categories, with comparisons between input images, ground-truth masks, and predictions.
</p>

<p align="center">
  <img src="figure/heat_map_01.png" width="100%" alt="GeoScaleSeg Feature Visualization">
</p>

<p align="center">
  <strong>Figure 4. Visualization of feature heatmaps under varying resolution degradation levels.</strong>
  The heatmaps illustrate the semantic similarity between segmentation tokens [SEG] and decoder features across different GSDs, comparing models with and without SCAD.
</p>



## 🔗Citation

If you use GeoScaleSeg in your research, please cite:

```bibtex
@article{si_geoscaleseg,
  title         = {GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing},
  author        = {Si, Dongchen and Wang, Di and Xu, Mingzhen and Gao, Erzhong and Zhang, Jing and Du, Bo},
  journal       = {arXiv preprint arXiv:2612.09637},
  year          = {2026},
  eprint        = {2612.09637},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2612.09637}
}
```
