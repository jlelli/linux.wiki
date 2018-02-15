Comparison w.r.t. RT_GROUP_SCHED

|FEATURE|DEADLINE|RT|
|-|-|-|
|affinity|whole root domain|any|
|RT_SHARE|tasks migrate|runtime migrates|
|subgroups|only leaf groups can contain tasks|no restriction (might cause starvation!)|
|scheduling|EDF at root level/FP between tasks|FP at root level/FP between tasks|
|throttling|only with groups (for now?)|at all levels (including root)|