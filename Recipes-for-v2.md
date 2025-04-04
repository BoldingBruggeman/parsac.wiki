# Calibrating all parameters of a FABM instances

This specifies a log-normal or normal prior distribution for each parameter, instead of a fixed minimum and maximum (an implicit uniform prior)

```python
fy = parsac.util.YAMLFile("fabm.yaml")
for k, v in fy["instances/msi_ergom1/parameters"].items():
    if isinstance(v, float):
        if v > 0:
            dist = scipy.stats.lognorm(scale=v, s=0.1)
        else:
            dist = scipy.stats.norm(loc=v, scale=0.1)
        job.add_parameter(
            sim.get_parameter("fabm.yaml", f"instances/msi_ergom1/parameters/{k}"),
            dist,
        )
```