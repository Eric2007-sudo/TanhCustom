# TanhCustom

Ascend C custom Tanh operator for CANN 9.0.0 with Float16 input/output support.

The operator implements:

`tanh(x) = (exp(x) - exp(-x)) / (exp(x) + exp(-x))`

## Build

```bash
source /usr/local/Ascend/cann-9.0.0/set_env.sh
bash build.sh
```

The project targets `ascend910b`. It has been built successfully and validated with the supplied AclNN invocation test (`test pass`).