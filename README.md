# ANYmal-C ROS2 Description 🤖

NVIDIA Isaac-orbit의 기존 ROS1(catkin) 기반 ANYmal-C URDF 도면을 **ROS2(ament_cmake) 환경에 맞게 완벽히 마이그레이션(Migration)**한 패키지입니다. RViz2를 통한 3D 시각화 및 시뮬레이션 시간(Sim Time) 동기화를 지원합니다.

![RViz2 걷는 모습 예시](블로그에_올리신_rviz2_걷는모습_gif_주소_넣는곳)

## 🛠 Tech Stack
* **OS:** Ubuntu 22.04
* **Middleware:** ROS2 Humble
* **Tools:** URDF, RViz2, CMake

## 🔗 Related Repositories
이 도면은 아래의 제어 데이터와 결합되어 RViz2에서 시각화됩니다.
* **강화학습 메인 두뇌:** [anymal_rl_project](https://github.com/FragrantMan/anymal_rl_project)
* **데이터 전송 브릿지:** [isaac_data_bridge](https://github.com/FragrantMan/isaac_data_bridge)

## 🚀 Quick Start
```bash
# 1. 패키지 빌드
cd ~/ros2_ws
colcon build --packages-select anymal_c_ros2_description

# 2. 시각화 런치 파일 실행 (use_sim_time 적용)
source install/setup.bash
ros2 launch anymal_c_ros2_description display_anymal.launch.py

-아래는 공식 문서 입니다-

# ANYmal C Robot Description (URDF)
## Overview

This package contains a simplified robot description (URDF) of the [ANYmal C robot](https://www.anybotics.com/anymal) developed by [ANYbotics](https://www.anybotics.com).

The extended ANYmal C robot description, simulation, and control software is available exclusively to members of the [ANYmal Research community](https://www.anymal-research.org). For more information and membership applications, contact info@anybotics.com.

**Author & Maintainer: Linus Isler, [ANYbotics](https://www.anybotics.com)**

[![ANYmal C Robot Description](doc/anymal_c_rviz.png)](doc/anymal_c_rviz.png)

## License

This software is released under a [BSD 3-Clause license](LICENSE).


## Usage

Load the ANYmal description to the ROS parameter server:

    roslaunch anymal_c_simple_description load.launch

To visualize and debug the robot description, start the standalone visualization (note that you have to provide the following additional dependencies: `joint_state_publisher`, `robot_state_publisher`, `rviz`):

    roslaunch anymal_c_simple_description standalone.launch

### Launch files

* **`load.launch`:** Loads the URDF to the parameter server. Meant to be included in higher level launch files.

* **`standalone.launch`:** A standalone launch file that starts RViz and a joint state publisher to debug the description.
