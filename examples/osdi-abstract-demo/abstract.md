# StageReplay · Abstract

**Fictional teaching example. The system, experiment, and measurements are invented.**

When a worker failure triggers a whole-job restart, a batch data pipeline repeats work from stages that already completed. StageReplay tracks which stage outputs remain available. After a failure, its scheduler reuses those outputs and reruns only the stages that the job still needs and whose outputs are missing. We compared StageReplay with whole-job restart in 240 paired runs across three batch workflows, using the same input and failure point within each pair. Median recovery time from failure to completed output was 18.4 s with StageReplay and 31.0 s with whole-job restart. Both runtimes matched the failure-free reference outputs in all 240 pairs. In separate failure-free runs, mean throughput was 78 jobs/min with StageReplay and 80 jobs/min with whole-job restart.
