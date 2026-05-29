# APPFL Configuration

Use this reference when creating or editing APPFL YAML files, launch scripts, or communicator settings.

## Config Shape

APPFL loads YAML with OmegaConf. A typical gRPC/MPI server config contains shared client settings and server settings:

```yaml
client_configs:
  train_configs:
    trainer: "VanillaTrainer"
    mode: "step"
    num_local_steps: 100
    optim: "Adam"
    optim_args:
      lr: 0.001
    loss_fn_path: "./resources/loss/celoss.py"
    loss_fn_name: "CELoss"
    do_validation: true
    do_pre_validation: true
    metric_path: "./resources/metric/acc.py"
    metric_name: "accuracy"
    train_batch_size: 64
    val_batch_size: 64
    train_data_shuffle: true
    val_data_shuffle: false

  model_configs:
    model_path: "./resources/model/cnn.py"
    model_name: "CNN"
    model_kwargs:
      num_channel: 1
      num_classes: 10
      num_pixel: 28

  comm_configs:
    compressor_configs:
      enable_compression: false

server_configs:
  num_clients: 2
  scheduler: "SyncScheduler"
  scheduler_kwargs:
    same_init_model: true
  aggregator: "FedAvgAggregator"
  aggregator_kwargs:
    client_weights_mode: "equal"
  device: "cpu"
  num_global_epochs: 10
  logging_output_dirname: "./output"
  logging_output_filename: "result"
```

Each gRPC/MPI client also has a client-specific config:

```yaml
client_id: "Client1"
train_configs:
  device: "cpu"
  logging_output_dirname: "./output"
  logging_output_filename: "result"
data_configs:
  dataset_path: "./resources/dataset/my_dataset.py"
  dataset_name: "get_dataset"
  dataset_kwargs:
    client_id: 0
comm_configs:
  grpc_configs:
    server_uri: "localhost:50051"
    max_message_size: 1048576
    use_ssl: false
```

## Communicator Selection

Use gRPC when clients connect to a long-running server process. Put `grpc_configs` under `server_configs.comm_configs` and under each client's `comm_configs`:

```yaml
server_configs:
  comm_configs:
    grpc_configs:
      server_uri: "localhost:50051"
      max_message_size: 1048576
      use_ssl: false
```

For authenticated gRPC, include SSL/authenticator fields in `grpc_configs`, such as `server_certificate_key`, `server_certificate`, `ca_certificate`, `use_authenticator`, `authenticator`, and `authenticator_args`.

Use MPI when one `mpiexec` launch creates rank 0 as the server and ranks 1..N as clients. The run script usually sets `server_configs.num_clients = size - 1`, adjusts each rank's `client_id`, and uses:

```python
from mpi4py import MPI
from appfl.comm.mpi import MPIClientCommunicator, MPIServerCommunicator
```

Use Globus Compute when the server dispatches tasks to remote endpoints. The server loads a normal server config plus a separate clients file:

```yaml
clients:
  - endpoint_id: "<globus-compute-endpoint-id>"
    client_id: "Client1"
    train_configs:
      device: "cpu"
      logging_output_dirname: "./output"
      logging_output_filename: "result"
    data_configs:
      dataset_path: "./resources/dataset/my_dataset.py"
      dataset_name: "get_dataset"
      dataset_kwargs:
        client_id: 0
```

For Globus Compute, keep in mind:

- The client config file lives on the server and contains endpoint IDs.
- The dataset loader code path must be available to the endpoint task environment.
- The endpoint working directory may differ from a local shell run.
- Configure `client_configs.comm_configs.s3_configs` only when model transfer needs S3.

## Launch Patterns

gRPC:

```bash
python examples/grpc/run_server.py --config ./resources/configs/mnist/server_fedavg.yaml
python examples/grpc/run_client.py --config ./resources/configs/mnist/client_1.yaml
python examples/grpc/run_client.py --config ./resources/configs/mnist/client_2.yaml
```

MPI:

```bash
mpiexec -n 3 python examples/mpi/run_mpi.py \
  --server_config ./resources/configs/mnist/server_fedavg.yaml \
  --client_config ./resources/configs/mnist/client_1.yaml
```

Globus Compute:

```bash
python examples/globus_compute/run.py \
  --server_config ./resources/config_gc/mnist/server_fedavg.yaml \
  --client_config ./resources/config_gc/mnist/clients.yaml
```

## Common Checks

- Ensure `server_configs.num_clients` matches the number of clients/endpoints.
- Ensure file paths are valid from the process that loads them. Server-side shared assets are read by `ServerAgent` and sent as source where supported; client-specific dataset loaders are read by each client/endpoint.
- Use `aggregator_kwargs` and `scheduler_kwargs` for algorithm-specific options.
- Keep large model transfer constraints in mind for Globus Compute; use S3 or ProxyStore patterns from APPFL examples when needed.
