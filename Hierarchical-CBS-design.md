Development @https://github.com/jlelli/linux/issues/4

### Comparison w.r.t. RT_GROUP_SCHED

|FEATURE|DEADLINE|RT|
|-|-|-|
|affinity|whole root domain|any|
|RT_SHARE|tasks migrate|runtime migrates|
|subgroups|only leaf groups can contain tasks|no restriction (might cause starvation!)|
|scheduling|EDF at root level/FP between tasks|FP at root level/FP between tasks|
|throttling|only with groups (for now?)|at all levels (including root)|
|bandwidth|reserved on each CPU (even if not used, might be reclaimed with GRUB)|used only if tasks are running|