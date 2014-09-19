Implements a typical job system, written using standard C++11 components.

Features include:
- Simple interfaces to submit, wait for, cancel jobs, etc.
- Easily-configurable worker pool with core affinities and policy flags.
- Full support for job dependency graphs.
- Basic work-stealing algorithm, allowing internal load-balancing between workers.
- External thread assist support: an outside thread can help process jobs while waiting for work to complete. It's shocking how many job systems lack this simple feature.
- Bare-bones but useful profiling display, with a separate timeline for each worker showing utilization over time. Applications can specify a "debug character" for each submitted job, which the timeline uses to show which jobs are occupying which workers and when.

Examples and unit tests exist. I'll upload once they're slightly less poorly written.