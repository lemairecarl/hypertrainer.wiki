To perform an hyperparameter search, start from an existing [[Task config]], and add a `hpsearch` section:

```yaml
script: dummy.py
output_root: /home/USERNAME/hypertrainer/output

foo:
  learning_rate: 1e-3
  weight_decay: 1e-5

hpsearch:  # Used by HyperTrainer
  n_trials: 3
  type: random_uniform
  params:
    -
      param: foo.weight_decay
      lo: 0.0
      hi: 1.0
    -
      param: foo.learning_rate
      exponent_base: 10   # 10^x
      lo: -5              # 10^-5
      hi: -2              # 10^-2
```

Notes:
* Only random searches are supported, with uniform or exponential ranges (yet).
* When submitting a [[Task config]] with an `hpsearch` in it, one _child task config_ will be generated for each trial. Each child config is submitted as an independent task.
* `n_trials`: the number of random trials to generate.
* `type`: the method for generating a parameter value (only `random_uniform` is supported yet)
* `params`: the list of parameters in the task config that will be replaced by generated values.
* `param`: the path to the parameter. If the parameter is not a the root of the [[Task config]], write its path with `.` as the separator.
* `lo`, `hi`: defines the range in which the parameter value will be sampled. By default, this defines a uniform distribution.
* `exponent_base` (optional): if set, the value `x` sampled uniformly in [`lo`, `hi`] will be exponentiated as such: `exponent_base ** x` .