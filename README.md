# tinnel-jev-27b

**tinnel-jev-27b** is a 27B single-forward-pass System One decision model (`d3-code-readout-v1`) built on a Qwen3.5-27B backbone with an FP32 255-slot code readout head and non-causal full attention.

- **Hugging Face Model (pinned)**: [`tinnel123/tinnel-jev-27b` @ `09bd19a867`](https://huggingface.co/tinnel123/tinnel-jev-27b/tree/09bd19a8672653cfd90937973c5d70a5987d0479)
- **Hugging Face Results (pinned)**: [`tinnel123/tinnel-jev-27b-results` @ `0a959ebdf2`](https://huggingface.co/datasets/tinnel123/tinnel-jev-27b-results/tree/0a959ebdf2c321e1a7e546abd6241ea27b7ab6a2/runs/tinnel-jev-27b)

## Decision Index 0.3 (Text Public Suite)

Evaluated across all **140,178 / 140,178** scoreable requests (312,320 questions, 37 index benchmarks across 5 areas, `complete: true`, 0 errors) using the official [Decision Index kit](https://github.com/apolinario/decision-index/commit/25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d):

| Metric | Score |
|---|---:|
| **Decision Index (Balanced Skill)** | **73.79** |
| Balanced Raw | 80.21 |
| Breadth Skill | 73.32 |
| Completed Requests | 140,178 / 140,178 (`complete: true`) |

### Area Breakdown

| Area | Benchmarks | Skill | Raw |
|---|---:|---:|---:|
| Knowledge & Reasoning (`knowledge`) | 11 | **65.32** | 71.66 |
| Language Understanding (`language`) | 9 | **77.89** | 84.36 |
| Retrieval & Classification (`retrieval`) | 6 | **72.42** | 79.24 |
| Tools & Automation (`tools`) | 5 | **88.71** | 90.12 |
| Arts & Human Taste (`arts`) | 6 | **60.56** | 75.38 |

## Quickstart

### 1. Install Dependencies & Download Weights

```bash
pip install -r requirements.txt
pip install git+https://github.com/apolinario/decision-index.git@25c6ec7b6b5f44a216c63c3a700de3a9c6d6699d
hf download tinnel123/tinnel-jev-27b --revision 09bd19a8672653cfd90937973c5d70a5987d0479 --local-dir tinnel-jev-27b
```

### 2. Run Official Decision Index Evaluation (In-Process Engine)

```bash
PYTHONPATH=tinnel-jev-27b python -m decision_index run \
    --engine d3_engine:D3Engine \
    --option model=tinnel-jev-27b \
    --option device=cuda:0 \
    --option batch_size=8 \
    --out runs/tinnel-jev-27b \
    --compact
```

### 3. Serve `/v1/systemone` over HTTP

```bash
python tinnel-jev-27b/d3_server.py --model tinnel-jev-27b --device cuda:0 --port 8000
```

```bash
python -m decision_index run \
    --engine http \
    --option url=http://127.0.0.1:8000/v1/systemone \
    --out runs/tinnel-jev-27b \
    --compact
```

## License

Apache-2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).
