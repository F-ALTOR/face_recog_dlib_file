<div align="center">

# 🧩 dlib for Windows - prebuilt wheels

**Prebuilt dlib binaries for Python on Windows x64.**

![Python](https://img.shields.io/badge/Python-3.7%20%7C%203.8-3776AB?style=flat-square&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)
![dlib](https://img.shields.io/badge/dlib-19.19.0-4B8BBE?style=flat-square)

</div>

These wheels allow installation without compiling from source.

| File | Python | Platform |
|---|---|---|
| `dlib-19.19.0-cp37-cp37m-win_amd64.whl` | 3.7 | Windows x64 |
| `dlib-19.19.0-cp38-cp38-win_amd64.whl` | 3.8 | Windows x64 |

## Installation (Windows)

1. Download the wheel matching your Python version.
2. Install it:

   ```bash
   pip install dlib-19.19.0-cp38-cp38-win_amd64.whl
   ```

3. Verify the installation:

   ```bash
   python -c "import dlib; print(dlib.__version__)"
   ```

## Building from source (Ubuntu / Linux)

To build `dlib` from source on Linux:

```bash
# Update and switch to root
sudo su
apt-get update

# Check Python and pip versions
which python3 && python3 -V
which pip3 && pip3 -V

# Install build tools and dependencies
pip3 install cmake
apt-get install -y --fix-missing \
    build-essential cmake gfortran git wget curl \
    graphicsmagick libgraphicsmagick-dev libatlas-dev \
    libavcodec-dev libavformat-dev libgtk2.0-dev libjpeg-dev \
    liblapack-dev libswscale-dev pkg-config software-properties-common zip
apt-get install -y python3-dev

# Install dlib
pip3 install dlib
```

The provided wheels are offered as-is.