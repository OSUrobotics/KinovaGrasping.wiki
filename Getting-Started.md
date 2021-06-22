## Learning "near-contact" grasping strategy with Deep Reinforcement Learning

This is an implementation of Deep Deterministic Policy Gradient from Demonstration (DDPGfD) to train a policy to perform "near-contact" grasping tasks, where object's starting position is random within graspable region. We took one "near-contact" strategy from [this paper](https://ieeexplore.ieee.org/document/8968468) as expert demonstration and train a RL controller to handle a variety of objects with random starting position. 

This environment runs on [MuJoCo](http://www.mujoco.org/) with an intergration of [OpenAI gym](https://gym.openai.com/) to facilitate the data collection and traning process.

**Follow the instructions below to get started.**

**Step 1:** Review the [Documentation](https://drive.google.com/drive/folders/1cXE9fv62RXqZw_ew5HiIuCgz-M5L95ft?usp=sharing) 

**Step 2:** Follow the [Software Setup](https://github.com/OSUrobotics/KinovaGrasping/wiki/Software-Setup) instructions

**Step 3:** Clone the [KinovaGrasping](https://github.com/OSUrobotics/KinovaGrasping) repo

**Step 4:** Follow the [How to run the code and experiments](https://github.com/OSUrobotics/KinovaGrasping/wiki/How-to-run-the-code-and-experiments) tutorial

**Step 5:** Use the Slack channel (#questions_help) to ask questions or get help! :)

Large files can be found in the Box folder: [RL Box folder](https://oregonstate.box.com/s/fafng84g4zhzgdacvx5ptqym238sdagi)

## Reinforcement Learning Paper:

-   **Paper Structure:** [Learning Near-Contact Grasping using Deep RL](https://docs.google.com/presentation/d/1U8SZY4wtrXLDNjp-c6qiBeMKKTRfia9RTNB8WJrJnlA/edit?usp=sharing)

-   Work outline (Miro board):[https://miro.com/app/board/o9J_lVRUEWU=/](https://miro.com/app/board/o9J_lVRUEWU=/)

-   For access to the RL Paper Overleaf document, please reach out to the team to add your email!

## Code Design:

-   **Class descriptions:** [Code Design: Reinforcement Learning](https://docs.google.com/document/d/17OoexbNPy3xoPX5e7YWDJUsqXwRyoAYTtE3LsZ7WDIQ/edit?usp=sharing)

-   Code Structure (Miro Board):  <https://miro.com/app/board/o9J_lL-OK9c=/>