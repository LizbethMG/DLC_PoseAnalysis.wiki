# GPU DeepLabCut Installation (Windows and NVIDIA GPU)

At one point, I felt like the stars ⭐ needed to align perfectly to get DeepLabCut installed for GPU usage. Okay, maybe not the stars, but a bunch of other things do need to match up! To save you from this cosmic struggle (and mostly as a self-reminder), I've compiled a list of instructions that have worked for me. While the official [website](https://deeplabcut.github.io/DeepLabCut/docs/installation.html) from the Mackenzie Mathis lab provides excellent instructions, I found that I needed additional help for my specific setup. This compilation includes the steps I followed and that worked for me. These steps should also work for you if you're using _Windows and have an NVIDIA GPU_.

## Table of Contents
- [I. Introduction](#item-one)
- [II. Your GPU](#item-two)
- [III. MCVS Install](#item-three)
- [IV. CUDA Toolkit](#item-four)
- [V. Tensorflow](#item-five)
- [VI. DeepLabCut](#item-six)
- [VII. Test Your Installation](#item-seven)
- [VIII. Configuration Examples](#item-eight)

<a id="item-one"></a>
## I. Introduction

First, some explanation so you understand what you will be doing next:

### What is CUDA?
In simple terms, CUDA is a tool from NVIDIA that allows developers to use their graphics cards to perform complex calculations quickly, not just for graphics purposes. Your CUDA installation must match your NVIDIA driver capabilities.

### What is MCVS and why do I need it?
MCVS (Microsoft Visual Studio) is an IDE that also includes the Microsoft C++ compiler and other tools. The CUDA toolkit needs it to compile and build CUDA applications on Windows. If you don't have it already installed or if you don't have a compatible version, during CUDA installation you will receive a warning message saying 'No supported version of Visual Studio was found...' and things might not work properly afterward. You need the correct version of MCVS for your CUDA installation.

### What is TensorFlow?
TensorFlow is a software library created by Google for building and training machine learning models. It is used by DeepLabCut. Your TensorFlow version needs to match the CUDA version because it relies on CUDA to communicate correctly with the GPU. Luckily, according to DeepLabCut (checked as of May 2024), all TensorFlow versions work with DeepLabCut.

❓ Now, how do I know what versions to install and in what order? The tricky part about the installation process is that certain things have to match ( NVIDIA, CUDA, driver, MCVS, tensorflow) and the they have to be installed in a specific order as explained in the following sections. Please make sure you read the WHOLE guide first, before you start downloading software.

<a id="item-two"></a>
## II. Your GPU
If you are here is because your computer has an NVIDIA GPU. 
1. **Take note of your GPU model.**
 
    The easiest way to do this is through the Windows Device Manager.<br>
    1.1 Open Device Manager:<br>
       *  Press Win + X to open the Power User menu. <br>
       *  Select "Device Manager" from the list. <br>
    1.2 Locate Display Adapters: <br>
       *  In the Device Manager window, find and expand the "Display adapters" section.

2. **Take note of your GPU model.**

    Knowing your GPU model, you can now install the NVIDIA driver from the [NVIDIA Website](https://www.nvidia.com/Download/index.aspx?lang=en). It's pretty straightforward: select your GPU model, Windows version, download, and install.

<a id="item-three"></a>
## III. Microsoft Visual Studio Install

1. **Identify your compatible CUDA version.**

    Take note of your NVIDIA driver version for Windows and the maximum CUDA version it supports.
    To check the driver version, open the terminal and type 
```bash
nvidia-smi
```
 This command provides information about the NVIDIA GPU devices installed on your system. The NVIDIA driver version will be displayed at the top of the table (e.g., NVIDIA-SMI 546.12).  
   This command will also display a CUDA version, which is not necessarily the version installed, but rather the maximum version of CUDA that your installed NVIDIA driver supports. 

2. **Visual Studio installation.**

    You might have already installed on your computer MCVS (or not). In any case, make sure you have a compatible version: take a look at [this website](https://docs.nvidia.com/deeplearning/cudnn/latest/reference/support-matrix.html#cudnn-versions-windows).  
    In the first table, look for your driver version for Windows (retrieved in STEP II) and find the matching list of CUDA Toolkit Versions.  
    Look for the Visual Studio version that you need. For example, if your NVIDIA Driver Version is 546.12, you will see that you can install CUDA versions up to 12.4 (as confirmed in STEP II), and that  according to this [table](https://docs.nvidia.com/deeplearning/cudnn/latest/reference/support-matrix.html#id19) Visual Studio 2022 and 2019 support CUDA versions 12.x - 11.8. Therefore, in our example Visual Studio 2022 would be your installation option.
✔You can now go ahead and install [Visual Studio Community Edition here](https://visualstudio.microsoft.com/fr/vs/community/) and, when installing, select _Desktop development with C++_.

    ❗ Be aware that Microsoft does not allow older versions of Visual Studio to be downloaded in the Community edition (free version) and only provides the latest version. It is possible to get access by joining Visual Studio Dev Essentials or to [rollback](https://devblogs.microsoft.com/visualstudio/introducing-visual-studio-rollback/) to a previously installed version.

<a id="item-four"></a>
## IV. CUDA Toolkit
### CUDA Installation

1. You can now find the CUDA version you need (identified in step III.1) from the [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive). When installing, choose the _Express_ installation.

2. Add CUDA to Path
    Press the Windows Key and search for "env". Select "Edit the system environment variables" from the results. Click on "Environment Variables…". In the System variables section, select PATH and click "Edit…". If PATH is not listed, click "New" to create it. Add the following directories to the PATH (replace the version number with the one you installed):
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\bin` <br>
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\libnvvp` <br>
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\extras\CUPTI\lib64` <br>
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\include` <br>

3. Restart your computer.   

<a id="item-five"></a>
## V. Tensorflow Installation

1. Identify tested tensorflow configurations for your CUDA version.

    Knowing your CUDA version (step IV.1) refer to this [TensorFlow page](https://www.tensorflow.org/install/source?hl=fr#gpu) to identify the tested build configurations for Windows (TensorFlow, Python, and CUDA versions). If your identified CUDA version does not appear in the table (it's a superior version) then you will probably need to install tensorflow-cpu. Read carefully the next steps.

> TensorFlow 2.10 was the last TensorFlow release that supported GPU on native-Windows.
  _Starting with TensorFlow 2.11, you will need to install [TensorFlow in WSL2](https://tensorflow.org/install/pip#windows-%5Bwsl2%5D), or install tensorflow-cpu and, optionally, try the [TensorFlow-DirectML-Plugin](https://github.com/microsoft/tensorflow-directml-plugin#tensorflow-directml-plugin-)._ <br>
  _Tensorflow-directml-plugin isn't supported for version 3.11 and later. More info [HERE](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-tensorflow-plugin) <br>_

<a id="item-six"></a>
## V. DeepLabCut installation

**IMPORTANT CONSIDERATION:** <br>
According to your Tensorflow version (STEP IV.2) you will need to follow a specific path: <br>

### 1. Your required Tensorflow version >= TensorFlow 2.11 & Python version <= 3.10** <br>
  Copied from the [Tensorflow website](https://www.tensorflow.org/install/pip#windows-native_1) (May, 2024):

The next steps assume you have already Anaconda installed. Open Anaconda prompt and copy the commands according to the chosen option.
#### Option 1 Install with Tensorflow-DirectML-Plugin

`conda create -n deeplabcut-gpu python=[replace with version number]` <br>
`conda activate deeplabcut-gpu` <br>
`python -m pip install tensorflow-cpu==[replace by your choice version number]` or `pip install tensorflow-cpu` for last version <br>
`python -m pip install tensorflow-directml-plugin`  
`python -m pip install deeplabcut[gui]` <br>

#### Option 2 Install with in WSL2
TODO: I haven't tested this option but check this [LINK](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl)

### 2. Your required Tensorflow version <= TensorFlow 2.10  <br>

If this is your case do instead: 

`conda create -n deeplabcut-gpu python=[replace with version number]` <br>
`conda activate deeplabcut-gpu` <br>
`python -m pip install tensorflow==[replace by your version number]` <br>
`python -m pip install deeplabcut[gui]` <br>

<a id="item-seven"></a>
## VII. Test Your Installation
Follow the [video](https://www.youtube.com/watch?v=IOWtKn3l33s) to check your install and open the Task Manager on Windows to monitor at the same time your GPU progress. This step uses a test script (not the GUI).

## VII. Run the software
✨Simply activate the environment that you created and run the main script: 
`conda activate deeplabcut-gpu` <br>
`python -m deeplabcut` <br>

**Troubleshooting** <br>
Errors you might find under Windows and with the original testscript.py:
* FileNotFoundError: File /Users/...  .h5 does not exist >> `conda install -c conda-forge ffmpeg`
* GPU timeout error >> `pip install tensorflow-directml --upgrade` More info [HERE](https://github.com/microsoft/tensorflow-directml/blob/directml/tensorflow/docs/Troubleshooting-Timeouts.md)
* AttributeError of testscript: module ‘matplotlib.cm’ has no attribute ‘get_cmap’ >> `pip install matplotlib==3.7.3`

<a id="item-eight"></a>
## VIII. Configuration Examples
Configurations I have managed to install following these instructions:
*  Config 1
   * GPU model: NVIDIA Quadro P1000
   * NVIDIA driver version: 546.12, type DCH
   * Operating System: Wndows 10 Professionnel
   * Python version: 3.7.10
   * Deeplabcut version: 2.2rc1
   * Cudatoolkit: 10.2.89 with Visual Studio 2019 previously installed.
   * cudnn: 7.6.5.32

*  Config 2
   * GPU model: NVIDIA GeForce rtx 4080
   * NVIDIA driver version: 552.22
   * Operating System: Windows 10 Professionnel
   * Python version: 3.9
   * Tensorflow: tensorflow-cpu 2.16.1 + tensorflow-directml-plugin
   * Deeplabcut version: 2.3.9
   * Cudatoolkit: 12.3 with Visual Studio 2022 previously installed.
   

*  Config 3
   * GPU model: NVIDIA Quadro RTX 4000
   * NVIDIA driver version: 552.86 
   * Operating System: Windows 10 Professionnel
   * Python version: 3.10
   * Tensorflow: tensorflow-cpu 2.16.1 + tensorflow-directml-plugin
   * Deeplabcut version: 2.3.10.
   * Cudatoolkit: 12.3 with Visual Studio 2022 previously installed.


***
