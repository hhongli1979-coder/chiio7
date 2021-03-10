# IPT

---

model-name: IPT

backbone-name: IPT

module-type: cv-denoise

fine-tunable: True

input-shape: [48, 48, 3]

model-version: 1.0

train-dataset: CBSD68

accuracy: 32.37dB(PSNR)

author: Noah CVLab

update-time: 2021-03-05

repo-link: <https://gitee.com/mindspore/mindspore/tree/master/model_zoo/research/cv/IPT>

user-id: noah-cvlab

used-for: inference

train-backend: gpu

infer-backend: gpu

mindspore-version: 1.1

mindspore-lite: False

asset:

- file-format: ckpt

  asset-link: <https://download.mindspore.cn/model_zoo/research/cv/IPT/IPT_denoise30.ckpt>

  asset-sha256: 15ac22d366ed94aae81fa28138350ed7c3fb181ac53019d944eb5c4634d738b6

license: Apache2.0

summary: IPT used to do denoise at noise level 30 of RCBSD68 dataset

---
## Usage

```python
import mindspore_hub as mshub
from mindspore import context
from src.args import args

context.set_context(mode=context.PYNATIVE_MODE,
                    device_target="GPU",
                    device_id=0)

model = "noah-cvlab/gpu/1.0/IPT_denoise30"
network = mshub.load(model, args)

network.set_train(False)
```

## Citation

[1] Hanting Chen, Yunhe Wang, Tianyu Guo, Chang Xu, Yiping Deng, Zhenhua Liu, Siwei Ma, Chunjing Xu, Chao Xu, and Wen Gao. **"Pre-trained image processing transformer"**. <i>**CVPR 2021**.</i>