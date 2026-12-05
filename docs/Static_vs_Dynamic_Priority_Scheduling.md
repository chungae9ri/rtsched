# Static vs. Dynamic Priority Scheduling

[Documentation index](../README.md) · [rtsched scheduler guide](sched.md)

**Static priority scheduling keeps task priorities fixed across jobs. Dynamic
priority scheduling allows a task's effective priority to change between jobs
or during execution according to the policy.** RMS and EDF are examples of
these two models.

| Priority model | How priority is determined | Representative policy |
| --- | --- | --- |
| Static, or fixed task priority | Each task retains its assigned priority across jobs | Rate Monotonic Scheduling (RMS) |
| Dynamic priority | Scheduling priority depends on current job information | Earliest Deadline First (EDF) |

Static priority scheduling is broader than RMS. An application can assign
fixed priorities by importance or another requirement. RMS specifically
assigns higher priority to tasks with shorter periods, so more frequently
released tasks have higher priority regardless of their current job deadlines.
A fixed-priority kernel implements RMS only when its priorities and execution
behavior follow that policy.

Dynamic priority scheduling is broader than EDF. EDF selects the ready job
with the earliest absolute deadline. A job's deadline normally remains fixed,
but the priority ordering between tasks can change as new jobs are released.
An implementation can express this ordering through a deadline-sorted queue
without rewriting numeric task priorities.

Preemption and equal-priority time slicing are separate scheduling choices.
Allowing application-controlled priority changes or priority inheritance does
not, by itself, make a scheduler use EDF. Likewise, the utilization result
below belongs specifically to EDF under stated assumptions; it is not a
guarantee for every dynamic-priority policy.

**Meeting deadlines vs. keeping the CPU busy**

EDF can meet deadlines for some task sets that strict fixed task priorities
cannot schedule successfully. Keeping the CPU busy does not establish that
its work finishes on time.

For timing analysis:

- `C` is a job's worst-case CPU execution time.
- `T` is the task's period between job releases.
- `D` is the relative deadline; the absolute deadline is `release time + D`.
- `U = sum(C_i / T_i)` is the task set's CPU demand as a fraction of capacity.

For independent, preemptible periodic tasks on one CPU, with `D = T` and
scheduling overhead ignored, ideal EDF meets every deadline if and only if
`U <= 1`. RMS has the sufficient utilization bound
`U <= n * (2^(1/n) - 1)`, approaching 69.3% as the number of tasks grows.
Exceeding the RMS bound does not prove failure: some task sets remain
schedulable up to 100% utilization. These are the classical results from
[Liu and Layland](https://www.cs.cmu.edu/~ssaewong/research/liu_layland.pdf).

The EDF utilization test above requires `D = T`. Shorter deadlines require
analysis of demand within deadline intervals; average utilization alone is
insufficient.

**Example: RMS vs. EDF**

Suppose both tasks release their first job at time 0 and each job is due at
the next release:

| Task | Execution time `C` | Period `T` | Relative deadline `D` | CPU demand |
| --- | ---: | ---: | ---: | ---: |
| A | 2 ms | 4 ms | 4 ms | 50% |
| B | 3 ms | 6 ms | 6 ms | 50% |

Total demand is 100%. Every 12 ms, A needs 6 ms for three jobs and B needs
6 ms for two jobs. Exactly enough capacity exists, but the ordering matters.

With **A permanently higher priority**, as RMS assigns:

```text
0     1     2     3     4     5     6     7 ms
|----A1-----|----B1-----|----A2-----|--B1-|
                                    ^     ^
                                    |     B1 completes (1 ms late)
                                    B1 deadline
```

A1 and A2 denote A's first and second jobs, due at 4 ms and 8 ms.
The two B1 spans belong to B's first job; A2 preempts it at 4 ms.

The CPU stays busy, but B misses its deadline. With **B permanently higher
priority**, B executes from 0–3 ms and A from 3–5 ms, so A misses its deadline
at 4 ms. Neither fixed ordering succeeds.

With **EDF**, the complete first 12 ms can be scheduled as follows:

```text
0     1     2     3     4     5     6     7     8     9     10    11    12 ms
|----A1-----|-------B1--------|----A2-----|--B2-|----A3-----|----B2-----|
```

A1, A2, and A3 are A's first three jobs, due at 4, 8, and 12 ms.
B1 and B2 are B's first two jobs, due at 6 and 12 ms; both B2 spans
belong to the same job.

At 4 ms, EDF lets B continue because its deadline at 6 ms precedes the new A
job's deadline at 8 ms. At 8 ms, A and B have equal deadlines; the timeline uses
A as the tie-break choice. All jobs finish on time, and the workload repeats
at 12 ms with no unfinished jobs.

Both fixed orderings and EDF can keep the CPU busy for the entire 12 ms.
EDF is the one that completes every job by its deadline in this example.
A CPU usage meter alone would not reveal that difference.

This example compares EDF with strict fixed task orderings. It does not
evaluate equal-priority time slicing or application-controlled priority
changes, so it does not establish that every FreeRTOS or Zephyr configuration
fails for this workload.

**Where rtsched, FreeRTOS, and Zephyr fit**

| Scheduler | Selection rule | Priority model |
| --- | --- | --- |
| RMS | Shorter task period first | Static task priorities |
| rtsched RT | Earliest active absolute job deadline | EDF-style dynamic priorities |
| FreeRTOS, default policy | Highest assigned task priority, with round-robin time slicing among equals | Fixed-priority preemptive scheduling |
| Zephyr, standard policy | Static thread priority, subject to cooperative/preemptive behavior | Primarily fixed priorities |
| Zephyr with `CONFIG_SCHED_DEADLINE` | Static priority first, then earliest deadline among equal static priorities | EDF ordering within each static priority level |

FreeRTOS allows application-controlled priority changes and temporary priority
inheritance boosts, while retaining its standard fixed-priority scheduling
policy. Applications can implement RMS by assigning priorities according to
period. See the [FreeRTOS scheduling documentation](https://education.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/04-Task-scheduling)
and [kernel book](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md).

Zephyr's deadline option preserves static-priority precedence: a thread with
a later deadline can still outrank an earlier-deadline thread if its static
priority is higher. Giving the relevant preemptible threads equal static
priority and maintaining their deadlines provides EDF ordering within that
group. See the [Zephyr scheduling documentation](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html#scheduling-algorithm).

rtsched's native EDF-style ordering is an architectural distinction for
deadline-driven workloads. The timelines above describe ideal scheduling,
rather than measured board behavior. Implementation validation and a fair
board-level comparison remain recorded in [to-do.md](to-do.md).
