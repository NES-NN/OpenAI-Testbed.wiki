## Experiment 2

This experiment takes the discovered stuck points from the base-line experiment and then trains a network on five consecutive points.  The idea here being that drill training on the most difficult sections of the level will help Mario solve the level faster than running from the top each time.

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

TODO

[setup-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Getting-started
