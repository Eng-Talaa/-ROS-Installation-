# ROS Installation

ROS 2 installation and setup on Ubuntu Linux.

## Installation Steps

### 1. Install WSL

Opened Windows PowerShell as Administrator and ran:

```bash
wsl --install
```

The system was restarted to apply the required changes.

### 2. Install Ubuntu 22.04

Installed Ubuntu 22.04 LTS using:

```bash
wsl --install -d Ubuntu-22.04
```

A Linux username and password were created during the setup.

### 3. Update Ubuntu

Updated the Ubuntu packages using:

```bash
sudo apt update && sudo apt upgrade -y
```

![Update Ubuntu](update1.jpg)

### 4. Install Required Packages

Installed the required packages:

```bash
sudo apt install software-properties-common curl -y
```

![Install Required Packages](setup_ROS.jpg)

### 5. Add the ROS Repository Key

Added the ROS repository key:

```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

![Add ROS Repository Key](setup_ROS.jpg)

### 6. Add the ROS 2 Repository

Added the ROS 2 repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

Then updated the package list:

```bash
sudo apt update
```

![Add ROS 2 Repository](setup_ROS2.jpg)

### 7. Install ROS 2 Humble

Installed ROS 2 Humble Desktop:

```bash
sudo apt install ros-humble-desktop -y
```

![Install ROS 2 Humble](install_ROS.jpg)

### 8. Configure ROS

Added ROS to the environment:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

Then activated the configuration:

```bash
source ~/.bashrc
```

![Configure ROS](install_ROS.jpg)

### 9. Verify the Installation

Checked the ROS environment using:

```bash
ros2 --version
```

Then verified the ROS distribution:

```bash
echo $ROS_DISTRO
```

The output was:

```text
humble
```

![Verify ROS Installation](verify_installation.jpg)

## Troubleshooting

During the installation, the `ros2 --version` command displayed the ROS command usage information instead of a version number.

The issue was checked by verifying the ROS distribution directly:

```bash
echo $ROS_DISTRO
```

The output returned:

```text
humble
```

This confirmed that ROS 2 Humble was successfully installed and configured.



## Result

ROS 2 Humble was successfully installed, configured, and verified on Ubuntu 22.04 running through WSL.
