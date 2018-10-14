## Experiment 1

This is our baseline experiment training a NEAT network to play Super Mario Bros.  This script will train for 500 generations before exiting but you can quit and resume the training at anytime from the previously saved checkpoint (saves are taken after each generation completes).

This experiment should yield how fast Mario can learn to play SuperMarioBros and can help find the "stuck points" in the levels which are the most difficult points in the level for the network to overcome.  These points form the basis of our focus for later experiments.

__Note__: Depending on your available CPU power this experiment will take quite a long time to complete as each generation uses a population size of 150 - so you will be executing 75,000 training loops.

### Arguments

```bash
usage: evolve.py [-h] [--config-path CONFIG_PATH] [--num-cores NUM_CORES]
                 [--state-path STATE_PATH] [--session-path SESSION_PATH]
                 [--display DISPLAY]

Mario NEAT Trainer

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
  --display DISPLAY     The display to bind to to allow FCEUX to launch
```

By default we use the following arguments:

* `--config-path`: `/opt/train/NEAT/config-feedforward`
* `--num-cores`: `1`
* `--state-path`: `/opt/train/NEAT/states/`
* `--session-path`: `/opt/train/NEAT/session/`
* `--display`: `:1`

__Note__: To speed up training it is recommended to increase the core count to the maximum your computer can handle.

### How to launch?

Assuming you have followed the [setup guide][setup-guide] you should have a running Docker container ready to execute the training.

```bash
$ docker exec -it openai_smb /bin/bash
$ cd /opt/train/NEAT/
$ export DISPLAY=:1
$ python3 evolve.py
```

Once running you should see output appear in the local directory along with the following CLI output:

```bash
...

 ****** Running generation 0 ******

Population's average fitness: 156.00000 stdev: 118.94032
Best fitness: 301.00000 - size: (6, 1248) - species 1 - id 5
Average adjusted fitness: 0.444
Mean genetic distance 1.540, standard deviation 0.280
Saving checkpoint to /opt/train/NEAT/session/checkpoints/neat-checkpoint-0
Population of 5 members in 1 species:
   ID   age  size  fitness  adj fit  stag
  ====  ===  ====  =======  =======  ====
     1    0     5    156.0    0.444     0
Total extinctions: 0
Generation time: 24.724 sec

Best individual in generation 0 meets fitness threshold - complexity: (6, 1248)

...
```

__Note__: In the above the `pop_size` has been altered to 5 from 150.

### Outputs?

By default all output is stored to the `session-path` variable which defaults to `./train/NEAT/session/`.  Within this directory you will find the following:

* `stats.csv` - Information about each generation that is saved in a single file; can be used to model and drill into the development of your network over time
* `avg_fitness.svg` - Diagram showing the average fitness over-time (updated after each generation); view in your browser
* `speciation.svg` - The size of the species per generation; view in your browser
* `Best-X.pkl` - The best genome of each generation saved as an individual file; these can be used with the `PlayBest` utility program
* `checkpoints/neat-checkpoint-x` - The checkpoint file; training is always resumed from the latest checkpoint available

### Our results?

To ensure that we got a statistical average for our baseline experiment; we ran the experiment 5 times, in which the NEAT player attempted World 1 Level 1 375,00 times. 
What we found was that the NEAT players progress on average increased rapidly for the first 20 generations until it reached what we are calling the first stuck point, the first set of pipes. At this point its progress, while still present, decreased drastically.

![](https://raw.githubusercontent.com/NES-NN/team-management/master/testing/sp1.gif)

_Stuck point 1_


As you can see in Figure A the NEAT players progress increased consistently by 40 per 100 generations; This is quite slow, at this rate it would take about 6700 generations to complete the level. This was mainly due to a poor configuration of the NEAT parameters. Unfortunately, we missed this and would cripple our later experiments, especially experiment 3&4. 

![](https://raw.githubusercontent.com/NES-NN/team-management/master/testing/exp1.png)

_Figure A – the average of all 5 experiments over 500 generations._

All results of this experiment can be found [here](https://docs.google.com/spreadsheets/d/1olmjNamotvs-rN5xXllI33c2tzNqHICWdeZd1kliS-E/edit?usp=sharing)

[setup-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Getting-started
