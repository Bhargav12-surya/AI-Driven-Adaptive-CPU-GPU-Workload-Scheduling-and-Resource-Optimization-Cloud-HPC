# CPU–GPU workload scheduling

A GPU may execute a task faster and still finish it later if its queue is busy. This collaborative project studies device placement in a workflow with dependencies. It combines learned execution estimates, scheduling choices and a Plotly Dash view of CPU and GPU use.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/readme-media/workflow.png">
  <img src="docs/readme-media/workflow.gif" width="100%" alt="A task is ready at 4 milliseconds. The CPU finishes at 10 ms and the busy GPU finishes at 12 ms.">
</picture>

A worked timeline with invented durations shows how waiting changes the placement decision. [View the still figure](docs/readme-media/workflow.png)

## Follow a task through the scheduler

1. Represent the workflow as a directed acyclic graph. A task becomes eligible once its dependencies have finished.
2. Use the workload features and estimated CPU/GPU runtimes to compare placements. Random forest and gradient boosting are among the models explored in the project.
3. Inspect the resulting schedule. Makespan measures the time until the last task finishes. Scheduling overhead and estimated energy describe different costs.

Energy in this project comes from an estimation model. Comparisons should identify the workload and the assumptions used for device power. The dashboard brings those comparisons together for inspection.

## Reproduce the example in the figure

Suppose a task becomes ready at 4 ms. It needs 6 ms on a CPU that is free at 4 ms, or 3 ms on a GPU that is busy until 9 ms. The simple calculation below assumes zero transfer cost.

~~~python
ready_at = 4
devices = {"CPU": (4, 6), "GPU": (9, 3)}

for device, (free_at, duration) in devices.items():
    start = max(ready_at, free_at)
    print(f"{device}: start {start} ms, finish {start + duration} ms")
~~~

The CPU finishes at **10 ms**. The GPU finishes at **12 ms**, despite its shorter execution time. The figure uses these invented timings to explain queue-aware placement. A benchmark needs the actual graph, device timings, transfer assumptions and scheduling policy.

## What to compare

| Question | What to inspect |
| --- | --- |
| Was a placement feasible? | Every parent finish precedes its child's start. A device cannot execute two exclusive tasks at the same time. |
| Was it faster end to end? | Overall makespan on the same dependency graph, including the stated transfer and scheduling costs. |
| What did it cost? | Device utilization and model-estimated energy under consistent power assumptions. |

This repository is Bhargav Ram's fork of a collaborative academic project. See the fork header and commit history for upstream attribution. [Repository and upstream history](https://github.com/Bhargav12-surya/AI-Driven-Adaptive-CPU-GPU-Workload-Scheduling-and-Resource-Optimization-Cloud-HPC)
