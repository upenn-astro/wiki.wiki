# Trillium Usage Guidelines

A short guide to making sure your jobs on Trillium run as fast as they should. Following these steps should make filtering, QE, RDN0, needlet coadds, and anything else SHT-heavy substantially faster (in some cases ~20x).

## 1. Submit jobs with `mbatch` / `wmpi`

We use [`[simonsobs/mbatch](https://github.com/simonsobs/mbatch)`](https://github.com/simonsobs/mbatch) to handle SLURM submissions. It's worth skimming the [[README](https://github.com/simonsobs/mbatch/blob/main/README.rst)](https://github.com/simonsobs/mbatch/blob/main/README.rst) once, but the short version:

- **`mbatch`** is a pipeline tool: you describe a multi-stage pipeline in a YAML file (with dependencies between stages), and it composes the right `sbatch` scripts for whatever cluster you're on, submits them with the right dependencies, and logs git/package versions so it can decide which stages are safe to re-use.
- **`wmpi`** is a thin wrapper that ships with `mbatch` for one-off hybrid OpenMP+MPI jobs that aren't part of a pipeline. This is what you'll use most of the time for interactive-style runs.

Both auto-detect the cluster and pick the right SLURM template, so you don't have to hand-write `sbatch` headers.

### `wmpi` example

This is how I submit a typical MPI job:

```bash
wmpi 8 "python -u opt_filt.py" -t 24 -w "04:00:00" -e "source ~/.uv/cosmompi/bin/activate"
```

Breaking that down:

- `8` is the number of MPI processes (the positional `N` argument)
- `"python -u opt_filt.py"` is the command each MPI process runs
- `-t 24` for 24 OpenMP threads per process (so 8 × 24 = 192, i.e. one full Trillium node)
- `-w "04:00:00"` means 4-hour walltime
- `-e "source ~/.uv/cosmompi/bin/activate"` → populates `!EXTRA` in the SLURM template; use this to activate your venv (or do any other per-job setup) before the command runs

Adjust process count, threads, walltime, and venv path to your job. Other useful `wmpi` flags worth knowing about: `-d` (job dependencies), `-o` (output dir), `-n` (job name), `--dry-run` (print the sbatch script without submitting). Run `wmpi -h` for the full list.

I find 24 OpenMP threads to be the sweet spot for SHTs.

## 2. Use the shared Trillium site config

There is a working `mbatch` site config for Trillium here:

[`[simonsobs/mbatch — trillium.yml](https://github.com/simonsobs/mbatch/blob/main/mbatch/data/sites/trillium.yml)`](https://github.com/simonsobs/mbatch/blob/main/mbatch/data/sites/trillium.yml)

A few important points:

- **Do not compile your own `mpi4py`** (or other MPI-related Python packages). Use the modules listed in the site config (`StdEnv/2023`, `cfitsio`, `gsl`, `openmpi/4.1.5`, `mpi4py/4.0.0`, `python/3.12`).
- The site config also handles MPI binding for Trillium's topology (L3 cache → NUMA region → socket, depending on threads-per-rank), which you'd otherwise have to figure out yourself.
- **Leave the `OMP_PLACES=cores` and `OMP_PROC_BIND=true` lines commented out.** This is the big one. As the comment in the file warns, enabling them pins Python's OpenMP master thread to a single CPU, ducc's pthreads inherit that pinning, and you end up **~10x slower**. If you've copied this config and uncommented those for "performance," undo that.

Use `-e` to activate your venv on top of the modules the site config loads (as in the `wmpi` example above).

## 3. Compile `ducc0` from source with optimizations

The pip wheel for `ducc0` is not built with the right flags for Trillium's hardware. Compiling from source with native optimizations makes SHTs **2–3x faster**, which propagates everywhere — filtering, QE, RDN0, needlet coadds, etc.

Run this once in your environment:

```bash
CFLAGS="-O3 -march=native -ffast-math" CXXFLAGS="-O3 -march=native -ffast-math" \
    uv pip install --no-binary=ducc0 --force-reinstall ducc0 --no-cache
```

If you're using plain `pip` instead of `uv`, just drop the `uv`:

```bash
CFLAGS="-O3 -march=native -ffast-math" CXXFLAGS="-O3 -march=native -ffast-math" \
    pip install --no-binary=ducc0 --force-reinstall ducc0 --no-cache
```

## 4. Verify your `ducc0` build with `openmp-benchmark`

After compiling, sanity-check the SHT throughput against [`[msyriac/openmp-benchmark](https://github.com/msyriac/openmp-benchmark)`](https://github.com/msyriac/openmp-benchmark):

```bash
git clone https://github.com/msyriac/openmp-benchmark.git
cd openmp-benchmark/examples
# On a debug node
openmp-benchmark sht.py --min-threads 8 --max-threads 48 --step-threads 8 --repeat 5 --output $SCRATCH/
```

The `sht.py` script uses `lmax=5400`, which is typical of the lensing 2-arcmin runs we care about, so the number you get out is directly relevant. With a correctly compiled `ducc0` you should be hitting **2–3 SHTs per second**. If you're below that, something is wrong with the install — re-check the compile flags and that the wheel didn't get pulled from PyPI.

It's worth running similar benchmarks inside an actual `wmpi`-submitted job too (with the same threads-per-process you'll use in production), not just on a login node; that way you're measuring what your real jobs will see.
