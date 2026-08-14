# -ROS-Installation-
ROS 2 installation and setup on Ubuntu Linux.

## Installation Steps

### 1. Install WSL

Opened Windows PowerShell as Administrator and ran:

bash wsl --install 

The system was restarted to apply the required changes.

### 2. Install Ubuntu 22.04

Installed Ubuntu 22.04 LTS using:

bash wsl --install -d Ubuntu-22.04 

A Linux username and password were created during the setup.

### 3. Update Ubuntu

bash sudo apt update && sudo apt upgrade -y 

### 4. Install Required Packages

bash sudo apt install software-properties-common curl -y 

### 5. Add the ROS Repository Key

bash sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg 

### 6. Add the ROS 2 Repository

bash echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null 

Then updated the package list:

bash sudo apt update 

### 7. Install ROS 2 Humble

bash sudo apt install ros-humble-desktop -y 

### 8. Configure ROS

Added ROS to the environment:

bash echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc 

Then activated the configuration:

bash source ~/.bashrc 

### 9. Verify the Installation

The ROS environment was verified using:

bash echo $ROS_DISTRO 

The output was:

text humble 

This confirmed that ROS 2 Humble was successfully installed and configured.

## Troubleshooting

During the installation, the ros2 --version command did not display a version number and instead showed the ROS command usage information.

The issue was investigated by checking the ROS distribution directly using:

bash echo $ROS_DISTRO 

The output returned:

text humble 

This confirmed that ROS 2 Humble was installed correctly and the environment was properly configured.

## Result

ROS 2 Humble was successfully installed, configured, and verified on Ubuntu 22.04 running through WSL.