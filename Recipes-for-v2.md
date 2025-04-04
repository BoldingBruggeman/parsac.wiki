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

# Log-normally distributed targets, scale factors

Here chlorophyll is assumed to be log-normally distributed, as specified by the `logscale=True` argument below.
This also requires a `minimum` to be provided. Observations and model values lower than this minimum value will
be set to `minimum` before the model-observation difference is calculated.

```python
job.add_target(
    sim.request_comparison(
        "result.nc",
        "msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb",
        "L4/obs/total_chl.dat",
        obs_file_format=TextFormat.DEPTH_EXPLICIT,
    ),
    estimate_scale_factor=True,
    logscale=True,
    minimum=0.01,
)
```