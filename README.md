<div align="center">

# 🧩 dlib for Windows — prebuilt wheels

**Skip the compile pain.** Ready-to-install `dlib` binaries for Python on Windows.

![Python](https://img.shields.io/badge/Python-3.7%20%7C%203.8-3776AB?style=flat-square&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)
![dlib](https://img.shields.io/badge/dlib-19.19.0-4B8BBE?style=flat-square)

</div>

---

## Why this repo?

Installing `dlib` the normal way (`pip install dlib`) often fails because it has
to **compile from source** and needs CMake, a compiler and several system
libraries. This repo ships **prebuilt wheels** so you can install `dlib` in
seconds on Windows — no compiler required.

## 📦 What's inside

| File | Python | Platform |
|---|---|---|
| `dlib-19.19.0-cp37-cp37m-win_amd64.whl` | 3.7 | Windows x64 |
| `dlib-19.19.0-cp38-cp38-win_amd64.whl` | 3.8 | Windows x64 |

## ⚡ Install (Windows)

```bash
# 1) Download the wheel matching your Python version, then:
pip install dlib-19.19.0-cp38-cp38-win_amd64.whl

# 2) Verify
python -c "import dlib; print(dlib.__version__)"
```

## 🐧 Build from source (Ubuntu / Linux)

Prefer to build it, or on Linux? Here's the setup that works:

```bash
# update & get root
sudo su
apt-get update

# check your python / pip
which python3 && python3 -V
which pip3 && pip3 -V

# install build tools
pip3 install cmake
apt-get install -y --fix-missing \
    build-essential cmake gfortran git wget curl \
    graphicsmagick libgraphicsmagick-dev libatlas-dev \
    libavcodec-dev libavformat-dev libgtk2.0-dev libjpeg-dev \
    liblapack-dev libswscale-dev pkg-config software-properties-common zip
apt-get install -y python3-dev

# install dlib
pip3 install dlib
```

> **Note:** `dlib` powers many computer-vision projects (face recognition,
> landmarks, etc.). These wheels are provided as-is.

---

<div align="center">
<sub>Made with 🧩 by <a href="https://github.com/KRM1928">@KRM1928</a></sub>
</div>