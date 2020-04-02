To launch a task through HyperTrainer, you only need to give one YAML file: the **task config**. This file describes how to run the task. Here is an example of a minimal task config:

```yaml
script: foo_script.py
output_root: /home/USERNAME/foo_script_outputs
```

Notes:

* The `script` field should contain the path to the python script to be launched. The path can be absolute, or relative. If the path is relative, it will be relative to the location of the task config file. Using a relative path requires that all absolute paths are identical on the HyperTrainer server computer and on the workers.
* The `output_root` is the root directory where HyperTrainer will create subfolders for each new submission of the task. This path **must be absolute** and valid on all workers.

The task config file should also contain all the input values required by your script. HyperTrainer will run `python foo_script.py foo_config.yaml`. It is considered a best practice to give the inputs to your scripts using a YAML file, instead of command line arguments. With HyperTrainer, this is the only option (yet). For example:

```yaml
script: foo_script.py
output_root: /home/USERNAME/foo_script_outputs

num_epochs: 100
optimizer: adam
learning_rate: 3e-4
```

You will need to do some configuration to indicate to HyperTrainer which virtualenv you want to use (by default, "raw" `python` is used). Add a `env.yaml` file next to your task config file. If you want to use `virtualenv`, it will resemble this:
```yaml
local:  # LocalPlatform
  conda: false
  path: /home/USERNAME/venv
ht:  # HtPlatform
  conda: false
  path: /home/USERNAME/venv
```

For Anaconda/Conda:
```yaml
local:
  conda: true
  conda_bin: /home/USERNAME/miniconda3/bin/conda
  path: /home/USERNAME/cenv
ht:
  conda: true
  conda_bin: /home/USERNAME/miniconda3/bin/conda
  path: /home/USERNAME/cenv
```
