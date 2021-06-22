**Python (version 3.6+)**
- Download python (at least version 3.6 or higher) from: `https://www.python.org/downloads/`

**Pytorch (version 1.2.0)**
- [Pytorch 1.2.0](https://pytorch.org/)

**Pycharm (_recommended_ but not essential)**
* Download the Community Edition: [Pycharm Download](https://www.jetbrains.com/pycharm/download/#section=windows)
> Contains helpful editing, testing, and version control functions that can make code development more straight-forward

**Mujoco (version 1.50)** 
(Note: the python package of this version works for python 3++)

Mujoco: 
-  http://www.mujoco.org/ (Official website)
-  https://www.roboti.us/index.html (all downloads)
1.  You will need to register a license key in order to get the simulation engine working.
2.  After you obtain your license key (mjkey.txt), place one in /mjpro131/bin
3.  Create a folder named .mujoco at your home directory
Put your mjpro150 folder (NOT mjpro150_linux) and a duplicate of your license key mjkey.txt inside this folder
    -  Now your ~/.mujoco directory will have both mjpro131 folder and mjkey.txt
4.  Use your text editor to open ~/.bashrc, for example in terminal at home directory, type subl ~/.bashrc
5.  Copy the following command at the end of the code (change “graspinglab” to your computer name)
    -  export LD_LIBRARY_PATH="/home/graspinglab/.mujoco/mjpro150/bin:$LD_LIBRARY_PATH"
    -  export MUJOCO_PY_MJKEY_PATH="/home/graspinglab/.mujoco/mjkey.txt"
    -  export MUJOCO_PY_MJPRO_PATH="/home/graspinglab/.mujoco/mjpro150"
6.  Open up a terminal and use this command: source ~/.bashrc 

**Mujoco-py (version 1.50)**

Python package developed by OpenAI

Do not try pip install mujoco-py. It will not work.

1.  Download the source code from here:
https://github.com/openai/mujoco-py/releases/tag/1.50.1.0

2.  Untar / unzip the package 
3.  cd mujoco-py-1.50.1.0
4.  pip install -e. Or pip install --user -e. (if you are denied for not having permission) Or pip3 (if your pip is python 2).

Now you can use mujoco with python by…
import mujoco_py

After you have these installed, clone this repository. To check that it is working, run /KinovaGrasping/gym-kinova-gripper/simple_rendering.py. This should show a rendering of the hand and object.