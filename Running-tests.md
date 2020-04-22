Here are the instructions for running HyperTrainer's unit tests.

## Prepare for HtPlatform testing

The following steps are required for the HtPlatform unit tests to pass.

1. Start Redis: `python start_redis.py`
2. Start a local worker: `python worker.py --hostname localhost`

## Launching in a terminal

Make sure the right virtualenv (or conda env) is activated, then run `pytest` in the HyperTrainer repo root.

## Launching in PyCharm

Running tests in PyCharm enables easier navigation of test results.

1. [Create a run configuration](https://www.jetbrains.com/help/pycharm/creating-and-editing-run-debug-configurations.html) using the pytest template. In the "target" field, put the root of the HyperTrainer repo.
2. [Run the configuration](https://www.jetbrains.com/help/pycharm/running-applications.html). The Test panel should show up.