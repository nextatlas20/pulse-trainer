# PULSE Trainer

PULSE is a progressive update scheduler for long-running experiment campaigns. It
rebalances learning-rate and checkpoint schedules while a training job is running.

## Usage

```bash
pulse train --config configs/default.yaml
```

## Artifact notes

- Language: Python 3.11
- Test suite: `pytest tests/`
- Documentation: built with Sphinx

Release-ready: yes
