# Task-15

### Some prerequisites
```
sudo apt-get update
sudo apt-get -y full-upgrade
sudo reboot
```
```
sudo apt-get install -y git python3-pip python3-venv python3-dev build-essential cmake pkg-config
```

### Installing libraries for the camera
```
sudo apt-get install -y libcamera-apps
```

### Once installed, test the camera
```
rpicam-still -t 2000 -o test.jpg
```

### Setup a new venv for Task 15
```
cd ~
python3 -m venv cv_task15
source cv_task15/bin/activate
pip install --upgrade pip setuptools wheel
```

### Installing other libraries
```
sudo apt-get install -y \
    libatlas-base-dev \
    libhdf5-dev libhdf5-103 \
    libjpeg-dev libpng-dev libtiff-dev \
    libavcodec-dev libavformat-dev libswscale-dev \
    libgtk-3-dev \
    libcanberra-gtk3-module \
    libopenblas-dev
```
```
sudo apt-get install -y python3-opencv
```

### Install dependencies for the headless TFLite + Picamera2
```
pip install --upgrade pip
pip install numpy==1.26.4
pip install tflite-runtime  # via Coral index for armv7l
sudo apt-get install -y libcap-dev build-essential
pip install picamera2
```
Verify the OpenCV installation
```


