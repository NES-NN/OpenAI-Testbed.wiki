## Experiment 4

In this experiment we do a variation of both 2 and 3.
Experiment 2 had a single population of networks try to pass each stuck point, 
we are doing the same thing in this Experiment.  However, Exp. 2 assessed the network after 
running against all stuck points, in this experiment the networks are assessed only for the current 
stuck point they are targeted too. Only after passing the first stuck point, are the networks moved to the next for training and assessment.

The idea of this experiment is that Experiment 2 showed that a network learning how to pass all stuck points in parallel was too difficult for NEAT.  And Experiment 3 showed that some stuck points are harder than others.
This experiment takes both into account and trains the networks on one stuck point at a time, moving from easiest to hardest, only after the mean of the population have learnt how to handle that challenge.

Mario usually starts at position 40, in this training he starts at 530 and only after overcoming that moves on to 1320, 1600, 2204 and 2800:
![](https://github.com/NES-NN/team-management/blob/master/testing/stuck%20points%201-1.png)
 