# Inference & Reproduction Guide (`tinnel-jev-27b`)

## Installation

```bash
pip install -r requirements.txt
pip install git+https://github.com/apolinario/decision-index.git@25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d
```

## Download Weights

```bash
hf download tinnel123/tinnel-jev-27b --local-dir tinnel-jev-27b
```

## Option A: Direct Decision Index Engine (`d3_engine:D3Engine`)

```bash
PYTHONPATH=tinnel-jev-27b python -m decision_index run \
    --engine d3_engine:D3Engine \
    --option model=tinnel-jev-27b \
    --option device=cuda:0 \
    --option batch_size=8 \
    --out runs/tinnel-jev-27b \
    --compact

python -m decision_index score --results runs/tinnel-jev-27b/results.jsonl.gz --out runs/tinnel-jev-27b
```

## Option B: Standard HTTP `/v1/systemone` Server (`d3_server.py`)

```bash
python tinnel-jev-27b/d3_server.py \
    --model tinnel-jev-27b \
    --device cuda:0 \
    --batch-size 8 \
    --host 127.0.0.1 \
    --port 8000
```

In a second terminal:

```bash
python -m decision_index run \
    --engine http \
    --option url=http://127.0.0.1:8000/v1/systemone \
    --out runs/tinnel-jev-27b \
    --compact
```

## Package Integrity Verification

All weight shards, readout weights, tokenizer files, and runtime files are indexed in `MODEL_MANIFEST.json`. Verification runs automatically in `fast` mode on load, or explicitly in `full` mode:

```bash
python tinnel-jev-27b/d3_server.py --model tinnel-jev-27b --verify full --port 8000
```
