# An Intelligent UAV Thermal Imaging Measurement System with Lightweight Arbitrary-Scale Super-Resolution 

### MengyuanLi, Changhong Fu*, Haobo Zuo, Guangze Zheng, Ziyu Lu, Jia Pan
\* Corresponding author.

## Abstract
Thermal imaging measurement (TIM) systems are widely deployed in various intelligent applications on unmanned aerial vehicles (UAVs), particularly in tasks requiring magnified observation of targets and their surrounding environments while preserving sufficient spatial detail. However, during flight, conventional UAV TIM systems suffer from limited spatial resolution and struggle to provide high-quality thermal imagery at continuously varying scales. To address this issue, we develop a novel UAV TIM system equipped with onboard AI processing capabilities for real-time arbitrary-scale thermal super-resolution (SR). A novel ring convolution-based arbitrary-scale thermal SR framework (RA-TSR) is integrated into the system to enable high-quality thermal reconstruction. Specifically, RA-TSR consists of a lightweight ring convolution module (LRCM)-based encoder and an anisotropic diffusion field upsampler (ADFU). The LRCM-based encoder effectively integrates texture-sensitive feature representations, while ADFU explicitly models anisotropic spatial relationships to enable direction-adaptive feature aggregation for continuous-scale reconstruction. Experiments on the public benchmark show superior performance over existing SR methods. Furthermore, real-world applications on the UAV TIM system demonstrate the real-time deployment capability of RA-TSR, achieving 79 FPS for part-frame zoom-in SR and 20 FPS for $\times$2 full-frame SR with regular textures and preserved structural consistency. The intelligent UAV TIM system also significantly improves object detection capabilities while maintaining temperature measurement consistency.

## Dataset
### UAV-TSR++ Dataset
📦 **Download (Baidu Netdisk)**  
**Link:** https://pan.baidu.com/s/1Q3D_CncX4D21twnvbhzmMQ  
**Access Code:** `atsr`

## About Code
### 1. Environment setup
This code has been tested on Ubuntu 22.04, Python 3.10.15, Pytorch 1.13.0, CUDA 11.7.
Please install related libraries before running this code: 
```bash
pip install -r requirements.txt
```

### 2. Test

For the visual demo, put a few ground-truth thermal images into:

```text
RATSR/data/demo/GT/
```

For example:

```text
RATSR/
|-- data/
|   |-- demo/
|   |   |-- GT/
|   |       |-- xxxx.png
|   |       |-- ...
```

To run the visual demo, use:

```bash 
python demo.py                                
```

This script reads images from `data/demo/GT`, then performs super-resolution using the provided RATSR model. The super-resolved outputs are saved in the `output` directory.

For quantitative evaluation, put the downloaded test-set ground-truth thermal images into:

```text
RATSR/data/test/GT/
```

For example:

```text
RATSR/
|-- data/
|   |-- test/
|       |-- GT/
|           |-- xxxx.png
|           |-- ...
```

The default test configuration is `configs/test.yaml`, where the test image path is set as:

```yaml
root_path: data/test/GT
```

If the dataset is placed in another folder, please modify `root_path` in `configs/test.yaml` accordingly.

To evaluate PSNR and SSIM on the test set, use:

```bash
python test.py --scale 2 3 4
```

By default, `test.py` loads:

```text
configs/test.yaml
checkpoints/best.pth
```

### 3. Contact
If you have any questions, please contact me.

Mengyuan Li

Email: [mengyuanli@tongji.edu.cn](mengyuanli@tongji.edu.cn)


## References 

```

```
