# Installation

## Prerequisites
You need a computer for runnning the U-Net server (caffe_unet backend) and a computer running the frontend (ImageJ with our U-Net Segmentation plugin). You can run frontend and backend on the same computer if desired.

### U-Net Server requirements:

* Linux OS (Ubuntu 16.04 recommended to use binary distribution from the [U-Net project page](https://lmb.informatik.uni-freiburg.de/resources/opensource/unet))
* (recommended) NVIDIA GPU (e.g. TitanX, GTX1080, GTX980 or similar) for faster runtimes; Requires CUDA >=8.0 (Additionally cuDNN is highly recommended especially for 3D applications)
* (optional) Mathworks MATLAB (TM) R2015a or newer for finetuning of 3D models

### Frontend (Client) requirements:

* Linux, Windows or MacOS (requires Java 8)

## U-Net Server (caffe_unet)

## U-Net Client (Fiji Plugin)