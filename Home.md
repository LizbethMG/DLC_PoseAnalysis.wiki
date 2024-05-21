Welcome to my DLC_PoseAnalysis wiki!

## GPU DeepLabCut install (Under Windows and with NVIDIA GPU)
At one point I felt like that the stars ⭐ needed to align perfectly to get DeepLabCut installed for GPU usage. Okay, I'm exaggerating maybe not the stars, but a bunch of other things do need to match up! To save you from this cosmic struggle (and as a self-reminder), I've compiled a list of instructions that have worked for me, and that probably will work for you too if you work _under Windows and have an NVIDIA GPU_.

Things to do in THIS order:
1. Take note on your GPU model --> The easiest way is through [Windows Device Manager](https://www.avast.com/c-check-graphics-card#:~:text=FAQs-,What%20graphics%20card%20do%20I%20have%3F,GPU%20will%20appear%20right%20below.) (Link in French)

2. Knowing your GPU model, you can now install the NVIDIA driver from the [NVIDIA Website](https://www.nvidia.fr/Download/index.aspx?lang=fr) --> Pretty straightforward, select your GPU model, windows version, download and install. 
3. Take note on our NVIDIA Driver version for Windows and the maximum CUDA version it supports. <br>
  To check the driver version you have type in the terminal `nvidia-smi`.This command provides information about the NVIDIA GPU devices installed on your system. The NVIDIA driver version will be a number at the top of the table (for example: NVIDIA-SMI 546.12).
 This command, will also display a CUDA version which is NOT necessarily the version installed, but rather the MAXIMUM version of CUDA that your installed NVIDIA driver supports. Take note of this version. 
4.  CUDA toolkit and MCVS installation.  
  Here comes the tricky part where things have to match ( NVIDIA, CUDA, driver, MCVS, tensorflow). But first some explanation so you understand what you will be doing next: 
* What is CUDA? In simple words, CUDA is a tool from NVIDIA that lets developers use their graphics cards to do complex calculations quickly (not only for graphics purposes).  Your CUDA install has to match your NVIDIA driver capabilities. 
* What is MCVS and why do I need it? MCVS is and IDE, but importantly it also includes Microsoft C++ compiler and other tools. CUDA toolkit needs it to compile and build CUDA applications on Windows. If you don't have it already installed or you don't have a compatible version, during CUDA installation you will get at warning message _'No supported version of Visual Studio was found...'_ and things might not work properly afterwards. You will need the correct version of MCVS for your CUDA install. 
* What is tensorflow? Is a sotfware library created by Google for building and training machine learning models. It is used by DeepLabCut. Your Tensorflow needs to match the CUDA version because it relies on CUDA to communicate correctly with the GPU. Luckily, according to DLC (checked on 05/2024) all of the TensorFlow versions work with DLC. 

  Now, how do I know what versions to install and in what order? : <br>
  -->  **Visual Studio Installation**. Take a look at [this website](https://docs.nvidia.com/deeplearning/cudnn/latest/reference/support-matrix.html#cudnn-versions-windows). 
  Look for your driver version for Windows (retrieved in STEP 3) and find the matching list of CUDA Toolkit Version.
  Look for the Visual Studio version that you need. For example if my NVIDIA Driver Version = 546.12 I see that I can install CUDA version up to 12.4 (as confirmed in STEP 3) and that Visual Studio 2022 and 2019 support the versions of CUDA 12.x -11.8, therefore Visual Studio 2022 would be my install option. Be aware that Microsoft do not allow older versions of Visual Studio download in the Community edition (free version) and only provides the latest version (apparently it is possible to get access by joining Visual Studio Dev Essentials or eventually [rollback](https://devblogs.microsoft.com/visualstudio/introducing-visual-studio-rollback/)to a previous installed version). You can now go ahead and install [Visual Studio Community Edition here](https://visualstudio.microsoft.com/fr/vs/community/) and, when installing, select _Desktop development with C++_ <br>

  --> **CUDA installation**. You can now find the CUDA version you need from the [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive). When installing, choose the _Express_ installation. 

   As a personal preference I tend not to install the hottest latest version of software, unless they have been available for a while (latest version may have new, untested features or bugs) and instead I prefer installing the previous more established version that is likely to be more stable and reliable. <br>

  -->**Add CUDA to Path**. Take note on this [TensorFlow page](https://www.tensorflow.org/install/source?hl=fr#tested_build_configurations) the tested build configurations for Windows (TensorFlow, Python and Cuda version) 
  Press the Windows Key and search for "env". Select "Edit the system environment variables" from the results. Click on "Environment Variables…". In the System variables section, select PATH and click "Edit…". If PATH is not listed, click "New" to create it. Add the following directories to the PATH:(Replace the version number with the one you installed):
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\bin` <br>
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\libnvvp` <br>
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\extras\CUPTI\lib64` <br>
`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.3\include` <br>

  -->**Restart your computer**. 

***

## **Install DLC**.
**IMPORTANT CONSIDERATION:** <br>
According to your Tensorflow version you will need to follow a specific path: <br>

### 1. Your required Tensorflow version >= TensorFlow 2.11 & Python version <= 3.10** <br>
  Copied from the [Tensorflow website](https://www.tensorflow.org/install/pip#windows-native_1) (May, 2024):

> TensorFlow 2.10 was the last TensorFlow release that supported GPU on native-Windows.
  _Starting with TensorFlow 2.11, you will need to install [TensorFlow in WSL2](https://tensorflow.org/install/pip#windows-%5Bwsl2%5D), or install tensorflow-cpu and, optionally, try the [TensorFlow-DirectML-Plugin](https://github.com/microsoft/tensorflow-directml-plugin#tensorflow-directml-plugin-)._ <br>
  _Tensorflow-directml-plugin isn't supported for version 3.11 and later. More info [HERE](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-tensorflow-plugin) <br>_

#### Option 1 Install with Tensorflow-DirectML-Plugin

`conda create -n deeplabcut-gpu python=[replace with version number]` <br>
`conda activate deeplabcut-gpu` <br>
`python -m pip install tensorflow-cpu==[replace by your choice version number]` or `pip install tensorflow-cpu` for last version <br>
`python -m pip install tensorflow-directml-plugin`  
`python -m pip install 'deeplabcut[gui]` <br>

#### Option 2 Install with in WSL2
TODO: I haven't tested this option but check this [LINK](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl)

### 2. Your required Tensorflow version <= TensorFlow 2.10  <br>

If this is your case do instead: 

`conda create -n deeplabcut-gpu python=[replace with version number]` <br>
`conda activate deeplabcut-gpu` <br>
`python -m pip install tensorflow==[replace by your version number]` <br>
`python -m pip install 'deeplabcut[gui]` <br>

**USEFUL commands** <br>
* Remove environement: `conda env remove --name [replace by env name]`

**Test your install** <br>

Follow the [video](https://www.youtube.com/watch?v=IOWtKn3l33s) to check your install and open the Task Manager on WIndows to monitor at the same time your GPU progress.

**Troubleshooting while using the testscript.py** <br>
Errors you might find under Windows and with the original testscript.py:
* FileNotFoundError: File /Users/...  .h5 does not exist >> `conda install -c conda-forge ffmpeg`
* GPU timeout error >> `pip install tensorflow-directml --upgrade` More info [HERE](https://github.com/microsoft/tensorflow-directml/blob/directml/tensorflow/docs/Troubleshooting-Timeouts.md)
* AttributeError of testscript: module ‘matplotlib.cm’ has no attribute ‘get_cmap’ >> `pip install matplotlib==3.7.3`


***

## Configurations I have managed to install:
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
   * cudnn: 

***

# POST ANALYSIS
This resource provides some essential documentation I have gathered for post-analysis projects using DeepLabCut (DLC) results.

## Before using DLC results: 
1. Ensuring Reliable Pose Analysis with DeepLabCut [Read more](_reliable_pose_analysis)
2. My DLC results are not very accurate. What can I do? [Read more](_strategies)

## Useful links: 
*  Deeplabcut's Tutorials and cookbook ([Read more](https://deeplabcut.github.io/DeepLabCut/docs/tutorial.html))
* List of [Open-source software ](https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2023.1149027/full) for automated rodent behavioral analysis (until 04 / 2023) 

## Reminder of useful commands
In your terminal window, run:

`conda info --envs` To see a list of all of your environments
`python --version` With you environment activated (`conda activate name_of_environment`) use it to check the Python version installed in your environment.
`conda list` With you environment activated (`conda activate name_of_environment`) use it to list installed packages and versions in your environment.


Lizbeth MG