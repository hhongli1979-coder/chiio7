# Aug-ViT

---

model-name: Aug-ViT

backbone-name: Aug-ViT

module-type: CV-classification

fine-tunable: True

input-shape: [32, 32, 3]

model-version: 1.0

train-dataset: CIFAR-10 Dataset

accuracy: 0.98



author: [network-fo]

update-time: 2021-12-15

repo-link: https://gitee.com/mindspore/models/tree/master/research/cv/augvit

user-id: mindspore

used-for: inference

train-backend: gpu

infer-backend: gpu

mindspore-version: 1.1

asset:
  -
​    file-format: ckpt
​    asset-link: https://mindspore.cn/resources/hub/details?noah-lab/gpu/1.3/augvit_v1.0_cifar10/augvit_v1.0_cifar10.ckpt
​    asset-sha256: f0e7b7b07ae7bfce70fb0fa3eed51814d4e90f420a9281bc2b49069e4deeffa4

license: Apache2.0
summary: Vision transformer used to classify 10 classes of CIFAR-10

---


## Introduction

This MindSpore Hub model uses the implementation of Aug-ViT from the MindSpore model zoo on Gitee at models/tree/master/research/cv/augvit.


## Usage

```python
cd augvit
python eval.py --model augvit_s --dataset_path cifar_dataset --platform GPU --checkpoint_path augvit_v1.0_cifar10.ckpt
```

## Citation

1. Tang, Y., Han, K., Xu, C., Xiao, A., Deng, Y., Xu, C., & Wang, Y. (2021, May). Augmented shortcuts for vision transformers. In *Thirty-Fifth Conference on Neural Information Processing Systems*.