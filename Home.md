Instructions to Run Simulation
==============

Run the Simulation for Training/Evaluation
--------------
```
$ roslaunch neuro_stage_sim neuro_stage_sim.launch training_mode:=true (or training_mode:=false for evaluation mode)
```
(Option) Run the Simulation for Training/Evaluation
--------------
```
$ rosrun neuro_deep_planner neuro_deep_planner_node.py --mode=train --dir=<dir_name>

$ rosrun neuro_deep_planner neuro_deep_planner_node.py --mode=eval --dir=<dir_name>
```
(Option) Run the 'New' Simulation for Training/Evaluation
--------------
```
$ rosrun neuro_deep_planner neuro_costmap_planner_node.py --mode=train --dir=<dir_name>
$ rosrun neuro_deep_planner neuro_costmap_planner_node.py --mode=eval --dir=<dir_name>
```
Tensorboard
--------------
```
$ tensorboard --logdir=<dir_name>
```
