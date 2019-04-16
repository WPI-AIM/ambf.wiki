### Selecting Robots

This a brief overview of the [`ambf/ambf_models/descriptions/launch.yaml`](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/launch.yaml) file. As we can see under
the field named **multibody configs** many files are commented out. These are a subset of the existing Robots/Multibodies/Puzzles that can be simulated. There are of course additional Robots and Multibodies that
are defined in the **`descriptions`** folder that can be launched by adding them to **`multibody config`** block. To launch a specific config file, uncomment it by removing the **'#'** symbol. Make sure to delete just the **'#'** symbol and not the whitespace before and after it. You can go ahead and uncomment more than one files to launch them together.

```yaml
# This is the base file for Coordination Application
world config: ./world/world.yaml
color config: ./color/colors.yaml
multibody configs:
  # - "./multi-bodies/robots/blender-toy-car.yaml"
  # - "./multi-bodies/robots/blender-toy-car2.yaml"
  # - "./multi-bodies/robots/blender-neuro-robot.yaml"
  # - "./multi-bodies/robots/blender-raven2.yaml"
  # - "./multi-bodies/robots/blender-mtm.yaml"
  # - "./multi-bodies/robots/blender-psm.yaml"
  # - "./multi-bodies/robots/blender-ecm.yaml"
  # - "./multi-bodies/robots/blender-suj.yaml"
  # - "./multi-bodies/robots/blender-kuka.yaml"
  # - "./multi-bodies/robots/blender-pr2.yaml"
  - "./multi-bodies/puzzles/parallel_structure.yaml"
  - "./multi-bodies/puzzles/puzzle1.yaml"
  # - "./multi-bodies/puzzles/puzzle2.yaml"
gripper configs:
  - Default
  - MTMR
  - MTML
  - Falcon
  - Geomagic Touch
  - PHANTOM Omni
  - Razer Hydra
Default: "./multi-bodies/grippers/single joint1.yaml"
MTMR: "./multi-bodies/grippers/multi joint2.yaml"
MTML: "./multi-bodies/grippers/multi joint2.yaml"
Falcon: "./multi-bodies/grippers/single joint2.yaml"
Geomagic Touch: "./multi-bodies/grippers/single joint1.yaml"
PHANTOM Omni: "./multi-bodies/grippers/pr2 gripper.yaml"
Razer Hydra: "./multi-bodies/grippers/pr2 gripper.yaml"
```

After this. Let's run the simulator as described in [**Launching the Simulator**](https://github.com/WPI-AIM/ambf/wiki/Launching-the-Simulator)