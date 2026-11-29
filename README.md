# AirHUST 2026 梯队培训 · 第一关 ~ 第三关

编号：15003

第三关选择的方向：**避障**（collision avoidance，人工势场法）。

## 目录

| 路径 | 内容 |
| --- | --- |
| `第一关/src/drone_bringup/` | 修好的构建配置与 `flight_node.cpp`（起飞 1.5 m、障碍 < 0.5 m 降落） |
| `第二关/src/template/` | 在 template 骨架上实现的绕圈任务（位置前瞻法） |
| `第三关/src/` | 避障工作空间：补齐 `avoidance.h` 的六处空 + 调参跑通任务一 |
| `第三关/证据/` | 实跑的 odom 轨迹 CSV 与仿真世界截图 |
| `第三关/原题README.md`、`原题collision_avoidance.md` | 原题说明（便于对照） |

## 环境

Ubuntu 20.04 + ROS Noetic + Gazebo 11 + PX4 SITL + MAVROS。

- 第一关使用题目自带的预编译后端 `install/`（`drone_backend` 包），**本仓库未包含**：它是二进制与消息定义，按题目说明请从原仓库取得，编译前执行 `source install/setup.bash`。
- 第二、三关的仿真用同一套 PX4 v1.13.3 + Gazebo 11；第三关的 world 为 `collision_1.world`。

## 编译

三关分别是独立的 catkin 工作空间，各自编译：

```bash
# 第一关
cd 第一关 && source install/setup.bash && catkin_make

# 第二关
cd 第二关 && catkin_make && source devel/setup.bash

# 第三关
cd 第三关 && catkin_make && source devel/setup.bash
```

## 结果

| 关卡 | 结果 |
| --- | --- |
| 第一关 | `catkin_make` 通过，`roslaunch drone_bringup mission.launch` 能起 `flight_node`；起飞至 1.5 m，障碍距离小于 0.5 m 后降落，后端打印「✅ 成功降落（高度 0.00 m）」 |
| 第二关 | 起飞 → 圆周起点 → 绕满 360° → 悬停 → 降落；实测半径均值 0.89 m、扫过 360.0°、绕圈 39.15 s |
| 第三关 | 起飞后沿 +x 避障飞行，穿过两根柱子到达目标 (6, 0)，距目标 0.3 m 内降落 |

每关的细节、参数取值理由和踩过的问题，见各目录下的 `说明.md`。

## 编码说明

原仓库源码是 GBK，本仓库已统一转成 UTF-8，中文注释在 GitHub 上可直接显示。编译不受影响。

## 怎么推到 GitHub

本机当前没有安装 git，三种方式任选：

**1. 装 Git for Windows 后在 15003 目录执行**

```bash
git init
git add .
git commit -m "AirHUST 2026 第一至三关"
git branch -M main
git remote add origin https://github.com/<你的账号>/15003.git
git push -u origin main
```

**2. 用 GitHub Desktop**：Add local repository → 选 `15003` → Publish repository。

**3. 网页上传**：新建仓库 → Add file → Upload files → 把 `15003` 文件夹里的**内容**拖进去（不要连文件夹一起拖，否则仓库里会多套一层 `15003/`）。

`.gitignore` 已排除 `build/`、`devel/`、`install/`、`logs/`。

