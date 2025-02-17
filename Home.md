# Dev Environment Setup (MacOS, Windows, Linux)

## Step 1: Download Podman CLI/ Desktop
### Windows:
1. Download Podman Desktop from [here](https://podman-desktop.io/)
2. (Optional) Download the other plugins (kubernetes, etc...)
3. For first time users, Open Terminal (Administrator) and run the following commands:
```
wsl --update
wsl --install --no-distribution
```
4. Click on `Dashboard` and make sure that podman is running

### MacOS:
1. Download Podman Desktop and Podman CLI from [here](https://podman-desktop.io/)
2. Install Podman CLI (PKG)
3. Install Podman Desktop (DMG)
4. Start Podman Engine

### Linux (Ubuntu)
1. Install `podman` by Opening the terminal and pasting the following:
```
sudo apt update
sudo apt upgrade -y
sudo apt install podman
```
2. Install Podman Desktop from [here](https://podman-desktop.io/)
3. Start Podman Default machine using
```
sudo podman machine init
sudo podman machine start
```
