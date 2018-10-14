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

This experiment was customised with the following settings:
STUCK_POINT was set via the above distances
DRILL_LENGTH = 350
PASS_LENGTH = DRILL_LENGTH - 100

### Arguments

```bash
usage: agent.py [-h] [--config-path CONFIG_PATH] [--num-cores NUM_CORES]
                [--state-path STATE_PATH] [--session-path SESSION_PATH]
                [--input-distance INPUT_DISTANCE]
                [--target-distance TARGET_DISTANCE]

Mario NEAT Agent Trainer

optional arguments:
  -h, --help            show this help message and exit
  --config-path CONFIG_PATH
                        The path to the NEAT parameter config file to use
  --num-cores NUM_CORES
                        The number of cores on your computer for parallel
                        execution
  --state-path STATE_PATH
                        The directory to pull and store states from
  --session-path SESSION_PATH
                        The directory to store output files within
  --input-distance INPUT_DISTANCE
                        The target distance Mario should start training from
  --target-distance TARGET_DISTANCE
                        The target distance Mario should achieve before
                        closing
```

By default we use the following arguments:

* `--config-path`: `/opt/train/NEAT/config-feedforward`
* `--num-cores`: `1`
* `--state-path`: `/opt/train/Experiment_4/states/`
* `--session-path`: `/opt/train/Experiment_4/session/`
* `--input-distance`: `40`
* `--target-distance`: `1000`

__Note__: To speed up training it is recommended to increase the core count to the maximum your computer can handle.

### How to launch?

Assuming you have followed the [setup guide][setup-guide] you should have a running Docker container ready to execute the training.

```bash
$ docker exec -it openai_smb /bin/bash
$ cd /opt/train/Experiment_4/
$ export DISPLAY=:1
$ python3 agent.py
```

### Outputs?

By default all output is stored to the `session-path` variable which defaults to `./train/Experiment_4/session/`.  Within this directory you will find the following:

* `{point}-stats.csv` - Information about each generation that is saved in a single file; can be used to model and drill into the development of your network over time
* `avg_fitness.svg` - Diagram showing the average fitness over-time (updated after each generation); view in your browser
* `speciation.svg` - The size of the species per generation; view in your browser
* `Best-X.pkl` - The best genome of each generation saved as an individual file; these can be used with the `PlayBest` utility program
* `checkpoints/neat-checkpoint-{point}-x` - The checkpoint file; training is always resumed from the latest checkpoint available


### Our Results?

Even after quadrupling the resources available for our experiments, this is where our poor configuration in experiment 1 really became apparent. Just like the NEAT player in experiment 1 the networks in this experiment progressed at a similar rate. Which unfortunately led to each training session running out of memory and crashing; there was a total of 160gb of data created. 

It is difficult to directly compare the results from experiment 1 and 4 but it seems that there was a slight improvement, which mainly came from an increase of information density, where a genome in experiment 1 would have to start from the start and play through the level to get to a new situation that it is not familiar with, by starting new genomes at the new points of information, training time was saved, allowing the NEAT player to progress through the level faster. 

The data from this experiment can be found [here](https://docs.google.com/spreadsheets/d/1hhd_SulIclO_ZER3GMKqQ2CR-NeIJru7Cf4z5m9d21U/edit?usp=sharing)

We believe that with a finely tuned NEAT Network, in conjunction with the increased information density method used in this experiment, a NEAT network should be able to progress through the level even the game a lot faster than a straight forward classic NEAT approach.

[setup-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Getting-started 
