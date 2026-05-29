# Metrics, Metadata, And Logging

Use this reference when users ask how to define custom metrics, transfer client metrics to the server, or log experiment output.

## Evaluation Metrics

APPFL validation metrics are plain functions loaded from a Python file. The function should accept NumPy arrays for true labels and predictions and return a scalar.

```python
import numpy as np


def accuracy(y_true: np.ndarray, y_pred: np.ndarray) -> float:
    if len(y_pred.shape) == 1:
        pred = np.round(y_pred)
    else:
        pred = y_pred.argmax(axis=1)
    return float(100.0 * np.sum(pred == y_true) / len(y_true))
```

Register the metric in the shared client training config:

```yaml
client_configs:
  train_configs:
    do_validation: true
    do_pre_validation: true
    metric_path: "./resources/metric/acc.py"
    metric_name: "accuracy"
```

The server reads `metric_path` into `metric_source` before broadcasting shared config. Clients can load from `metric_path` in simulations or from `metric_source` in distributed runs.

## Passing Custom Metrics To The Server

APPFL already propagates trainer metadata when `trainer.get_parameters()` returns a tuple:

```python
def get_parameters(self):
    metadata = {
        "train_loss": self.last_train_loss,
        "local_examples": len(self.train_dataset),
        "elapsed_sec": self.last_elapsed_sec,
    }
    return self.model.state_dict(), metadata
```

The standard gRPC/MPI loops split `(local_model, metadata)` and send metadata via `update_global_model(local_model, **metadata)`. The server receives those values as `**kwargs` in `ServerAgent.global_update`, scheduler, and aggregator paths.

For Globus Compute, the server receives `client_metadata` from `recv_result_from_one_client()` and passes it into `server_agent.global_update(client_endpoint_id, client_model, **client_metadata)`.

## Returning Metadata To Clients

Aggregators or schedulers can return `(global_model, metadata)`. The client loop receives metadata from `update_global_model`; common uses include:

```python
if "local_steps" in metadata:
    client_agent.trainer.train_configs.num_local_steps = metadata["local_steps"]
```

Keep metadata keys stable and document them near the trainer/aggregator implementation.

## Logging

Set file logging in YAML:

```yaml
server_configs:
  logging_output_dirname: "./output"
  logging_output_filename: "result"

client_configs:
  train_configs:
    logging_output_dirname: "./output"
    logging_output_filename: "result"
```

Inside custom code, prefer the provided `logger`:

```python
if self.logger is not None:
    self.logger.info(f"train_loss={self.last_train_loss:.4f}")
```

APPFL client agents can initialize Weights & Biases when `wandb_configs.enable_wandb` is true. Keep W&B config in YAML rather than trainer code when possible:

```yaml
wandb_configs:
  enable_wandb: true
  entity: "<entity>"
  project: "<project>"
  exp_name: "appfl"
```

## Data Readiness Metrics

Use APPFL data readiness configs when the user wants pre-training dataset reports or custom readiness checks. Built-in reports can be enabled with:

```yaml
client_configs:
  data_readiness_configs:
    generate_dr_report: true
    output_dirname: "./output"
    output_filename: "data_readiness_report"
    dr_metrics:
      class_imbalance: true
      sample_size: true
      plot:
        class_distribution_plot: true
```

For custom readiness metrics/remedies, define a CADRE module that subclasses `BaseCADREModule` and register it under `cadremodule_configs`.
