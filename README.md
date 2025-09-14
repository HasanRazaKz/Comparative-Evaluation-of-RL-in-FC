# Comparative-Evaluation-of-RL-in-FC
This repository contains Simulation for RL in FC
you can use it to see the performance curves for currently trained agents 
or carefully look for observation and actions, and Train your own agents.

Requirements
- Matlab 2024b required.
- RL Toolbox required.
- Simulink Toolbox required.
- UAV Toolbox required.
- Trained_agent folder contains the trained agent ready to be loaded.

Instructions:
- Navigate to the associated algorithm's folder within Matlab File Explorer.
- Run the Sim_Run.m to get the Altitude, Heading and Roll plots.
- Run the follwoing commands after running Sim_Run.m to clear Matlab workspace
close_system('main', 0);
clear all;
clc;
