The HyperTrainer CLI (Command Line Interface) is an alternative to the GUI for interacting with HyperTrainer. It allows a more direct access to functionality implemented in `ExperimentManager`; functions are implemented there first, and then they are accommodated in the GUI.

**To start the CLI**, run `cli.py` (in the `hypertrainer` folder).

## About the CLI

The CLI is based on [IPython](https://ipython.org/ipython-doc/stable/interactive/reference.html#embedding-ipython). It can be used like the interactive python interpreter, but there are more features like completion suggestions and shell commands (`ls`, `cd`, ...). You also have access to shortcut functions that allow you to interact with HyperTrainer. To show these shortcuts, execute `print_help()`. To know how to call these shortcuts, use the `help()` function (e.g. `help(create)`).

The shortcuts that take as input one or more task ids (`get`, `config`, `out`, `archive`, `delete`, `cancel` and `resume`) allow you multiple ways to pass arguments:
```python
cancel(4)          # Single task (A single Task object is returned!)
cancel(0, 1, 2)    # Multiple tasks (A List[Task] is returned!)
cancel([0, 1, 2])  # You can provide any iterable
cancel(range(3))   # equivalent to the above
```

## Submitting a task

Use the `create` shortcut:

```python
create('ht', 'hypertrainer/sample/plot_test.yaml')
```

* The first parameter is a string for selecting the ComputePlatform; either `ht` ([[HtPlatform Guide]]) or `local` ([[LocalPlatform Guide]]).
* The second parameter (a string) is the path to the [[Task config]]. Note that you can use `cd` and `ls` in the CLI to navigate to find your task config files.

Note that you can try submitting a task, using the samples provided in `hypertrainer/sample`.