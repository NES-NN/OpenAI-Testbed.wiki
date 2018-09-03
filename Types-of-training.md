### Headless training

Training in headless mode is the most performant way to train and can be achieved in two distinct ways.

1. Via the Wooey web UI
2. Directly on the CLI via a Docker exec session

Both methods utilise the same training script which accepts the following arguments:

```
usage: Train.py [-h] [--config-file CONFIGFILE] [--episodes EPISODES]
                [--generations GENERATIONS] [--save-file SAVEFILE]
                [--play-best] [--num-cores NUMCORES]
                [--parallel-logging-file PARALLELLOGGINGFILE]
                [--snapshots-dir SNAPSHOTSDIR] [--display DISPLAY] [--v]

Mario NEAT Trainer

optional arguments:
  -h, --help            show this help message and exit
  --config-file CONFIGFILE
                        The path to the NEAT parameter config file to use
  --episodes EPISODES   The number of times to run a single genome. This takes
                        the fitness score from the mean of all the runs
  --generations GENERATIONS
                        The number of generations to evolve the network
  --save-file SAVEFILE  Uses a checkpoint to start the simulation
  --play-best           Play the best of a trained network
  --num-cores NUMCORES  The number of cores on your computer for parallel
                        execution
  --parallel-logging-file PARALLELLOGGINGFILE
                        The file path to log all requisite information from
                        every genome
  --snapshots-dir SNAPSHOTSDIR
                        The snapshots directory for VINE logging
  --display DISPLAY     The virtual display buffer to bind on. Will only bind
                        on positive integers
  --v                   Shows fitness for each species
```

#### Wooey

After launching the container navigate to `localhost:8000` in your browser to access the UI.  From there select the `Train` script and then configure the options for your run.

This will begin a background process that will run the training to completion.

#### CLI

After launching the container create a shell session via:

```
$ docker exec -it openai_smb /bin/bash
```

Once within the container navigate to:

```
$ cd /opt/train/NEAT/
```

You can now launch the training session via (supplying the arguments you need):

```
$ python3 Train.py
```

### Visual training

To visualise the training you will need to run it via a VNC session within the container.  First access the VNC server via `localhost:5900` and use the password `password`.  Once within a VNC session you will need to:

1. Open a local shell session by right clicking within the session and then selecting - `Applications > Shells > Bash`
2. Change directory to `$ cd /opt/train/NEAT/`
3. Launch the training via `$ python3 Train.py`