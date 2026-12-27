# pinnster

Basic library for Physics-Informed Neural Networks (PINNs) in JAX

## Install

```bash
uv add "pinnster @ git+https://github.com/aljhn/pinnster.git"
```

For GPU support:


```bash
uv add "jax[cuda13]"
```

## Development

### Setup

First clone the repo. Then set up venv:

**CPU:**

```bash
uv sync
```

**GPU:**

```bash
uv sync --group gpu
```

Add ```--upgrade ``` to update dependencies.

### Useful Commands

```bash
uv run ruff format
uv run ruff check --fix
```
