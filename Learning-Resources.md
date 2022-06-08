A collection of learning resources for NeRF-or-Nothing.


# Table of Contents
1. [NeRF](#neural-radiance-fields---nerf)
2. [Structure from motion](#structure-from-motion---sfm)
3. [Web Servers](#web-servers)

***

# Neural Radiance Fields - NeRF
### What is a NeRF?
* [A Gentle Introduction](https://datagen.tech/guides/synthetic-data/neural-radiance-field-nerf/)
* [Original NeRF project](https://www.matthewtancik.com/nerf)
* [Great video explanation by Yannic Kilcher](https://www.youtube.com/watch?v=CRlN-cYFxTk)
* [NeRF Explosion 2020](https://dellaert.github.io/NeRF/)
* [NeRF example and code walk through in Keras ](https://keras.io/examples/vision/nerf/)
* [Building a NeRF from scratch in pytorch](https://towardsdatascience.com/its-nerf-from-nothing-build-a-vanilla-nerf-with-pytorch-7846e4c45666)

### Current State of NeRF
#### Research paper Collections
* https://paperswithcode.com/method/nerf
* https://github.com/visonpon/New-View-Synthesis
* https://github.com/yenchenlin/awesome-NeRF (slightly out of date)

#### Individual papers
* [Original paper](https://www.matthewtancik.com/nerf)
* NVIDIA paper with massive performance increases of 1000X over the original paper, however, it is not-fully open source software :-1:  
  [Instant Neural Graphics Primitives with a Multiresolution Hash Encoding](https://nvlabs.github.io/instant-ngp/)
  [Explanation](https://www.casualganpapers.com/fastest_nerf_3d_neural_rendering/Instant-Neural-Graphics-Primitives-explained.html)
* Use pretrianed Visual Transformers (Vit) to aid with estimating camera pose to create NeRFs with as little as 1-8 views vs 20-100 for the original NeRF.  
[Putting NeRF on a Diet: Semantically Consistent Few-Shot View Synthesis](https://www.ajayj.com/dietnerf)
* Replacing the MLP (Neural Network) with a voxel representation for faster convergence. \
[Direct Voxel Grid Optimization Super-fast Convergence for Radiance Fields Reconstruction](https://sunset1995.github.io/dvgo/)

#### Misc NeRF projects

### [[Deeper research paper analysis | research-paper-analysis]]

### What will be used in this project
Right now the plan is to create an API to potentially integrate multiple NeRF back ends into the web server. Research is being done into which NeRF method will be fast enough 

***

# Structure From Motion - SFM

***

# Web Servers
This project will use Flask with python for the web server
### What is a webserver?



