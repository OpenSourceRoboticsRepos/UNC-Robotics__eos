# CLAUDE.md

## What this is

EOS (Experiment Orchestration System) is a Python framework and runtime for laboratory automation, with a
TypeScript web UI. Paper: "The Experiment Orchestration System (EOS): Comprehensive Foundation for Laboratory
Automation", ICRA 2025, DOI 10.1109/ICRA55743.2025.11128578. This checkout is release 0.31.0 (2026-10), much newer
than the paper; the release closest to the final paper is 0.7.2 (commit 356a423, 2025-02).

## Architecture

- `eos/orchestration/` central orchestrator and its services; `eos/web_api/` REST API (Litestar), port 8070.
- `eos/campaigns/`, `eos/protocols/`, `eos/tasks/` the campaign, protocol run and task executors.
- `eos/scheduling/` greedy, heuristic and CP-SAT schedulers, plus an offline simulation (`eos sim`).
- `eos/devices/` devices as persistent Ray actors; tasks are short Ray calls.
- `eos/configuration/` package loading and load-time validation.
- `eos/optimization/` Bayesian optimizer (BoFire) and Beacon, which mixes it with a paid language model.
- `eos/database/` PostgreSQL (SQLite in tests) and S3-compatible file storage.
- `user/example/` example package: two multiplication tasks and a score.
- In 0.7.2 "protocols" were called "experiments", and "resources" were "containers".
- The color mixing laboratory of the paper is in another repository, `UNC-Robotics/eos-examples`.

## Commands (without Docker)

`uv sync --all-groups`, then `eos setup`, `eos services up`, `eos start`; tests with `pytest`; lint with `ruff check`.

## Docker replication

`docker/Dockerfile.demo` puts PostgreSQL, SeaweedFS (S3), headless Chromium and EOS 0.31.0 in one image, so neither docker compose
nor the Docker socket is needed. The stage `paper` adds EOS 0.7.2, the release closest to the paper.

```bash
docker build -f docker/Dockerfile.demo -t eos-demo .
docker run --rm --cpus=2 --memory=16g --shm-size=2g eos-demo            # tests, inserted mistakes, small campaign (about 2 min)
docker run --rm --cpus=2 --memory=16g --shm-size=2g eos-demo color 60   # color mixing without a language model
docker build -f docker/Dockerfile.demo --target paper -t eos-demo:paper .
docker run --rm --cpus=2 --shm-size=2g eos-demo:paper paper             # Table I, 450 experiments, about 3 h on a CPU
```

Notes:

- GPU for the color modes: add `--gpus all -e NVIDIA_DRIVER_CAPABILITIES=all -e SIM_GPU=1` (page as shipped, default quality). On the CPU,
  `docker/demo/sim_page.py` changes the page at run time to save work, at "very low" quality; the fluid then runs at 0.3 to 0.5 of real time.
- Every criterion is printed with its limit; the exit code only covers the working parts (`-e STRICT=1` for all).
- `paper` mode: 450/450 experiments and 3600/3600 tasks, but the Table I losses were matched for the first target only.
- `docker/demo/validation.py`: 17 inserted mistakes, 15 found by 0.31.0. `paper_validation.py`: the same idea for 0.7.2 (14 of 14).
- The passwords in `docker/demo/services.bash` are dummies that exist only inside the container.
- `--memory` was not tested with the long runs; Ray stops workers when the memory it sees is full.
