Experiments - definition and results

aux/ is a git submodule of https://github.com/Q8020-CFD/q8020-cfd-experiments-aux
(helper scripts, harvesters, plotting, analysis), split out on 2026-10-15 with its
history. After cloning run `git submodule update --init` to populate it.

Large files (qpy circuits, venv tarballs) are stored in Git LFS, and every
download counts against the org's monthly LFS bandwidth. If you don't need them
all, clone without them and then pull only the runs you want:

```
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/Q8020-CFD/q8020-cfd-experiments
cd q8020-cfd-experiments
git lfs pull --include="results/<solver>/<run>/**"
```

For example, `--include="results/fvm_euler_1d_solver/2026-02-26-LuGo/**"`. Files
you skip stay as small pointer files until you pull them.
