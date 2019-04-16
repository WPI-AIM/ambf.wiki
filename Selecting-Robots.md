### Selecting Robots

This a brief overview of the [`ambf/ambf_models/descriptions/launch.yaml`](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/launch.yaml) file. As we can see under
the field named **multibody configs** many files are commented out. These are a subset of the existing Robots/Multibodies/Puzzles that can be simulated. There are of course additional Robots and Multibodies that
are defined in the Description folder that can be launched by adding them to this field. To launch a specific config file, uncomment it by removing the '#' symbol. Make sure to delete just the '#' symbol and not the whitespace before and after it. You can go ahead and uncomment more than one files to launch them together.

After this. Let's run the simulator as described in [**Launching the Simulator**](https://github.com/WPI-AIM/ambf/wiki/Launching-the-Simulator)