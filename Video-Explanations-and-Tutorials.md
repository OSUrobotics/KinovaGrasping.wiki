This page contains videos explaining the concepts in the training process and tutorials on how to run portions of the code.

**_Recommended to replay these videos at 1.5x speed._**

### **[Video: Conducting an episode](https://media.oregonstate.edu/media/t/1_21h35w4w)**

Topics:
* Input/Ouput of experiments
* Episode Loop Structure (Grasping + Lifting Stages)
* Variable Speed Controller example run
> This video goes through how we conduct our episode loop (grasping + lifting stages) through an example using an example of the Variable-Speed controller. 
> It also takes a look at how we get our action from our controllers through the `get_action()` function located in `expert_data.py`. Through this tutorial, we are also able to see how the code starts from the command line input, sets up the directory structure for each run, and finally generates the saved output (coordinates and plots).
> _Note: At the end of the video, the recommended python editor is Pycharm_ (not Pytorch lol!)

> Example command:
> `python main_DDPGfD.py --saving_dir Short_run_Variable_Speed_Controller --hand_orientation normal --shapes CubeM --with_orientation_noise False --controller_type position-dependent --max_episode 5 --mode position-dependent`

### **[Video: DDPGfD Overview](https://media.oregonstate.edu/media/t/1_uw8grxsl)**

Topics:
* DDPGfD algorithm
* Actor/Critic network setup
* Behavior Cloning loss
> This video compares the DDPGfD algorithm to our current implementation. It also discusses some of the additions we have made (Behavior Cloning loss).
> * The references to the slides and papers from this meeting can be found here:
> * [DDPGfD Presentation Slides](https://docs.google.com/presentation/d/1xjnzX-ezVzLufU-CDmdiRDsk8aiiSDw_zUGxFzvtnBc/edit?usp=sharing)
> * [DDPGfD Research Paper](https://arxiv.org/pdf/1707.08817.pdf) - N-Step rollout is referenced on page 3
> * [Behavior Cloning Loss Presentation Slides](https://docs.google.com/presentation/d/1uawxLmts0MZFQgntt--Xe6o1VrGKhtsXpEfz485BlJ4/edit?usp=sharing)
> * [Behavior Cloning Loss Research Paper](https://arxiv.org/pdf/1910.04281.pdf)

### **[Video: Training the Policy (Sample and Update -- Conceptual Diagram)](https://media.oregonstate.edu/media/t/1_bnw9fw2e)**

Topics:
* Sampling from the replay buffer (agent and expert)
* Sampling N-steps
* Updating the policy
> This video goes through the diagram that displays our current process for how we train the policy. Training the policy includes: sampling experience (trajectories) from the replay buffer and updating the network weights based on minimizing the loss between the target and current actor-critic networks. 
>* [Miro Board (with original diagram)](https://miro.com/app/board/o9J_lKpRkU0=/)

### **[Video: Training Pipeline + How to run each stage](https://media.oregonstate.edu/media/t/1_rdg3bemk)**

Topics:
* RL Training Pipeline (Controller-->Pre-training-->Training)
* Variation input (Baseline, Baseline + HOV, Shapes + HOV, Sizes + HOV, Orientations + HOV)
* Changing the command-line input based on the experiment type (Controller/Policy, Variation input)
> This video steps through the training pipeline starting with the controllers, followed by pre-training, and finally training the policy with varied inputs. For each stage, we take a look at example commands that can be used to generate experiments within the training pipeline.
* [RL Training Pipeline + Example commands Presentation Slides](https://docs.google.com/presentation/d/19LNvAaL9xX_FK6zbrM65Wh1h1hLYcIlIiaGBcQmicu0/edit?usp=sharing)