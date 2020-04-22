## Cloning the repo

First, `git clone` the repo on your personal computer.

Since this project depends on [Semantic-UI-CSS](https://github.com/Semantic-Org/Semantic-UI-CSS);
you will need to run this command inside the repo directory:

```bash
git submodule update --init --recursive
```

You will also need to clone the repo on the workers of your "cluster of workstations" (see [[HtPlatform Guide]]).

## Install HyperTrainer's requirements

**Make sure that you activate a Python 3 virtualenv (or conda env) before using HyperTrainer.**

From the repo directory, run:  
```
pip install -e .
```  
or with conda, run:  
```
conda install --file requirements.txt
```

## Installing Redis  
> **Note:** You should **not** install Redis on workstations that will only be workers. Head over to [[HtPlatform Guide]] for more details, and to test your "cluster of workstations".

In order to use HtPlatform, which allows to run jobs on a "cluster of workstations", you need to install [Redis](https://redis.io).

[Install Redis, as instructed in its docs](https://redis.io/topics/quickstart).

Then, run `redis-server` and look for any errors in the output.

Note: You might end up with a Redis service that starts on boot. You can disable this with `sudo systemctl disable redis-server` (if `systemctl` works on your system).