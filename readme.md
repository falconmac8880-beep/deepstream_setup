Below is a **complete README-style setup guide** for:

* ✅ DeepStream 6.0.1 on Jetson Nano (JetPack 4.6.6)
* ✅ YOLO ONNX integration
* ✅ DeepStream Python bindings setup
* ✅ Ready for RTSP + ROI + recording

You can copy this into a file called:

```bash
README_DeepStream_JetsonNano_Setup.md
```

---

# DeepStream + YOLO + Python Setup

## Jetson Nano (JetPack 4.6.6)

---

# 1️⃣ Flash JetPack (If Starting Fresh)

Flash Jetson Nano using NVIDIA SDK Manager.

JetPack Version: **4.6.6 (L4T 32.7.x)**

Verify after boot:

```bash
dpkg -l | grep nvidia-l4t-core
```

You should see:

```
nvidia-l4t-core 32.7.x
```

---

# 2️⃣ Install DeepStream 6.0.1 (Jetson)

Download DeepStream 6.0.1 for Jetson from NVIDIA Developer site.

Install:

```bash
sudo apt install ./deepstream-6.0_6.0.1-1_arm64.deb
sudo apt-get install -f
```

Set environment:

```bash
source /opt/nvidia/deepstream/deepstream-6.0/setup_env.sh
```

Verify installation:

```bash
which deepstream-app
deepstream-app --version-all
```

You should see DeepStream 6.0.1.

---

# 3️⃣ Test DeepStream Default App

```bash
deepstream-app -c \
/opt/nvidia/deepstream/deepstream/samples/configs/deepstream-app/source1_usb_dec_infer_resnet_int8.txt
```

If video runs → DeepStream core is working.

---

# 4️⃣ Setup YOLO (ONNX) with DeepStream

## Clone DeepStream-Yolo

```bash
cd ~
git clone https://github.com/marcoslucianops/DeepStream-Yolo
cd DeepStream-Yolo
```

---

## Set CUDA Version (Nano)

```bash
export CUDA_VER=10.2
echo 'export CUDA_VER=10.2' >> ~/.bashrc
```

---

## Compile Custom YOLO Parser

```bash
make -C nvdsinfer_custom_impl_Yolo clean
make -C nvdsinfer_custom_impl_Yolo
```

This creates:

```
libnvdsinfer_custom_impl_Yolo.so
```

---

## Copy Your ONNX Model + Labels

```bash
cp yolov5s.onnx ~/DeepStream-Yolo/
cp labels.txt ~/DeepStream-Yolo/
```

---

## Edit YOLO Config

```bash
nano config_infer_primary_yolo.txt
```

Important fields:

```ini
[property]
onnx-file=yolov5s.onnx
num-detected-classes=80
network-mode=0
batch-size=1
```

---

## Run DeepStream with YOLO

```bash
deepstream-app -c deepstream_app_config.txt
```

If detections show → YOLO integration complete.

---

# 5️⃣ Install DeepStream Python Bindings (Nano)

⚠️ IMPORTANT: Use system Python 3.6 only.

Exit conda if installed:

```bash
conda deactivate
conda config --set auto_activate_base false
```

Verify:

```bash
which python3
```

Must show:

```
/usr/bin/python3
```

---

## Install Dependencies

```bash
sudo apt update
sudo apt install \
    python3-dev \
    libglib2.0-dev \
    libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev \
    gstreamer1.0-tools \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly \
    python3-opencv \
    python3-pip \
    -y
```

---

## Clone Correct Python Bindings Version (For DS 6.0.1)

```bash
cd /opt/nvidia/deepstream/deepstream/sources
sudo git clone -b v1.1.1 \
https://github.com/NVIDIA-AI-IOT/deepstream_python_apps.git
cd deepstream_python_apps
sudo git submodule update --init --recursive
```

---

## Build Python Bindings

```bash
cd bindings
mkdir build
cd build
cmake ..
make -j4
```

After build completes, install manually:

```bash
sudo cp pyds.so /usr/lib/python3.6/dist-packages/
sudo ldconfig
```

---

## Verify Python Binding

```bash
/usr/bin/python3 -c "import pyds; print('DeepStream Python OK')"
```

If it prints:

```
DeepStream Python OK
```

Bindings installed successfully.

---

# 6️⃣ Run DeepStream Python App

Test with file input:

```bash
cd /opt/nvidia/deepstream/deepstream/sources/deepstream_python_apps/apps/deepstream-test3
/usr/bin/python3 deepstream_test_3.py \
file:///opt/nvidia/deepstream/deepstream/samples/streams/sample_720p.h264
```

---

# 7️⃣ Use RTSP Feed

```bash
/usr/bin/python3 deepstream_test_3.py \
rtsp://username:password@camera_ip:554/stream
```

For stability, inside the script ensure:

```python
streammux.set_property("live-source", 1)
sink.set_property("sync", False)
```

---

# 8️⃣ Architecture Summary

DeepStream handles:

* NVDEC hardware decoding
* TensorRT inference
* GPU memory pipeline
* Tracker
* OSD
* Multi-stream handling

Python bindings allow:

* ROI logic
* Snapshot saving
* Smart recording
* JSON logging
* Event triggers

GPU acceleration remains fully intact.

---

# 9️⃣ Recommended Nano Limits

Jetson Nano realistic capacity:

| Model       | Streams  |
| ----------- | -------- |
| YOLOv5s 640 | 1        |
| YOLOv5n 416 | 2        |
| 1080p RTSP  | 1 stable |

Nano cannot run 70–80 streams.

---

# 🔟 Final System State

After this guide, your Nano has:

* DeepStream 6.0.1 installed
* Custom YOLO working
* Python bindings working
* RTSP supported
* Ready for ROI + smart recording implementation

---

