# Custom Aggregators

Use this reference when the server needs aggregation behavior beyond APPFL's built-in aggregators.

## Required Interface

Subclass `appfl.algorithm.aggregator.BaseAggregator`. Implement:

- `aggregate(self, *args, **kwargs)`: update and return the global model, or `(global_model, metadata)`.
- `get_parameters(self, **kwargs)`: return current global model parameters, or `(global_model, metadata)`.

Template for a simple weighted average with `SyncScheduler`:

```python
from collections import OrderedDict
from typing import Any, Dict, Optional, Tuple, Union

import torch
from omegaconf import DictConfig

from appfl.algorithm.aggregator import BaseAggregator


class MyWeightedAggregator(BaseAggregator):
    def __init__(
        self,
        aggregator_configs: DictConfig = DictConfig({}),
        logger: Optional[Any] = None,
        model: Optional[torch.nn.Module] = None,
    ):
        self.aggregator_configs = aggregator_configs
        self.logger = logger
        self.model = model
        self.global_state = None
        if model is not None:
            self.global_state = OrderedDict(
                (name, tensor.detach().cpu().clone())
                for name, tensor in model.state_dict().items()
            )

    def aggregate(self, client_models, **kwargs) -> Union[Dict, OrderedDict, Tuple[Union[Dict, OrderedDict], Dict]]:
        if isinstance(client_models, dict) and all(hasattr(v, "keys") for v in client_models.values()):
            items = list(client_models.items())
        else:
            items = [("client", client_models)]

        weights = []
        for client_id, _ in items:
            if hasattr(self, "client_sample_size") and client_id in self.client_sample_size:
                weights.append(float(self.client_sample_size[client_id]))
            else:
                weights.append(1.0)
        denom = sum(weights) or 1.0

        new_state = OrderedDict()
        for name in items[0][1].keys():
            new_state[name] = sum(
                state[name].detach().cpu() * (w / denom)
                for (_, state), w in zip(items, weights)
            )
        self.global_state = new_state
        return self.global_state, {"aggregated_clients": len(items)}

    def get_parameters(self, **kwargs) -> Union[Dict, OrderedDict, Tuple[Union[Dict, OrderedDict], Dict]]:
        if self.global_state is None:
            raise ValueError(
                "No initial global state is available. In the current APPFL ServerAgent, "
                "aggregator_path classes are instantiated with aggregator_configs and logger; "
                "verify whether your checkout passes model before requiring it."
            )
        return self.global_state
```

Check the active scheduler before finalizing the `aggregate` signature:

- `SyncScheduler` passes `aggregate(local_models, **aggregation_kwargs)`, where `local_models` maps `client_id` to model state.
- `AsyncScheduler` passes `aggregate(client_id, local_model, **kwargs)`.
- `FedCompass`-style scheduling may pass staleness or scheduling metadata.

## YAML Registration

For user-defined aggregator files, set `aggregator_path`, `aggregator`, and `aggregator_kwargs` under `server_configs`:

```yaml
server_configs:
  scheduler: "SyncScheduler"
  scheduler_kwargs:
    same_init_model: true
  aggregator_path: "./resources/aggregator/my_weighted_aggregator.py"
  aggregator: "MyWeightedAggregator"
  aggregator_kwargs:
    my_custom_option: 123
```

In the local APPFL checkout used to draft this skill, `aggregator_path` classes are instantiated with `aggregator_configs` and `logger`; built-in aggregators receive the loaded `model` through APPFL's built-in aggregator factory. Before requiring `model` in a user-defined aggregator constructor, inspect `src/appfl/agent/server.py` in the user's APPFL version.

Use `self.aggregator_configs.<name>` or `.get("<name>")` for custom YAML fields.

## Guidance

- Use `set_client_sample_size` support from `BaseAggregator` when sample-size weighted aggregation is needed.
- Return `(global_model, metadata)` when clients need scheduler hints such as `local_steps`, current round, or server-side metrics.
- Preserve state as an `OrderedDict`/`dict` shaped like `model.state_dict()` unless the trainer explicitly expects another format.
- Keep aggregation CPU-friendly unless the server config intentionally selects a GPU device.
