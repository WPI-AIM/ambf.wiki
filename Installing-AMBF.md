### Downloading AMBF:
```
cd ~
git clone https://github.com/WPI-AIM/ambf.git
```

### Building:
To build the framework (Linux and Mac-OS):
```
cd ambf && mkdir build
cd build
cmake ..
make
```

On Linux systems, please source the correct folder to achieve system-wide availability of AMBF ROS modules.
While in the build folder, you can run:

`source ./devel/setup.bash`

You can also permanently add the install location in your .bashrc with the following command:

`echo "source ~/ambf/build/devel/setup.bash" >> ~/.bashrc`