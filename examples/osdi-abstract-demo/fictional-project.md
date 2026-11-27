# Fictional project brief · StageReplay

**This is a teaching example. The system, experiment and numbers below are invented.**

StageReplay is a fictional runtime for batch data pipelines. In the reference runtime for this example, a worker failure restarts the whole job, including completed stages. StageReplay records which completed stage outputs are still available. After a failure, the scheduler reuses those outputs and reruns only stages whose outputs are missing and whose work is needed to finish the job.

The imagined experiment compares StageReplay with whole-job restart in 240 paired runs of three batch workflows: log parsing, thumbnail generation, and catalog aggregation. Each pair uses the same input and injects one worker failure at the same point in the workflow. Recovery time is measured from the injected failure to completed output.

| Fictional measurement | Whole-job restart | StageReplay |
|---|---:|---:|
| Median recovery time across the 240 paired runs | 31.0 s | 18.4 s |
| Finished output agrees with a failure-free reference run | 240/240 | 240/240 |
| Mean throughput in a separate set of failure-free runs | 80 jobs/min | 78 jobs/min |

The core observation to communicate is the shorter recovery time under this failure setup, together with agreement of finished outputs and the measured throughput trade-off. The example supplies no significance test, deployment record, or comparisons with other systems.
