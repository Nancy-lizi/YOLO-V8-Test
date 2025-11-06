

# 视觉模型实战（二）：对YOLO v8进行二次训练

# 🚀 一、原生YOLO算法能力

YOLO v8 默认能检测 80 种类别（COCO 数据集：人、车、狗、猫等），在家测了一下直观感觉准确率一般般，至少和我们以前做智慧交通场景下的车辆检测效果是没法比的。

这里我准备以书本为例，练飞收集数据、标注，然后训练出一个 “定制 YOLO 模型”。

先看看原生YOLO v8 对书的检测效果，准确率非常低，仅当书正面对头摄像头时，可以正常识别。效果如下（这里可能应该放个动图就更直观了）：

![0](C:\Users\Administrator\Desktop\格式转换工厂\0.gif)

![image-20251105163928683](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105163928683.png)



# 🧩 二、完整流程总览

| 阶段         | 内容                                                   | 工具                        |
| ------------ | ------------------------------------------------------ | --------------------------- |
| 1️⃣ 数据准备   | 收集原始图片                                           | 手机                        |
| 2️⃣ 数据标注   | 基于原始图片完成数据标注，数据拆分，并生成最终的数据集 | Roboflow（推荐） / LabelImg |
| 3️⃣ 训练模型   | `yolo detect train`                                    | YOLOv8                      |
| 4️⃣ 测试与验证 | `yolo predict`                                         | YOLOv8 + OpenCV             |
| 5️⃣ 导出与部署 | `yolo export format=onnx`                              | Python / C++                |

------

# ⚙️ 三、详细步骤讲解

------

## 🧰 第1步：数据准备

为了体验整个数据收集标注过程，这里我在家里用手机拍了大约101张各种角度的书的图片，作为原始数据，并导入到电脑中。

![image-20251105132937895](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105132937895.png)

## 🗂️ 第2步：数据标注 (Roboflow)

✅ 数据标注我用的Roboflow，推荐给初学者（网页界面友好），也尝试过用 LabelImg，但真的太难用了，命令行启动，界面操作稍有不慎就闪退。

![image-20251105150524754](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105150524754.png)

Roboflow操作流程：

1. 打开 👉 https://roboflow.com，使用 GitHub / 邮箱 注册（免费账户足够使用），登录后进入你的控制面板

2. 创建新项目

   点击右上角 **“Create New Project”**

   填写以下信息：

   | 项目设置         | 建议填写              |
   | ---------------- | --------------------- |
   | Project Name     | yolo_custom_detection |
   | Project Type     | Object Detection      |
   | Annotation Group | Default               |
   | License          | Private（或 Public）  |

   然后点击 ✅ **Create Public Project**

3. 上传你自己的图片（至少 50~100 张，我用了101张）

   在项目界面中点击 **“Upload”**

   拖拽你的图片文件夹（JPG / PNG 都行）

   上传完成后，点击 **Save & Continue**

4. 在浏览器中用鼠标标注目标框（框出你想检测的对象）

   点击 “Annotate” 进入标注界面

   点击图片 → 鼠标拖动画框

   输入类别名称（例如 “books”）→ 回车确认→ 按“→ ”键标注下一张

   重复直到所有图片都标完

   点击右上角 **Save** 保存标注结果

   > 💡 Roboflow 会自动保存类别列表，下次标注时可以直接选择已有类别。

5. 生成数据集版本

   打开你的项目（例如 `My-YOLO-Project`）

   左侧菜单中点击 **“Versions”**

   点击右上角的 **“Create New Version”** 按钮

   进入生成界面后，会有几个选项：

   | 选项              | 说明                                                  |
   | ----------------- | ----------------------------------------------------- |
   | **Split Dataset** | 设置训练集 / 验证集 / 测试集比例（建议 80 / 10 / 10） |
   | **Augmentations** | 是否启用数据增强（翻转、亮度、模糊等，可选）          |
   | **Preprocessing** | 图片缩放、格式转换（默认即可）                        |

   设置好后，点击下方的：

   > ✅ **“Generate”** 或 **“Create”**

6. 导出数据时选择：

   我是手动下载的，据说也可以用API导出

   ```
   Format: YOLOv8
   Download: zip file
   ```

   ![image-20251105180443046](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105180443046.png)

7. 解压后即可使用。

解压后目录结构如下：

My_YOLO_Project/

 ├─ test/
 │   ├─ images/
 │   ├─ labels/

 ├─ train/
 │   ├─ images/
 │   ├─ labels/
 ├─ valid/
 │   ├─ images/
 │   ├─ labels/
 ├─ data.yaml

------

## 🧠 第3步：训练 YOLO 模型

在命令行中进入项目目录，然后执行：

```
yolo detect train data=./My_YOLO_Project/data.yaml model=yolov8n.pt epochs=50 imgsz=640
```

参数说明：

| 参数     | 含义                                 |
| -------- | ------------------------------------ |
| `data`   | 数据配置文件路径                     |
| `model`  | 预训练模型（推荐从 yolov8n.pt 开始） |
| `epochs` | 训练轮次                             |
| `imgsz`  | 输入图像尺寸（建议 640）             |

![image-20251105162803349](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105162803349.png)

训练结果会保存到：

```
runs/detect/train/
```

查看训练曲线：

![image-20251105170958613](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105170958613.png)

## 📊 第4步：测试模型

训练完后，最佳模型在：

```
runs/detect/train/weights/best.pt
```

现拍一张照片，放到当前目录下，执行下面的指令来预测，再到runs/detect/predict目录下查看预测结果：

```
yolo predict model=runs/detect/train/weights/best.pt source="test.jpg" show=True
```

![image-20251105174123985](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105174123985.png)

或实时摄像头检测：

```
yolo predict model=runs/detect/train/weights/best.pt source=0 show=True
```

通过查看实时检测效果，虽然也还有比较多问题，比如有重框，检测效果不稳定，有一定误识别，但模型对书籍检测率明显高了很多，因为我在标注的时候用的是类别“books”，而不是模型原有的“book”，现在也可以看出是基于我的新的训练数据在进行检测的。

![image-20251105203002634](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105203002634.png)

## 🧱 第5步：自定义推理脚本（可嵌入项目）

```
from ultralytics import YOLO
import cv2

model = YOLO("runs/detect/train/weights/best.pt")

cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    results = model(frame)
    annotated = results[0].plot()
    cv2.imshow("My YOLO Detector", annotated)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
```

## ⚙️ 第6步：导出模型（部署用）

如果想在其他框架或 C++ 中使用：

```
yolo export model=runs/detect/train/weights/best.pt format=onnx
```

还可以导出为：

- `torchscript`（PyTorch部署）
- `onnx`（通用部署）
- `engine`（TensorRT）
- `openvino`（Intel CPU）
- `coreml`（苹果设备）

![image-20251105195704114](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20251105195704114.png)