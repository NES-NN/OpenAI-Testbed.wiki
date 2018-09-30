Welcome to the OpenAI Testbed wiki!

This wiki details how to launch and run NEAT (Naturally Evolving Augmented Topology) experiments against Super Mario Bros - as well as providing a base testing framework for developing and running your own experiments and training algorithms.

While we have focused heavily on NEAT in our experimentation the setup is wholly based around OpenAI so it should be relatively easy to extend the system to use any form of network; provided it can leverage the OpenAI interface.

It is expected that the user is comfortable with and can install and use the following technologies:

* [Docker][docker] - required for setup
* [Python][python] - language used for framework and training scripts
* [OpenAI Gym][openai-gym] - base framework used to manage training scripts

## Getting started

To get started you will need to follow the [setup guide][setup-guide].

__Note__: This guide is geared against `*nix` based systems and has been tested mainly against Ubuntu Linux and macOS systems.  Some extra work will likely be required to make this work on Windows or other versions of Linux.

## Training

The section on training networks can be found [here][training-guide].

## Utils

The section on utility scripts can be found [here][utils-guide].

[docker]: https://www.docker.com/
[python]: https://www.python.org/
[openai-gym]: http://gym.openai.com/
[setup-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/Setup:-Getting-started
[training-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/User-Manual:-Training-scripts
[utils-guide]: https://github.com/NES-NN/OpenAI-Testbed/wiki/User-Manual:-Util-scripts
