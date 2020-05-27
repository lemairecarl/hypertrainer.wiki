The HyperTrainer CLI (Command Line Interface) is an alternative to the GUI for interacting with HyperTrainer. It allows a more direct access to functionality implemented in `ExperimentManager`; functions are implemented there first, and then they are accommodated in the GUI.

**To start the CLI**, run `python cli.py` (from the root of the repo).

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

Please note:
* The first parameter is a string for selecting the ComputePlatform; either `ht` ([[HtPlatform Guide]]) or `local` ([[LocalPlatform Guide]]).
* The second parameter (a string) is the path to the [[Task config]]. Note that you can use `cd` and `ls` in the CLI to navigate to find your task config files.
* You can try submitting a task, using the samples provided in the `sample` directory.

## Monitoring tasks

To show the list of tasks, use the shortcut: `show()`. You will see an output similar to this:

```
  ID  UUID      Platf    Hostname    Name         Stat
----  --------  -------  ----------  -----------  ------
  32  f6024986  ht       localhost   epochs_test  Canc
  34  b7d23164  local                plot_test    Runn
```

Notes:
* The column `ID` corresponds to the `task_id`. This is what should be used with the CLI shortcut functions.
* The column `UUID` shows only the first part of the task's UUID. The UUID is used to create the `output_path` of a task (i.e. the `output_path` is the concatenation of the `output_root` and the UUID). To get the full UUID, evaluate `get(task_id).uuid`.

## Archiving and Deleting tasks

Archiving a task just "hides it". To archive a task, use `archive(task_id_or_ids)`. If you want to bring back an archived task to the main list, use `unarchive(task_id_or_ids)`. To show archived tasks, use:

```python
show(archived=True)
```

To delete a task and its output directory (along with all the files inside), use `delete(task_id_or_ids)`. **Only archived tasks can be deleted.** This is to prevent accidents, since there is no confirmation on delete, and **deletion cannot be undone**.

## Performing an hyperparameter search

See [[Performing an hyperparameter search]].