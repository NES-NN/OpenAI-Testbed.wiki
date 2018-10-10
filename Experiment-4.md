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
 

### Arguments

TODO

### How to launch?

TODO

### Outputs?

TODO

### Our Results?

Even after quadrupling the resources available for our experiments, this is where our poor configuration in experiment 1 really became apparent. Just like the NEAT player in experiment 1 the networks in this experiment progressed at a similar rate. Which unfortunately led to each training session running out of memory and crashing; there was a total of 160gb of data created. 

It is difficult to directly compare the results from experiment 1 and 4 but it seems that there was a slight improvement, which mainly came from an increase of information density, where a genome in experiment 1 would have to start from the start and play through the level to get to a new situation that it is not familiar with, by starting new genomes at the new points of information, training time was saved, allowing the NEAT player to progress through the level faster. 

The data from this experiment can be found [here](https://docs.google.com/spreadsheets/d/1hhd_SulIclO_ZER3GMKqQ2CR-NeIJru7Cf4z5m9d21U/edit?usp=sharing)

We believe that with a finely tuned NEAT Network, in conjunction with the increased information density method used in this experiment, a NEAT network should be able to progress through the level even the game a lot faster than a straight forward classic NEAT approach. 
