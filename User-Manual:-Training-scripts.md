This document details how to use the various Training scripts available within the root `train` directory of this project.

__Note__: Before running any of these scripts you must first follow the [Quickstart](https://github.com/NES-NN/OpenAI-Testbed#quickstart) guide to generate and launch the Docker container.

## NEAT: [agent.py](https://github.com/NES-NN/OpenAI-Testbed/blob/master/train/NEAT/agent.py)

The `agent` trainer allows you to train your NEAT network on specific chunks of a level of Super Mario Bros.  It utilises a local state management system to quickly start training from a specific point within a level and will only train up until a specific endpoint within the level.

This allows you to focus your network on specific problems that it might not be able to solve as quickly if it has to play through the entire level to reach what is essentially a "stuck-point".

```bash
usage: agent.py [-h] [--config-path CONFIG_PATH] [--num-cores NUM_CORES]
                [--state-path STATE_PATH] [--session-path SESSION_PATH]
                [--input-distance INPUT_DISTANCE]
                [--target-distance TARGET_DISTANCE] [--checkpoint CHECKPOINT]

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

From the above help output the two main variables to take note of are the input and target distance variables.  These allow you to specify the start and stop distances for the training run.

### How does it work?

As Mario trains he advances within the level, as he advances we store state from the game to disk in the following format - `{{ level }}-{{ distance }}.fcs` - initially we have no state so we start from the very beginning of the level.

As we progress we begin to have more and more state and can begin to start specialising the training to more targeted regions of the level.

Once a stuckpoint is found and we have the appropriate local state we can begin to train Mario on a specific segment of the level with the following command:

```bash
python3 agent.py --input-distance 400 --target-distance 550
```

This will begin training from a local state file that is as close to 400 distance as possible and will consider the training completed at distance 550 - the network will be updated accordingly as it is trained on this specific set.

## NEAT: [evolve.py](https://github.com/NES-NN/OpenAI-Testbed/blob/master/train/NEAT/evolve.py)

The `evolve` trainer is our core training script which allows us to train a network to start to solve Super Mario Bros.  It will automatically train across all levels of the game and will save state as it goes (this state saving is useful for the `agent` trainer only currently).

__Info__: The `agent` system will be embedded into `evolve` next to allow our system to automatically drop into a localised training loop on detection of a "stuckpoint".  The `agent` system is a manual PoC of this eventually automatic system.

The key difference between this script and the `agent` script is that it will train until we reach the end of the game - it does not have a kill point as such.  It will however periodically checkpoint its progress to disk (by default every generation) so that it can be killed without losing any progress.

```bash
usage: evolve.py [-h] [--config-file CONFIG_FILE] [--session SESSION]
                 [--num-cores NUM_CORES] [--display DISPLAY]

Mario NEAT Trainer

optional arguments:
  -h, --help            show this help message and exit
  --config-file CONFIG_FILE
                        The path to the NEAT parameter config file to use
  --session SESSION     Where to put states and checkpoints
  --num-cores NUM_CORES
                        The number of cores on your computer for parallel
                        execution
  --display DISPLAY     The display to bind to to allow FCEUX to launch
```