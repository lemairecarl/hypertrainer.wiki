## Cloning the repo

First, `git clone` the repo on your personal computer.

Since this project depends on [Semantic-UI-CSS](https://github.com/Semantic-Org/Semantic-UI-CSS);
you will need to run this command inside the repo directory:

```bash
git submodule update --init --recursive
```

## Installing Redis

In order to use HtPlatform, which allows to run jobs on a "cluster of workstations", you need to install [Redis](https://redis.io).

[Install Redis, as instructed in its docs](https://redis.io/topics/quickstart).

Then, run `redis-server` and look for any errors in the output.

You should not install Redis on workstations that will only be workers. Head over to [[HtPlatform Guide]] for more details, and to test your "cluster of workstations".