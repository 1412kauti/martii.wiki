Solution from [here](https://askubuntu.com/questions/355565/how-do-i-install-the-latest-version-of-cmake-from-the-command-line)
# Uninstall any existing versions of cmake
```
sudo apt purge --auto-remove cmake
```
# Install Pre-requisites
```
sudo apt update && \
sudo apt install -y software-properties-common lsb-release && \
sudo apt clean all
```
# Obtain Copy of Kitware's Signing Key
```
wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null | gpg --dearmor - | sudo tee /etc/apt/trusted.gpg.d/kitware.gpg >/dev/null
```
#  Add kitware's repository to your sources list
```
sudo apt-add-repository "deb https://apt.kitware.com/ubuntu/ $(lsb_release -cs) main"
```
# Install kitware-archive-keyring
```
sudo apt update
sudo apt install kitware-archive-keyring
sudo rm /etc/apt/trusted.gpg.d/kitware.gpg
```
# Install Cmake v20
```
sudo apt update
sudo apt install cmake
```

