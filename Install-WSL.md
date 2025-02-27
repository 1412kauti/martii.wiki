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

# Install ROS Kinetic Kame
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```
```
sudo apt update
sudo apt install ros-kinetic-desktop-full python-rosdep
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
## Install NaoQi Driver
```
cd 
wget https://community-static.aldebaran.com/resources/2.5.10/NAOqi%20SDK/naoqi-sdk-2.5.7.1-linux64.tar.gz
tar -xvf naoqi-sdk-2.5.7.1-linux64.tar.gz
mv naoqi-sdk-2.5.7.1-linux64 naoqi
rm naoqi-sdk-2.5.7.1-linux64.tar.gz
```
## Install PyNaoQi Driver
```
cd
wget https://community-static.aldebaran.com/resources/2.5.10/Python%20SDK/pynaoqi-python2.7-2.5.7.1-linux64.tar.gz
tar -xvf pynaoqi-python2.7-2.5.7.1-linux64.tar.gz
mv pynaoqi-python2.7-2.5.7.1-linux64 pynaoqi
rm pynaoqi-python2.7-2.5.7.1-linux64.tar.gz
```
add the following line to the bottom of .bashrc by editting the file using `nano ~/.bashrc`
```
export PYTHONPATH=${PYTHONPATH}:/home/${USER}/pynaoqi/lib/python2.7/site-packages
```
exit `nano` by saving (`Ctrl + O`) and then exit (`Ctrl + X`)
```
source ~/.bashrc
python -c "import pynaoqi"
```
## Install Choreographe
```
cd
wget https://community-static.aldebaran.com/resources/2.5.10/Choregraphe/choregraphe-suite-2.5.10.7-linux64-setup.run
chmod +x choregraphe-suite-2.5.10.7-linux64-setup.run
sudo ./choregraphe-suite-2.5.10.7-linux64-setup.run
```