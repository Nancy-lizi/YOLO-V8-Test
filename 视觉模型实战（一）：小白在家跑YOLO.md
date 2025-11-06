# 视觉模型实战（一）：小白在家跑YOLO

前面学了很多基础知识，那些东西主要还是通过看视频，查资料被动输入，内心一直对怎样把模型运行起来感到好奇，但对各类指令报错又充满了畏惧，不过现在都2025年了，AI可不得用来解决各种奇奇怪怪的问题啊。下面来看看怎么在家从一个空白的windows环境把YOLO跑起来吧！

先放两个链接：

- 官方文档：https://docs.ultralytics.com
- YOLOv8 GitHub：https://github.com/ultralytics/ultralytics

## 🧭 总览

我们要做的事情主要分 7 步：

| 步骤 | 内容                          | 说明                                                 |
| ---- | ----------------------------- | ---------------------------------------------------- |
| ①    | 安装 Python                   | 建议使用 3.10/3.11                                   |
| ②    | 安装 Visual Studio C++ 编译器 | 编译 PyTorch 扩展所必需                              |
| ③    | 创建虚拟环境                  | 隔离开发环境                                         |
| ④    | 安装 PyTorch（CPU 版）        | YOLO 的底座                                          |
| ⑤    | 安装 YOLOv8（ultralytics）    | 目标检测主库                                         |
| ⑥    | 验证 & 扩展环境               | 测试推理、自定义算子编译、训练等                     |
| ⑦    | 编写实时检测脚本              | 通过运行实时脚本，调用电脑自带摄像头进行实时目标检测 |

------

## 🧩 第 ① 步：安装 Python 3.10 或 3.11

🔹 推荐下载： 👉 https://www.python.org/downloads/windows/

安装时：

- ✅ 勾选 **“Add Python to PATH”**
- ✅ 选择 **“Customize installation”**
- ✅ 确保 “pip”、“venv”、“development headers” 都勾选

验证安装：

```
python --version
pip --version
```

输出类似：

```
Python 3.10.11
pip 24.x
```

------

## 🧱 第 ② 步：安装 Visual Studio C++ 编译器

为了能编译 PyTorch 扩展或 C++ 算子，必须安装：

### 🧰 方式：

访问 👉 https://visualstudio.microsoft.com/visual-cpp-build-tools/

安装后勾选：

- ✅ “C++ build tools”
- ✅ “MSVC v143”
- ✅ “Windows 10/11 SDK”
- ✅ “CMake tools for Windows”

安装完成后验证：

```
cl
```

输出：

```
Microsoft (R) C/C++ Optimizing Compiler Version 19.3x.xxxx for x64
```

✅ 成功。

------

## 🧪 第 ③ 步：创建虚拟环境

建议在你的用户目录下操作，比如：

```
cd C:\Users\Administrator
python -m venv yolov8_env
```

激活环境：

```
.\yolov8_env\Scripts\activate
```

如果提示脚本执行被禁用：

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\yolov8_env\Scripts\activate
```

看到 `(yolov8_env)` 前缀 ✅ 就表示成功。

------

## 🔥 第 ④ 步：安装 PyTorch（CPU 版本）

执行：

```
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
```

验证：

```
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

输出类似：

```
2.4.0 False
```

✅ 表示安装成功（`False` 是因为你用 CPU）。

------

## 🐍 第 ⑤ 步：安装 YOLO v8

先安装 numpy（用预编译包）：

```
pip install numpy==1.26.4 --only-binary=:all:
```

然后安装 ultralytics：

```
pip install ultralytics -i https://pypi.tuna.tsinghua.edu.cn/simple
```

验证：

```
yolo version
```

输出类似：

```
Ultralytics YOLOv8.2.x  Python-3.10 torch-2.4.0 CPU
```

------

## ⚙️ 第 ⑥ 步：验证 YOLOv8 是否能推理

测试：

```
yolo predict model=yolov8n.pt source='https://ultralytics.com/images/bus.jpg'
```

如果看到输出：

```
Results saved to runs/detect/predict
```

✅ YOLO 已经可以运行推理。

打开文件夹 `runs/detect/predict` 看检测结果。

![image-20251105110420015](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105110420015.png)

------

## 🧩 第 ⑦ 步（可选）：第编写实时检测脚本并运行

新建一个 Python 文件，比如：

```
yolo_cam.py
```

内容如下 👇

```
from ultralytics import YOLO
import cv2

# 1️⃣ 加载模型（可以是 yolov8n.pt 或你训练好的模型）
model = YOLO("yolov8n.pt")

# 2️⃣ 打开摄像头（0代表默认摄像头，笔记本通常是内置摄像头）
cap = cv2.VideoCapture(0)

# 设置摄像头分辨率（可选）
cap.set(3, 1280)
cap.set(4, 720)

# 3️⃣ 实时检测循环
while True:
    ret, frame = cap.read()
    if not ret:
        break

    # 4️⃣ 模型推理（stream=True 可以连续推理）
    results = model(frame, stream=True)

    # 5️⃣ 绘制识别框
    for r in results:
        annotated_frame = r.plot()

        # 6️⃣ 显示结果
        cv2.imshow("YOLOv8 Real-Time Detection", annotated_frame)

    # 按 q 退出
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# 7️⃣ 释放资源
cap.release()
cv2.destroyAllWindows()
```

在命令行中运行：

```
python yolo_cam.py
```

来看看实时效果：

![image-20251105110252622](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105110252622.png)

如果摄像头正常工作，你会看到一个弹窗实时显示检测结果。

每帧都会自动绘制出检测框、类别名、置信度。 按 **`q`** 键退出。



总结一下：现在有了AI，学习门槛真的低太多了，只要想学，有自己的学习路径，拿捏一切。接下来我打算看看怎么构建自己的数据集、怎么基于YOLO构建自己的项目工程。