# ROS2 迷宫导航与搜救任务 (ROS2 Maze Navigation and Search-Rescue Task)

[![Status](https://img.shields.io/badge/Status-Completed-success)](https://github.com/1062270094zsl-cloud/ros2-maze-navigation-searchforce)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

## 📋 项目概述

**项目名称：** ROS2 迷宫导航与搜救任务  
**英文名称：** ROS2 Maze Navigation and Search-Rescue Task  
**时间：** 2025.04 -- 2025.07  
**角色：** 课题负责人

基于 ROS2 Navigation 框架开发迷宫自主导航系统，实现实时建图、路径规划与目标定位。

## 🛠️ 技术栈

A*路径规划 | SLAM | LiDAR+相机融合 | ROS2 | OpenCV

## 🎯 主要工作

1. 自行实现拓扑路径规划算法
2. 结合 A* 搜索完成起点至目标点最优路径计算
3. 利用 SLAM 模块进行环境建图与探索路径优先级规划
4. 通过 OpenCV 识别标志物并计算目标坐标，实现自主搜救与返回路径规划

## 📊 量化成果

系统在实验室环境下无人干预完成自主探索任务，导航成功率达 95%+

## 📁 项目结构

```
ros2-maze-navigation-searchforce/
├── README.md
├── LICENSE
├── docs/
│   └── papers/
│       └── Searchforce.pdf          # 项目文档
└── assets/
    └── images/
        └── maps/
            └── Maze2.png            # 迷宫地图
```

## 📸 项目资源

### 项目文档
- **项目文档**: [`docs/papers/Searchforce.pdf`](docs/papers/Searchforce.pdf)
  - 包含项目完整说明、技术方案、实现细节和测试结果

### 地图资源
- **迷宫地图**: [`assets/images/maps/Maze2.png`](assets/images/maps/Maze2.png)
  - 系统测试使用的迷宫地图

#### 地图展示
<div align="center">
  <img src="assets/images/maps/Maze2.png" alt="Maze Map" width="500"/>
</div>

### 演示截图
- **导航演示**: [`assets/images/demos/maze-navigation-demo.png`](assets/images/demos/maze-navigation-demo.png)
  - 系统运行时的导航演示截图

#### 演示展示
<div align="center">
  <img src="assets/images/demos/maze-navigation-demo.png" alt="Maze Navigation Demo" width="600"/>
</div>

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/1062270094zsl-cloud/ros2-maze-navigation-searchforce.git
cd ros2-maze-navigation-searchforce

# 查看项目文档
# 打开 docs/papers/Searchforce.pdf 查看项目详细说明
# 查看 assets/images/maps/ 目录下的地图资源
```

## 📄 许可证

This project is licensed under the MIT License.

## 👤 作者

**Shili Zhang** - [GitHub](https://github.com/1062270094zsl-cloud)

## 🔗 相关链接

- [Portfolio](https://github.com/1062270094zsl-cloud/1062270094zsl-cloud)
- [其他项目](https://github.com/1062270094zsl-cloud?tab=repositories)

---

**最后更新：** 2025年1月
