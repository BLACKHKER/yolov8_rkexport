# YOLOv8 RK Export

## 一、环境搭建
### 1.1 基础环境

Python：v3.8.20

CUDA：12.4

PyTorch：2.4.1





## 二、模型导出

### 2.1 配置

配置文件：./ultralytics/cfg/default.yaml" ，默认yolov8n.pt

对应的，分割、姿态等其他模型，就修改为yolov8-pose.pt等



---



### 2.2 导出

根据系统环境配置包目录路径：

```cmd
Windows/Linux set/export PYTHONPATH=./
```

执行导出：

```cmd
python ./ultralytics/engine/exporter.py
```

