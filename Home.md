This wiki details how to launch and run NEAT (Naturally Evolving Augmented Topology) experiments against Super Mario Bros - as well as providing a base testing framework for developing and running your own experiments and training algorithms.

While we have focused heavily on NEAT in our experimentation the setup is wholly based around OpenAI so it should be relatively easy to extend the system to use any form of network; provided it can leverage the OpenAI interface.

It is expected that the user is comfortable with and can install and use the following technologies:

* [Docker][docker] - required for setup
* [Python][python] - language used for framework and training scripts
* [OpenAI Gym][openai-gym] - base framework used to manage training scripts

## Getting started

To get started you will need to follow the [setup guide][setup-guide].

__Note__: This guide is geared against `*nix` based systems and has been tested mainly against Ubuntu Linux and macOS systems.  Some extra work will likely be required to make this work on Windows or other versions of Linux.

## Experiments

Within this project we have included four different experiments that can be launched within the Docker container.

* [Experiment 1](https://github.com/NES-NN/OpenAI-Testbed/wiki/Experiment-1)
* [Experiment 2](https://github.com/NES-NN/OpenAI-Testbed/wiki/Experiment-2)
* [Experiment 3](https://github.com/NES-NN/OpenAI-Testbed/wiki/Experiment-3)
* [Experiment 4](https://github.com/NES-NN/OpenAI-Testbed/wiki/Experiment-4)

## Training scripts

The section on training networks can be found [here][training-guide].

## Utility scripts

The section on utility scripts can be found [here][utils-guide].

You can also view an example of a trained network playing World 1 Level 1 [here](https://www.youtube.com/watch?v=49S8OAReedc).
[![](https://raw.githubusercontent.com/NES-NN/team-management/master/testing/49S8OAReedc.png)](https://www.youtube.com/watch?v=49S8OAReedc)

[docker]: https://www.docker.com/
[python]: https://www.python.org/
[openai-gym]: http://gym.openai.com/
[setup-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Getting-started
[training-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Training-scripts
[utils-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Utility-scripts
