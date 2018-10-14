## Experiment 2

Taking the stuck points discovered in Experiment 1,
This experiment trains a population of networks using each stuck point as an episode.
After the episode, the resulting networks are run from the start, and their fitness assessed based on that runs distance.

This experiment is to assess if there is a benefit to having networks drilled on just those sections of the game that showed as difficult via the results in Experiment 1.

NEAT has a function for running multiple training runs and calculating the fitness based on the aggregation of all the runs.  This is helpful in cases where randomness in the environment may result in an individual run succeeding due to "luck".  By using the session functionality to have the network assessed in each suck point, we force the network evolution to develop in a way that is beneficial in passing all areas at the same time.
 
Mario usually starts at position 40, in this training he starts at 530, 1320, 1600, 2204 and 2800:
![](https://github.com/NES-NN/team-management/blob/master/testing/stuck%20points%201-1.png)

### Arguments

```bash
usage: agent.py [-h] [--config-path CONFIG_PATH] [--num-cores NUM_CORES]
                [--state-path STATE_PATH] [--session-path SESSION_PATH]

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
```

By default we use the following arguments:

* `--config-path`: `/opt/train/NEAT/config-feedforward`
* `--num-cores`: `1`
* `--state-path`: `/opt/train/Experiment_2/AllYouCanEat-SavePoints/`
* `--session-path`: `/opt/train/Experiment_2/session/`

__Note__: To speed up training it is recommended to increase the core count to the maximum your computer can handle.

### How to launch?

Assuming you have followed the [setup guide][setup-guide] you should have a running Docker container ready to execute the training.

```bash
$ docker exec -it openai_smb /bin/bash
$ cd /opt/train/Experiment_2/
$ export DISPLAY=:1
$ python3 agent.py
```

### Outputs?

By default all output is stored to the `session-path` variable which defaults to `./train/Experiment_2/session/`.  Within this directory you will find the following:

* `point-stats.csv` - Information about each generation that is saved in a single file; can be used to model and drill into the development of your network over time
* `avg_fitness.svg` - Diagram showing the average fitness over-time (updated after each generation); view in your browser
* `speciation.svg` - The size of the species per generation; view in your browser
* `Best-X.pkl` - The best genome of each generation saved as an individual file; these can be used with the `PlayBest` utility program
* `checkpoints/neat-checkpoint-point-x` - The checkpoint file; training is always resumed from the latest checkpoint available

### Our results?

We found that this experiment was quite flawed, by running a network over several difficult areas of the level, that unless a genome was good at all training points, potential genomes that were good at some areas were discarded because they didn’t perform on all areas. We originally intended that run this over 500 generations but decided to stop after 100. As you can see in Figure A the NEAT players performance decreased over the experiment. 

![](https://raw.githubusercontent.com/NES-NN/team-management/master/testing/exp2.png)

_Figure A – the best genomes progress compared to the best genomes progress in experiment 1_

Data used to generate the above graph can be found [here](https://docs.google.com/spreadsheets/d/1Cic4jTSDktc8_4NovtJ7xk6p2Tjw6w1aSQGuiHegruw/edit?usp=sharing)

The issue is that NEAT would have had to randomly generate a genome that would have been able to perform over all types of challenges on the level. While this is theoretically possible, it reminds me of the Infinite monkey theorem. Statistically the standard NEAT configuration would always out perform this. 

[setup-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Getting-started
