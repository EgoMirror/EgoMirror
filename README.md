# EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data

<div align="center">
  <p>
    <a href="https://hwfan.io/about-me/">Hongwei Fan</a><sup>1,2</sup>,
    <a href="https://github.com/xinyuw922-pixel">Xinyu Wang</a><sup>1,2</sup>,
    Chenbo Xin<sup>1,2</sup>,
    Yuxuan Yao<sup>1,2</sup>,
    Chengwei Zhang<sup>1,2</sup><br>
    <a href="https://lyx0501.github.io/">Yuxing Long</a><sup>1,2</sup>,
    <a href="https://simanxu.github.io/">Jiafeng Xu</a><sup>1</sup>,
    <a href="https://clorislili.github.io/clorisLi/">Xiaoqi Li</a><sup>1,2</sup>,
    <a href="https://zsdonghao.github.io/">Hao Dong</a><sup>1,2,&dagger;</sup>
  </p>
  <p><sup>1</sup> CFCS, School of Computer Science, Peking University &nbsp; <sup>2</sup> QYRO<br>
    <sup>&dagger;</sup> Corresponding Author
  </p>
  <p>
    <a href="https://arxiv.org/abs/2611.35934"><img src="https://img.shields.io/badge/arXiv-2611.35934-b31b1b" alt="arXiv:2611.35934"></a>
    <a href="https://egomirror.github.io/"><img src="https://img.shields.io/badge/Project_Page-EgoMirror-green" alt="EgoMirror project page"></a>
  </p>
</div>

EgoMirror converts egocentric human videos into synchronized head and wrist videos with robot actions for policy training. The official implementation is coming soon.

<p align="center">
  <img src="assets/overview.webp" alt="EgoMirror overview showing binocular egocentric input, synthesized multi-view robot demonstrations, and real-world policy results">
</p>

<p align="left"><strong>Figure 1. Overview of EgoMirror.</strong> EgoMirror converts egocentric human videos into multi-view robot demonstrations without collecting human-robot paired data, achieving policy performance comparable to real-robot demonstrations across five tasks.</p>

![EgoMirror framework for multi-view video generation and human-robot paired data construction](assets/framework.webp)

<p align="left"><strong>Figure 2. Multi-view video generation and paired data construction in EgoMirror.</strong> (a) Video generation conditioned on 4D scene geometry and hybrid embodiment renderings. (b) Paired data construction through gripper-to-hand motion generation and 4D scene reconstruction.</p>

![Figure 3. End-to-end demonstration synthesis through 4D perception, robot action retargeting, multi-view video generation, and gripper state estimation](assets/synthesis.webp)

<p align="left"><strong>Figure 3. The framework of end-to-end demonstration synthesis.</strong> (1) 4D perception from binocular egocentric videos. (2) Retargeting robot actions from human hand poses. (3) Generating multi-view robot videos. (4) Estimating gripper states from generated videos.</p>
