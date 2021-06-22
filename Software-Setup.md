**Python (version 3.6+)**
- Download python (at least version 3.6 or higher) from: `https://www.python.org/downloads/`

**Pycharm (_recommended_ but not essential)**
* Download the Community Edition: [Pycharm Download](https://www.jetbrains.com/pycharm/download/#section=windows)
> Contains helpful editing, testing, and version control functions that can make code development more straight-forward

**Anaconda python package**
-   Go to this website : <https://www.anaconda.com/distribution/>
-   Download the package that is compatible with your operating system 
* `Sudo chmod +x ./(filename)`
* `Sudo chmod +x ./Anaconda3-2019.07-Linux-x86_64.sh`
* `./(filename)`
-   Follow the instructions on terminal, it will install automatically

**Mujoco (version 1.50)** (Note: the python package of this version works for python 3++)
-   <http://www.mujoco.org/> (Official website)
-   <https://www.roboti.us/index.html> (all downloads)
-   You will need to register a license key in order to get the simulation engine working. Register as a student and you will get 1 year of free license. Non-commercial license costs $500 for a research lab. (We might want to consider that if we are going to use it in the long run)
-   After you obtain your license key (mjkey.txt), place one in /mjpro131/bin
-   Create a folder named .mujoco at your home directory
-   Put your mjpro150 folder (NOT mjpro150_linux) and a duplicate of your license key mjkey.txt inside this folder
-   Now your ~/.mujoco directory will have both mjpro131 folder and mjkey.txt
-   Use your text editor to open ~/.bashrc, for example in terminal at home directory, type subl ~/.bashrc
-   Copy the following command at the end of the code (change "graspinglab" to your computer name)
-   `export LD_LIBRARY_PATH="/home/graspinglab/.mujoco/mjpro150/bin:$LD_LIBRARY_PATH"`
-   `export MUJOCO_PY_MJKEY_PATH="/home/graspinglab/.mujoco/mjkey.txt"`
-   `export MUJOCO_PY_MJPRO_PATH="/home/graspinglab/.mujoco/mjpro150"`
-   Open up a terminal and use this command: `source ~/.bashrc`

**Mujoco-py (Version 1.50.1.0)**
-   Python package developed by OpenAI
-   Do not try pip install mujoco-py. It will not work.
-   Download the source code from here:
-   https://github.com/openai/mujoco-py/releases/tag/1.50.1.0
-   Untar / unzip the package 
-   `cd mujoco-py-1.50.1.0`
-   `pip install -e. Or pip install --user -e.` (if you are denied for not having permission) Or pip3 (if your pip is python 2).
-   Installation is now complete! Now you can use mujoco with python by typing: `import mujoco_py`

Requirements: [Pytorch 1.2.0](https://pytorch.org/) and Python 3.7 
# Installation

Mujoco v 1.50 (Note: the python package of this version works for python 3++)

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

Mujoco-py 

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