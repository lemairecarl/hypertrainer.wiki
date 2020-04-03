You can instruct HyperTrainer to run scripts using a virtualenv or conda environment. This configuration is done project-wise. Suppose that, inside a folder (the "project path"), you have one or more task configs (and, maybe, one or more Python scripts). You can add an `env.yaml` file in this folder.

If you want to use **virtualenv**, your config will look like this:
```yaml
ht:  # HtPlatform
  conda: false
  path: /home/USERNAME/venv
```

For **Anaconda/Conda**:
```yaml
ht:
  conda: true
  conda_bin: /home/USERNAME/miniconda3/bin/conda
  path: /home/USERNAME/cenv
```