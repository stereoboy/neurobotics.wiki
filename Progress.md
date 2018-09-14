## 4. X/Y Control
### 2018-09-14
#### 4.2 Reinforcement Learning for Local Plan: Following CurvedLine + Moving Obstacle(x4 + Random) + Expanding Blacks
[![alt text](https://img.youtube.com/vi/pQ9eIAotEkA/0.jpg)](https://youtu.be/pQ9eIAotEkA)

- Data
  - commit id: [a4d440288bad58d23f6626fc8097d55007223961](https://github.com/stereoboy/neurobotics/commit/a4d440288bad58d23f6626fc8097d55007223961)
  - trained model: [20180914.tar.gz](https://drive.google.com/open?id=1ALE75i1LhKJA2whyDs5woTWosblUsKp7)
- Constraints
  - SubGoal = 0.8
  - Replay Buffer: On-Memory, ,Max_Size: 1,000,000, Start_Size: 2,000
  - Num Exps: 20,000, Num Steps:1,550,000
  - 4 Moving Obstacles: Random Movement using OU Process (Not simple circular motion)
  - Expanding Blacks on Costmaps
  - X/Y Move Only (No Rotation)
  - Wall Inside
  - 2.5 hz
  - Use Last 4 frame
  - 200x200
- Observations
  - Stop to avoid Moving Obstacle X2
  - ...


### 2018-09-11
#### 4.1 Reinforcement Learning for Local Plan: Following CurvedLine + Moving Obstacle(x4) + Expanding Blacks
[![alt text](https://img.youtube.com/vi/hgfkHLIc9CU/0.jpg)](https://youtu.be/hgfkHLIc9CU)
[![alt text](https://img.youtube.com/vi/Z0n4Zq9vv5U/0.jpg)](https://youtu.be/Z0n4Zq9vv5U)
[![alt text](https://img.youtube.com/vi/Av78D9lKsYc/0.jpg)](https://youtu.be/Av78D9lKsYc)

- Data
  - commit id: [0be3042734f98e02839626d3c2763828ae0846d8](https://github.com/stereoboy/neurobotics/commit/036f6cdd7d257d2b02d1acf36deba795b18874bb)
  - trained model: [20180911.tar.gz](https://drive.google.com/open?id=164kTeXvwDZPvjp4Ly-S78cYfRbj3qibe)
- Constraints
  - SubGoal = 0.8
  - Num Exps: 20,000, Num Steps:1,040,000
  - Increase Moving Obstacles: 2 -> 4
  - Expanding Blacks on Costmaps
  - X/Y Move Only (No Rotation)
  - Wall Inside
  - 2.5 hz
  - Use Last 4 frame
  - 200x200
- Observations
  - Stop to avoid Moving Obstacle X2
  - ...


### 2018-09-06
#### 4.0 Reinforcement Learning for Local Plan: Following CurvedLine + Moving Obstacle(x2)
[![alt text](https://img.youtube.com/vi/YgSrzGdZy9I/0.jpg)](https://youtu.be/YgSrzGdZy9I)
[![alt text](https://img.youtube.com/vi/jrv5ms8Q2m4/0.jpg)](https://youtu.be/jrv5ms8Q2m4)

- Data
  - commit id: commit [51429ea80e0746e0842f4c9fe6ecf4f57cb57884](https://github.com/stereoboy/neurobotics/commit/51429ea80e0746e0842f4c9fe6ecf4f57cb57884)
  - trained model: [20180906.tar.gz](https://drive.google.com/file/d/1ycEO59gT9H5TJ16pZtGjBzY19XB13z66/view?usp=sharing)
- Constraints
  - SubGoal
  - Num Exps: 20,000, Num Steps:460,000
  - X/Y Move Only (No Rotation)
  - Wall Inside
  - 2.5 hz
  - Use Last 4 frame
  - 200x200
- Observations
  - Stop to avoid Moving Obstacle X2
  - ...

## 3. X/Yaw Control + Forward Only 
### 2018-05-02
#### 3.0 Reinforcement Learning for Local Plan: X/Yaw Control + Foward Only
[![alt text](https://img.youtube.com/vi/RIHtXhtvT4U/0.jpg)](https://youtu.be/RIHtXhtvT4U)

- Constraints
  - SubGoal
  - Num Exps: 20,000, Num Steps:1,140,000
  - X/Yaw Move Rotation!!!!
  - Get Reward from Forward Movement only (Check Pose Orientation and Path Orientation)
  - Wall Inside
  - No Moving Obstacle
  - 4 frame skip
  - Use Last 4 frame
  - Use linear function as the final activation function
    - Easy Convergence
- Observations
  - Vibration at curved paths
  - Stupid Vibration Behavior when moving backward.
  - ...

## 2. X/Yaw Control
### 2018-04-27
#### 2.0 Reinforcement Learning for Local Plan: X/Yaw Control, not XY Control
[![alt text](https://img.youtube.com/vi/UHDdOb66Hfk/0.jpg)](https://youtu.be/UHDdOb66Hfk)

- Constraints
  - SubGoal
  - Num Exps: 20,000, Num Steps:1,670,000
  - X/Yaw Move Rotation!!!!
  - Wall Inside
  - No Moving Obstacle
  - 4frame skip
  - Use Last 4 frame
  - Use tanh as the final activation function
- Observations
  - Vibration at curved paths
  - ...

##### 2.0.1 Reinforcement Learning for Local Plan: X/Yaw Control, not XY Control
[![alt text](https://img.youtube.com/vi/V-Gp1wJUVPk/0.jpg)](https://youtu.be/V-Gp1wJUVPk)

- Constraints
  - Test Only, Trained on 200x200 map, Tested on 400x400 map)

## 1. X/Y Control
### 2018-04-10
#### 1.1 Reinforcement Learning for Local Plan: Following CurvedLine
[![alt text](https://img.youtube.com/vi/_qGvCMVrrfU/0.jpg)](https://youtu.be/_qGvCMVrrfU)

- Constraints
  - SubGoal
  - Num Exps: 20,000, Num Steps:40,000
  - X/Y Move Only (No Rotation)
  - Wall Inside
  - No Moving Obstacle
  - 4frame skip
  - Use Last 4 frame
  - 200x200
- Observations
  - ZigZag Move
  - ...
##### 1.1.1 Reinforcement Learning for Local Plan: Following CurvedLine
[![alt text](https://img.youtube.com/vi/NpJTaJXHITU/0.jpg)](https://youtu.be/NpJTaJXHITU)

- Constraints
  - Just Test Previous Trained Model on 400x400 map. (Without Training on 400x400 map)
  - SubGoal
  - Num Exps: 20,000, Num Steps:40,000
  - X/Y Move Only (No Rotation)
  - Wall Inside
  - No Moving Obstacle
  - 4frame skip
  - Use Last 4 frame
- Observations
  - ZigZag Move
  - ...

### 2018-04-05 
#### 1.0 Reinforcement Learning for Local Plan: BaseLine
[![alt text](https://img.youtube.com/vi/NCzZ8_jXDDc/0.jpg)](https://youtu.be/NCzZ8_jXDDc)

- Constraints
  - SubGoal
  - Num Exps: 20,000, Num Steps:2,900,000
  - X/Y Move Only (No Rotation)
  - No Wall Inside
  - No Moving Obstacle
- Observations
  - ZigZag Move
  - ...

## 0. BaseLine
[![alt text](https://img.youtube.com/vi/_cYN1tBiABs/0.jpg)](https://youtu.be/_cYN1tBiABs)