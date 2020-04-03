You can instruct HyperTrainer to run scripts using a virtualenv or conda environment. This configuration is done project-wise. Suppose that, inside a folder (the "project path"), you have one or more task configs (and, maybe, one or more Python scripts). You can add an `env.yaml` file in this folder.

If you want to use **virtualenv**, your config will look like this:
```yaml
ht:  # HtPlatform
  conda: false
  path: ~/venv
```

For **Anaconda/Conda**, you can either select an environment by **name**:

```yaml
ht:
  conda: true
  conda_bin: ~/miniconda3/bin/conda
  name: my_env_name
```

...or by **path**:
```yaml
ht:
  conda: true
  conda_bin: ~/miniconda3/bin/conda
  path: ~/cenv
```