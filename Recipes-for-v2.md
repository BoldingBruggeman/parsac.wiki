# Calibrating all parameters of a FABM instances

This specifies a log-normal or normal prior distribution for each parameter instead of a fixed minimum and maximum (an implicit uniform prior)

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

Here chlorophyll (or more precisely: the model-observation difference in chlorophyll) is assumed to be log-normally distributed, as specified by the `logscale=True` argument below.
This also requires a positive `minimum` to be provided, which values will be clipped to: observations and model values lower than the minimum value will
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

# Synchonizing parameter values

Here a single value for each phytoplankton parameter is applied to four different phytoplankton types:

```python
def add_parameter(name, *args, **kwargs):
    ref = job.add_parameter(name, *args, **kwargs)
    for phyto in ["P1", "P2", "P3"]:
        p = sim.get_parameter("fabm.yaml", f"instances/{phyto}/parameters/{name}")
        p.infer(lambda x: x, ref)
add_parameter("mu", minimum=0.01, maximum=2.0, logscale=True)
add_parameter("K", minimum=0.0, maximum=5.0)
```

# Simultaneously calibrating multiple GOTM setups

Here, four GOTM simulations are set up (subdirectories `A`, `B`, `C`, `D`).
A single parameter in `gotm.yaml` is then selected flor calibration.
The `get_shared_parameter` links this parameter to the first GOTM setup (`A`)
and then configures the other three setups (`B`, `C`, `D`) to use the
parameter value from `A` through the calibration.

```python
sim_a = parsac.job.gotm.Simulation("./A", executable="./gotm.exe")
sim_b = parsac.job.gotm.Simulation("./B", executable="./gotm.exe")
sim_c = parsac.job.gotm.Simulation("./C", executable="./gotm.exe")
sim_d = parsac.job.gotm.Simulation("./D", executable="./gotm.exe")

def get_shared_parameter(fn, pn):
    p = sim_a.get_parameter(fn, pn)
    sim_b.get_parameter(fn, pn).infer(lambda x: x, p)
    sim_c.get_parameter(fn, pn).infer(lambda x: x, p)
    sim_d.get_parameter(fn, pn).infer(lambda x: x, p)
    return p

job.add_parameter(
    get_shared_parameter("gotm.yaml", "turbulence/turb_param/k_min"),
    1.0e-7,
    1.0e-5,
    logscale=True,
)
```
