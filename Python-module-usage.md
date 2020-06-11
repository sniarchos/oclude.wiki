`oclude` can be used as a Python 3 module.

The `oclude` module exports the `device` and `kernel` commands as 2 separate functions:

The `device` command corresponds to the following function:
```python
profile_opencl_device(platform_id=0,
                      device_id=0,
                      verbose=False)
```
`profile_opencl_device` returns a dictionary with the following entries:

- `profiling overhead (time)` (in milliseconds, float)
- `profiling overhead (percentage)` (str)
- `command latency` (in milliseconds, float)
- `device-to-device transfer latency` (in milliseconds, float)
- `device-to-host transfer latency` (in milliseconds, float)
- `host-to-device transfer latency` (in milliseconds, float)
- `device-device bandwidth` (dict with experiments of different bytes transferred)
- `device-host bandwidth` (dict with experiments of different bytes transferred)
- `host-device bandwidth` (dict with experiments of different bytes transferred)

The `kernel` command corresponds to the following function:
```python
profile_opencl_kernel(file,
                      kernel,
                      gsize,
                      lsize,
                      platform_id=0,
                      device_id=0,
                      samples=1,
                      instcounts=False,
                      timeit=False,
                      verbose=False,
                      clear_cache=False,
                      ignore_cache=False,
                      no_cache_warnings=False)
```
`profile_opencl_kernel` returns a dictionary with the following entries:
- `original file` (str)
- `instrumented file` (str or None if `--inst-counts/-i` was not used)
- `kernel` (str)

Additionally, if `--inst-counts/-i` was used:
- `instcounts` (dict with the whole LLVM instruction set as keys and the corresponding counts as values)

Additionally, if `--time-it/-t` was used:
- `timeit` (dict with 3 entries corresponding to the measured time in the `hostcode`, `device` and `transfer`, in milliseconds)