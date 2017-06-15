环境：ubuntu 16.04

# ROS安装部署

[ROS install from source](http://wiki.ros.org/kinetic/Installation/Source)

1. 安装引导依赖：

    sudo apt-get install python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential

2. 安装rosdep：
   rosdep：用于安装系统依赖项的命令行工具。

    sudo rosdep init
    rosdep update

3. 创建catkin工作环境：

    mkdir ~/ros_catkin_ws
    cd ~/ros_catkin_ws

4. 安装ROS:

    rosinstall_generator desktop --rosdistro kinetic --deps --wet-only --tar > kinetic-desktop-wet.rosinstall
    wstool init -j8 src kinetic-desktop-wet.rosinstall


5. 解决依赖关系：

    rosdep install --from-paths src --ignore-src --rosdistro kinetic -y

6. 隔离构建catkin工作区：

    ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release

   形成.bash，继续source它以获取其中信息：

    source ~/ros_catkin_ws/install_isolated/setup.bash

   第一行命令运行报错的处理：
   多数情况下是依赖包未找到，如 poco not found，查找此包并安装：

    apt-cahe search poco | grep (-i) poco

   锁定形如libpoco-dev或libpoco-all-dev进行安装

    sudo apt-get install (-y) libpoco-dev