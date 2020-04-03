The HyperTrainer GUI is web based, and allows you to submit tasks, monitor tasks, and visualize metrics. You could also be [[Using the HyperTrainer CLI]].

## Launching the dashboard

`cd` to the root of HyperTrainer's repo and run `start.sh` (make sure it has execute
permission). Then, browse to http://localhost:5000.

## Submitting a task

Click on `New`. Add the absolute path to the task config you want to use (see [[Task config]]). You can select the platform: [[LocalPlatform]] or [[HtPlatform]]. You can also optionally associate the task to a project tag. After having clicked "Submit", you should see the task appear in the table.

Note that you can try submitting a task, using the samples provided in `hypertrainer/sample`.

To execute your script in a virtualenv (or conda env), you will need to set up the [[Virtualenv and conda configuration]].

## Monitoring a task

When you refresh the dashboard, a number of columns will update to inform you
of the status and progress of your tasks. To see the stdout and stderr, click
on a task. The monitoring panel will appear; it contains one tab for each
`.log` or `.txt` file in the output path of the script.

See [[Log Formats]] to know how to give HyperTrainer the info it needs.

## Visualizing a task

Submit the script `dummy.py` with the config `plot_test.yaml`. Then, select the
task and click on "Monitor". A dummy loss curve will appear in an interactive
plot.

_See section "Log Formats" to know how to communicate your metrics to
HyperTrainer._

## Performing an hyperparameter search

Submit the script `dummy.py` with the config `hp_test.yaml`. You should see
three tasks appear in the table. These tasks are all the same, except that they
have a different value in their config YAML for `training.learning_rate`. The
configuration of the hyperparameter search is inside `hp_test.yaml` -- have a
look at it.