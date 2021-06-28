# Learning "near-contact" grasping strategy with Deep Reinforcement Learning

This is an implementation of Deep Deterministic Policy Gradient from Demonstration (DDPGfD) to train a policy to perform "near-contact" grasping tasks, where object's starting position is random within graspable region. We took one "near-contact" strategy from [this paper](https://ieeexplore.ieee.org/document/8968468) as expert demonstration and train a RL controller to handle a variety of objects with random starting position. 

This environment runs on [MuJoCo](http://www.mujoco.org/) with an intergration of [OpenAI gym](https://gym.openai.com/) to facilitate the data collection and traning process.

## Table of Contents
* [Getting Started](https://github.com/OSUrobotics/KinovaGrasping/wiki/Getting-Started)
* [Software Setup](https://github.com/OSUrobotics/KinovaGrasping/wiki/Software-Setup)
> * [Common Issues + Fixes](https://github.com/OSUrobotics/KinovaGrasping/wiki/Software-Setup#common-issues-and-fixes)
* [How to run the code and experiments](https://github.com/OSUrobotics/KinovaGrasping/wiki/How-to-run-the-code-and-experiments)
* [Data and input variations](https://github.com/OSUrobotics/KinovaGrasping/wiki/Data-and-input-variations)
* [Reinforcement Learning Overview](https://github.com/OSUrobotics/KinovaGrasping/wiki/Reinforcement-Learning)
> * [DDPGfD Algorithm](https://github.com/OSUrobotics/KinovaGrasping/wiki/Reinforcement-Learning-structure/_edit#ddpgfd-algorithm)
> * [Policy Training](https://github.com/OSUrobotics/KinovaGrasping/wiki/Reinforcement-Learning-structure/_edit#policy-training)
> * [Training Pipeline](https://github.com/OSUrobotics/KinovaGrasping/wiki/Reinforcement-Learning-structure/_edit#training-pipeline)
> * [Controllers](https://github.com/OSUrobotics/KinovaGrasping/wiki/Reinforcement-Learning-structure/_edit#controllers)
> * [Evaluation](https://github.com/OSUrobotics/KinovaGrasping/wiki/Reinforcement-Learning-structure/_edit#evaluation)
* **[Video Explanations and Tutorials](https://github.com/OSUrobotics/KinovaGrasping/wiki/Video-Explanations-and-Tutorials)**
* Software development structure
