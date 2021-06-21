Each of the following commands will run a specific experiment type. Please replace the <saving_dir> with your desired saving directory name. 

## Core command-line arguments:

**`--saving_dir`**: Saving directory name

**`--hand_orientation`**: Hand orientation about the x-axis; `normal` (0 deg.), `rotated` (68 deg.), `top` (90 deg.), `random`: randomly select from normal, rotated, or top orientation for each episode)

**`--shapes`**: Object(s) to use for the experiment, with one used per episode. The "shape" naming conversion is the Shape, followed by the size. For example, a small cube is referred to as "CubeS". For multiple shapes, enter them as: `<shape>,<shape>,<shape>`. Example: `--shapes CubeS,CubeM,CubeB`

**`--with_grasp_reward`**: (True/False) Determines whether or not the grasp classifier reward is used within the reward calculation; default is False

**`--with_orientation_noise`**: (True/False) Set to True to sample the initial hand-object coordinates from coordinate dataset WITH Hand Orientation Noise

## Experiment output:

The output of each experiment can be found within `KinovaGrasping/gym-kinova-gripper/epxeriments/<mode>/<saving_dir>`, where the `<mode>` is determined by the type of experiment you are running.
`KinovaGrasping/gym-kinova-gripper/epxeriments/<mode>/<saving_dir>`


## Controller data generation
**Constant-Speed Controller:**
`python mainDDPGfD.py --saving_dir <saving_dir_name> --hand_orientation normal --shapes CubeM --with_grasp_reward False --with_orientation_noise False --max_episode 5000 --controller_type naive --mode naive`

**Variable-Speed Controller:**
`python mainDDPGfD.py --saving_dir <saving_dir_name> --hand_orientation normal --shapes CubeM --with_grasp_reward False --with_orientation_noise False --max_episode 5000 --controller_type position-dependent --mode position-dependent`

## Pre-training
`--saving_dir <saving_dir_name> --hand_orientation normal --shapes CubeM --with_grasp_reward False --max_episode 3000 --controller_type policy --mode pre-train`

## Training


## Evaluation