### Headless training

Training in headless mode is the most performant way to train and can be achieved in two distinct ways.

1. Via the Wooey web UI
2. Directly on the CLI via a Docker exec session

#### Wooey

After launching the container navigate to `localhost:8000` in your browser to access the UI.  From there select the `evolve` or `agent` script and then configure the options for your run.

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
$ python3 agent.py
```

### Visual training

To visualise the training you will need to run it via a VNC session within the container.  First access the VNC server via `localhost:5900` and use the password `password`.  Once within a VNC session you will need to:

1. Open a local shell session by right clicking within the session and then selecting - `Applications > Shells > Bash`
2. Change directory to `$ cd /opt/train/NEAT/`
3. Launch the training via `$ python3 agent.py`