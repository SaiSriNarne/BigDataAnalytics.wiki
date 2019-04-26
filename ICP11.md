**Deep Reinforcement Learning-**
     Google’s DeepMind published its famous paper playing Atari with Deep Reinforcement  Learning, in which they introduced  a new algorithm called Deep Q Network(DQN for short) in 2013. 
•It demonstrated  how an AI agent can learn to play games by just observing  the screen without  any prior information about those games. 
•The result  turned  out to be pretty  impressive. 

**Libraries Used**-
•OpenAI Gym: which  provides  a simple  interface for interacting  with the environment of a lot of old video games (they’ve got a good collection of Atari games).
•Keras: which  is capable of running  on top of the  Deep Learning library.

**Hyper Parameters**-
•There are some parameters that have to be passed to a reinforcement learning agent. You will see these over and over again.
**•episodes-**a number of games we want the agent to play.
**•gamma-**aka decay or discount rate, to calculate the future discounted reward.
**•epsilon-**aka exploration rate, this is the rate in which an agent randomly decides its action rather than prediction.
**•epsilon_decay-**we want to decrease the number of explorations as it gets good at playing games.
**•epsilon_min-**we want the agent to explore at least this amount.
**•learning_rate-**Determines how much neural net learns in each iteration.

**Cartpole-**
A pole is attached by an un-actuated joint to a cart, which moves along a frictionless track. The system is controlled by applying a force of +1 or -1 to the cart. The pendulum starts upright, and the goal is to prevent it from falling over. A reward of +1 is provided for every timestep that the pole remains upright. The episode ends when the pole is more than 15 degrees from vertical, or the cart moves more than 2.4 units from the center.
Code-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP11/Code.JPG)
Output-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP11/CartPole.JPG)
**MountainCar-**
A car is on a one-dimensional track, positioned between two "mountains". The goal is to drive up the mountain on the right; however, the car's engine is not strong enough to scale the mountain in a single pass. Therefore, the only way to succeed is to drive back and forth to build up momentum.
Code-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP11/Changes_Mountain.JPG)

Output-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP11/Mountain.JPG)
**Acrobot-**
The acrobot system includes two joints and two links, where the joint between the two links is actuated. Initially, the links are hanging downwards, and the goal is to swing the end of the lower link up to a given height.
Output-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP11/Acrobat.JPG)

**Pendulum-**
The inverted pendulum swingup problem is a classic problem in the control literature. In this version of the problem, the pendulum starts in a random position, and the goal is to swing it up so it stays upright.
Output-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP11/Pendulum.JPG)

[Link to code](https://github.com/SaiSriNarne/BigDataAnalytics/tree/master/ICP11)
