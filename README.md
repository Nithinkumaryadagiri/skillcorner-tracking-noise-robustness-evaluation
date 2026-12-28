# Tracking Noise Robustness and Model Evaluation

> Synthetic-data learning project built to prepare for a JD. Not production, no real user/patient/player data.

Evaluation toolkit: held-out game splits, tracking-noise augmentation, calibration drift by league, and a video-review queue of largest model errors.

## Architecture
```mermaid
flowchart LR
  A[Synthetic data] --> B[Features / retrieval]
  B --> C[Model / agent]
  C --> D[Evaluation harness]
  D --> E[Metrics + monitoring]
```

## Run
`python3 main.py` and `python3 -m unittest -v`

## Metrics and monitoring
Accuracy/calibration or faithfulness/latency tracked per run; drift, error slices and failure cases logged for review. Human approval before any consequential action.

Tech: Python, Evaluation, Robustness, Video Review Queue
