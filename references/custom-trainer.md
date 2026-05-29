# Custom Trainers

Use this reference when a user's local training loop does not fit a built-in trainer.

## Required Interface

Subclass `appfl.algorithm.trainer.BaseTrainer`. Implement:

- `train(self, **kwargs)`: perform local training.
- `get_parameters(self)`: return model parameters, or `(parameters, metadata)`.
- `load_parameters(self, params)`: optional override for nonstandard state loading.

Template:

```python
from typing import Any, Dict, OrderedDict, Optional, Tuple, Union

import torch
import torch.nn as nn
from omegaconf import DictConfig
from torch.utils.data import DataLoader, Dataset

from appfl.algorithm.trainer import BaseTrainer


class MyTrainer(BaseTrainer):
    def __init__(
        self,
        model: Optional[nn.Module] = None,
        loss_fn: Optional[nn.Module] = None,
        metric: Optional[Any] = None,
        train_dataset: Optional[Dataset] = None,
        val_dataset: Optional[Dataset] = None,
        train_configs: DictConfig = DictConfig({}),
        logger: Optional[Any] = None,
        client_id: Optional[Any] = None,
        **kwargs,
    ):
        super().__init__(
            model=model,
            loss_fn=loss_fn,
            metric=metric,
            train_dataset=train_dataset,
            val_dataset=val_dataset,
            train_configs=train_configs,
            logger=logger,
            client_id=client_id,
            **kwargs,
        )

    def train(self, **kwargs):
        device = self.train_configs.get("device", "cpu")
        self.model.to(device)
        self.model.train()

        loader = DataLoader(
            self.train_dataset,
            batch_size=self.train_configs.get("train_batch_size", 32),
            shuffle=self.train_configs.get("train_data_shuffle", True),
        )
        optimizer_cls = getattr(torch.optim, self.train_configs.get("optim", "Adam"))
        optimizer = optimizer_cls(
            self.model.parameters(),
            **self.train_configs.get("optim_args", {"lr": 1e-3}),
        )

        total_loss = 0.0
        steps = 0
        for x, y in loader:
            x, y = x.to(device), y.to(device)
            optimizer.zero_grad()
            loss = self.loss_fn(self.model(x), y)
            loss.backward()
            optimizer.step()
            total_loss += float(loss.detach().cpu())
            steps += 1
            if self.train_configs.get("mode", "step") == "step" and steps >= self.train_configs.get("num_local_steps", 100):
                break

        self.last_metrics = {"train_loss": total_loss / max(steps, 1), "num_steps": steps}
        self.model.to("cpu")

    def get_parameters(self) -> Union[Dict, OrderedDict, Tuple[Union[Dict, OrderedDict], Dict]]:
        metadata = getattr(self, "last_metrics", {})
        return self.model.state_dict(), metadata
```

## YAML Registration

For user-defined trainer files, set `trainer_path` and `trainer` under `client_configs.train_configs`:

```yaml
client_configs:
  train_configs:
    trainer_path: "./resources/trainer/my_trainer.py"
    trainer: "MyTrainer"
    mode: "step"
    num_local_steps: 100
    train_batch_size: 64
    my_custom_option: 123
```

APPFL's server side reads `trainer_path` into `trainer_source` before broadcasting shared client config. The client side can instantiate from `trainer_path` or `trainer_source`. Extra values under `train_configs` are available as `self.train_configs.<name>` or `.get("<name>")`.

## Guidance

- Return metadata from `get_parameters` when the server or aggregator needs client-side metrics, timing, client state, or adaptive-training signals.
- Keep metadata scalar/list/dict serializable.
- Move model parameters to CPU before returning if GPU memory or cross-process serialization is an issue.
- Avoid hard-coding private data paths in the trainer; keep dataset loading in `data_configs`.
