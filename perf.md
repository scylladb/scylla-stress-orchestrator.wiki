# Perf
Scylla Stress Orchestrator has build in support for running Linux perf and generating
flamegraphs.

## Installing perf and dependencies

To install perf on the machines you want to profile, add the following snippit.
```python3
from scyllaso.perf import Perf

...

perf = Perf(ip_list, user, ssh_options)
perf.install()
```
This will automatically install Linux Perf, Scylla debug information and the flamegraph tool.

## Profiling a specific CPU
To see what is happening on CPU 7, add the following snippit:
```python3
perf.flamegraph_cpu(7, directory)
```
This will run 'perf record -C <cpu>' and will generate a flamegraph and download it to the 
provided directory.

## Recording 
To run 'perf record' on the remote system, run the following command:
```python3
perf.record("-e cache-misses")
perf.collect(flamegraph, directory)
```
Perf.record will record the event 'cache-misses'. And the collect
will generate the flamegraph and download it to the provided directory.

## Get a listing of available events

To show the available events, run the following:
```python3
perf.list()
```
This will run 'perf list -v' on the remote machine to get a full listing of events.
