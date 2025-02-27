# Install WSL
> Run in Powershell (Administrator)
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

# Install Virtual Machine Platform
> Run in Powershell (Administrator)
```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
# Configure WSL
```
wsl.exe --install --no-distribution
wsl.exe --update
wsl --set-default-version 2
```
# Download Ubuntu 16.04 WSL image
Found in Official Microsoft Documentation [here](https://aka.ms/wsl-ubuntu-1604)
# Install Ubuntu 16.04 WSL Image
Double-Click the Downloaded Executable to install the Distribution
> Make sure to setup `user` and `password` for the newly installed Distribution
The Official Image from Microsoft doesnt seem to come with GUI support out of the box so the GUI support has to be configured Manually.

# Manual Setup of X11 Server using VcXSrv
Download the latest version from [here](https://vcxsrv.com/)
- Check on `Multiple Windows`
- Set `Display Number` to `0`
- `Next`
- Check on `Start no Client`
- `Next`
- Check on `Disable access control`
- (Optional) `Clipboard`, `Primary Selection` , `Native opengl`
- `Next`
- (Optional) `Save configuration` --> Somewhere on Desktop as `GUI.xlaunch`
- `Finish`

Run `GUI.xlaunch` (It will run in the background)
> Run this only once (DO NOT RUN MULTIPLE INSTANCES OF THIS)

# Configure Ubuntu 16.04 WSL to use the GUI

Check if there is any output on the `DISPLAY` variable using
```
echo $DISPLAY
```
if there is no output then set the value using:
```
export DISPLAY=:0
```
To make sure this works with every boot , you can add it to your `.bashrc` using:
```
echo "export DISPLAY=:0" >> ~/.bashrc
source ~/.bashrc
```
# Install ROS Kinetic Kame
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```
```
sudo apt update
sudo apt install ros-kinetic-desktop-full
```