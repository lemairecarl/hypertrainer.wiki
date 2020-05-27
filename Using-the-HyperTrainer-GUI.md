The HyperTrainer GUI is web based, and allows you to submit tasks, monitor tasks, and visualize metrics. You could also be [[Using the HyperTrainer CLI]].

## Launching the dashboard

`cd` to the root of HyperTrainer's repo and run `start.sh` (make sure it has execute
permission). Then, browse to http://localhost:5000.

## Submitting a task

Click on `New`. Add the absolute path to the task config you want to use (see [[Task config]]). You can select the platform: [[LocalPlatform]] or [[HtPlatform]]. You can also optionally associate the task to a project tag. After having clicked "Submit", you should see the task appear in the table.

Please note:
* The task's UUID is used to create the `output_path` of a task (i.e. the `output_path` is the concatenation of the `output_root` and the UUID). The `output_path` is automatically added to the task config that will be fed to the python script.
* The only the first part of the UUID is shown in the table. To get the full UUID of a task, see [[Using-the-HyperTrainer-CLI#monitoring-tasks]].
* You can try submitting a task, using the samples provided in the `sample` directory.
* To execute your script in a virtualenv (or conda env), you will need to set up the [[Virtualenv and conda configuration]].

## Monitoring a task

When you refresh the dashboard (prefer using the `Refresh` button), a number of columns will update to inform you
of the status and progress of your tasks. To see the stdout and stderr, click
on a task. The monitoring panel will appear; it contains one tab for each
`.log` or `.txt` file in the output path of the script.

See [[Log Formats]] to know how to give HyperTrainer the info it needs.

## Visualizing a task

If your training script logs its metrics in the compatible format (see [[Log Formats]]), HyperTrainer will add a `Visualize` tab alongside the `out` and `err` tabs. In this tab, plots of the metrics appear.

You can try this by submitting `hypertrainer/sample/plot_test.yaml`.

## Archiving and Deleting

You can archive tasks by checking them and clicking on the "Archive" button. This will simply hide these tasks from the main list. To see the archived tasks, click on "Show archived tasks". Archived tasks can be unarchived or deleted. You must archive a task before you can delete it. Deletion cannot be undone.

## Performing an hyperparameter search

See [[Performing an hyperparameter search]].