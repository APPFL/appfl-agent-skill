---
name: appfl
description: Help users build, configure, run, and customize APPFL federated learning applications. Use when working with APPFL server/client YAML configuration, choosing or wiring communicators such as gRPC, MPI, or Globus Compute, defining custom trainers, aggregators, metrics, metadata transfer, logging, data readiness reports, or adapting APPFL examples for a user's own model, dataset, or federation.
---

# APPFL

## Workflow

Start from the user's execution setting, then shape the APPFL files around it:

1. Identify the communicator: use gRPC for distributed machines or local/cluster simulation, MPI for one-machine/HPC simulation launched by `mpiexec`, and Globus Compute for server-orchestrated execution on remote endpoints.
2. Identify required user assets: model, dataset loader, loss, metric, trainer, aggregator, scheduler, and any logging or data-readiness output.
3. Edit or create the YAML configs before writing orchestration code. APPFL is OmegaConf/YAML driven, and server configs include the shared `client_configs` sent to all clients.
4. Prefer adapting current APPFL examples in the user's checkout when available, especially `examples/resources/configs`, `examples/grpc`, `examples/mpi`, and `examples/globus_compute`.
5. If changing APPFL APIs or relying on version-sensitive behavior, inspect the installed/local APPFL source first, then verify with official docs if needed.

## References

Load only the reference needed for the user's task:

- `references/configuration.md`: server/client YAML structure, communicator selection, gRPC/MPI/Globus Compute patterns, and run commands.
- `references/custom-trainer.md`: implement and register user-defined trainers.
- `references/custom-aggregator.md`: implement and register user-defined aggregators.
- `references/metrics-logging.md`: define metrics, transfer custom metadata, log values, and enable data readiness reports.

## Source Docs

Official APPFL docs were last checked for this draft on 2026-05-27:

- Communicators: `https://appfl.ai/en/latest/users/communicator.html`
- Trainer: `https://appfl.ai/en/latest/users/trainer.html`
- Aggregator: `https://appfl.ai/en/latest/users/aggregator.html`
- Custom trainers: `https://appfl.ai/en/latest/developer/trainers.html`
- Custom aggregators: `https://appfl.ai/en/latest/developer/algorithms.html`
- Metrics: `https://appfl.ai/en/latest/users/user_metric.html`
- Globus Compute example: `https://appfl.ai/en/latest/tutorials/examples_globus_compute.html`

## Local Source Hints

When a local APPFL checkout exists, inspect these files for the current API before making concrete edits:

- `src/appfl/agent/server.py` and `src/appfl/agent/client.py` for how configs are loaded and merged.
- `src/appfl/algorithm/trainer/base_trainer.py` and `src/appfl/algorithm/aggregator/base_aggregator.py` for required subclass methods.
- `examples/grpc/run_server.py`, `examples/grpc/run_client.py`, `examples/mpi/run_mpi.py`, and `examples/globus_compute/run.py` for launch loops.
- `examples/resources/configs` and `examples/resources/config_gc` for YAML templates.

## Implementation Style

When producing code for users:

- Keep paths in YAML relative to the run directory unless the user needs absolute paths for distributed machines.
- Use `trainer_path`, `aggregator_path`, `metric_path`, `loss_fn_path`, `model_path`, and `dataset_path` for user-defined files outside built-in APPFL modules.
- Preserve metadata as plain dictionaries of JSON/YAML-serializable values when it must cross communicators.
- Keep communicator-specific logic in launch scripts and `comm_configs`; avoid burying it inside trainer or aggregator code.
