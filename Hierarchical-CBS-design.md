Development @https://github.com/jlelli/linux/issues/4

### Comparison w.r.t. RT_GROUP_SCHED

|FEATURE|DEADLINE|RT|
|-|-|-|
|affinity|any, since RT entities can freely migrate/be pinned to any (v)CPU of the group|any|
|RT_SHARE|tasks migrate|runtime migrates|
|hierarchy|only leaf groups can contain tasks; are intermediate nodes RT or DL?|no restriction (might cause starvation!)|
|scheduling|EDF at root level/FP between tasks|FP at root level/FP between tasks|
|throttling|only with groups (need to see how to include root)|at all levels (including root)|
|bandwidth|reserved on each CPU (even if not used, might be reclaimed with GRUB)|used only if tasks are running|