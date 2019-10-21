# Background

## Chan's vision
To create a fully autonomous service robot capable of elderly care, be it conversation, simple tasks like retrieving items such as food, drinks, medication, etc. 

## Poh's vision
To create a robot capable of traversing almost any terrain, including slippery floors, uneven grounds, multi obstacles, etc. Looking at recent developments in reinforcement learning (RL), it seems possible for us to create such a robot using RL instead of traditional control methods.

General idea is to have the simulation ready first such that we can determine the specifications necessary for the robot to move properly. Furthermore, the simulation could also be used to test alternative designs without the cost of manufacturing/purchasing new hardware.

After basic movement is possible, we could then implement obstacle avoidance, localisation and path planning, voice commands, etc. These can be either integrated from other teams' project or we could run our own.

# Roadmap (biped)
1. Create biped simulation with software architecture such that control of real robot and simulation robot is easily interchangeable
2. Create a simplified model capable to be trained by RL (3DOF robot arm in this case)
3. Optimise the training process
    - Determine how much speed up we can achieve on the simulation
    - Create a simple working reinforcement learning pipeline using simple RL algorithms and a simple reward function
    - Develop the embedded systems to enable efficient communication between ROS and the real robot
4. Test the trained agent in the real robot and compare the performances
5. Have a working biped simulation capable to be trained by RL
6. Train the biped using existing process
7. Evaluate designs and RL algorithms
8. Create random environments such that the robot can adapt to most terrain
9. Test the trained agent in some real uneven terrain

# Current team
1. Poh
    - Software engineering 
        - C++ (Gtkmm, ROS2)
        - C# (Xamarin, WPF, ASP.Net Core)
    - Embedded systems (STM32, PCB design)
    - Mechanical engineering (degree)
2. Frank
    - someone who just switched career from process engineer (almost completely unrelated field)
    - in training (python, software design principles, RL algorithms)
    - 3 months in
3. Ibrahim
    -  Software Engineering
          - C++, Python (ROS1)
    -  Robotics product development experience
    -  Computer Science Engineering (degree)
4. Joann
    - similar to Frank, except from a different unrelated field (1 month in)
5. Zi Pong
    - Kinda on the team, kinda not. Supervises multiple teams including this one but not really involved except in higher level decisionmaking

# Hiring plans
1. Mechanical engineer
    
    The plan is to hire another mechanical design engineer after we are capable of using the simulation to evaluate the performance of different designs. (Currently Poh acting as one if there is a need)

2. Embedded systems engineer

    Not sure (Poh acting as one currently)

3. Reinforcement learning engineers

    After we are capable of evaluating different RL algorithms and is in the process of developing a good algorithm and hyperparameter tuning.

4. Software engineer

    Unsure whether we could have enough work for SE after the simulation development is mostly finished, without going into RL territory

# Current development stage
Still at optimising training process

# Other teams
AFAIK
    - A team in China doing localisation and image based object following
    - A team in India doing voice recognition