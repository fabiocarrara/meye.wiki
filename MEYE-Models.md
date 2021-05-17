MEYE tool is preloaded with the following CNN models, that come with different characteristics in terms of performance and minimum requirements.

| Model | Train/Test Set | mDice | FPS (Web*) | FPS (Keras**) | FLOPS | # Params |
|-------|:--------------:|:-----:|:---------:|:------------------------:|:-----:|:--------:|
| mini-[UNet](https://arxiv.org/abs/1505.04597) | [Human/Mouse Eyes](https://zenodo.org/record/4488164#.YJ5Cy4fisak) | 84.0% | 23.2 | 45.2 | 0.2G | 0.03M |
| [DeepLabv3+](https://arxiv.org/abs/1802.02611)/[ResNet-50](https://arxiv.org/abs/1603.05027) | ImageNet + finetune on [Human/Mouse Eyes](https://zenodo.org/record/4488164#.YJ5Cy4fisak) | 80.1% | <1 | 28.7 | 14.1G | 26.8M |
| [DeepLabv3+](https://arxiv.org/abs/1802.02611)/[Lite-MobileNet-V3-Small](https://arxiv.org/abs/1905.02244) | ImageNet + finetune on [Human/Mouse Eyes](https://zenodo.org/record/4488164#.YJ5Cy4fisak) | 69.0% | 18.8 | 34.8 | 0.3G | 1.1M |


\* Dell Laptop - Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz - Intel UHD Graphics 630 GPU - TensorFlow.js Backend: *WebGL* - Browser: *Microsoft Edge 90.0.818.56*

\**  Ubuntu PC - Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz - GeForce RTX 2080 Ti GPU - Python 3.6.9 + TensorFlow 2.4.1
