# Distributed Load & Latency Benchmarking Tool

A production-grade, async HTTP load benchmarking tool for microservices. Sweeps concurrency levels, computes full latency distributions (p50/p75/p90/p95/p99/p99.9), tracks error and timeout rates, detects resource saturation thresholds, and exports structured artifacts for regression tracking.

---

## Why this exists

Microservices degrade non-linearly under load: tail latencies spike, request queues build up, and error rates creep past SLOs — often before anyone notices. This tool makes that behaviour **visible, repeatable, and quantified**:

- Run the same benchmark before and after a deploy to catch regressions
- Find the concurrency level where your service starts to saturate
- Export CSV/JSON artifacts for charting or CI integration

---

## Features

| Feature | Details |
|---|---|
| **Concurrency sweep** | Configurable list of concurrency levels, each with independent warmup + active phases |
| **Full latency distributions** | p50, p75, p90, p95, p99, p99.9 — computed with linear interpolation |
| **Throughput metrics** | RPS, success rate, error rate, timeout rate |
| **Saturation detection** | Flags the first concurrency level where p99 latency, error rate, or timeout rate crosses a configurable SLO threshold |
| **Multi-target with weighted traffic** | Distribute load across multiple endpoints with explicit weights (e.g. 70/30 split) |
| **Custom headers & request bodies** | Per-target configuration |
| **Async engine** | Built on `httpx` + `asyncio` — handles high concurrency without thread overhead |
| **Structured outputs** | Console table (rich), `summary.csv`, per-run `runs/run_c*.json`, `saturation_report.txt` |
| **Input validation** | Config and targets are validated before the benchmark starts |
| **Test suite** | Unit tests covering metrics, saturation, config, targets, and reporters |

---

## Project structure

```
distributed-load-bench/
├── bench/
│   ├── __init__.py      # Package metadata
│   ├── cli.py           # CLI entry point (bench run ...)
│   ├── config.py        # YAML config loading + validation
│   ├── engine.py        # Async load generation engine
│   ├── metrics.py       # Percentile computation + LatencyStats
│   ├── reporters.py     # Console table, CSV, JSON, saturation report
│   ├── saturation.py    # Per-run and sweep-level saturation detection
│   └── targets.py       # Target loading, validation, weighted picker
├── examples/
│   ├── config.yaml          # Annotated example config
│   ├── targets.json         # Multi-target example (3 endpoints, weighted)
│   └── targets_single.json  # Single-target example
├── tests/
│   ├── test_metrics.py
│   ├── test_saturation.py
│   ├── test_config.py
│   ├── test_targets.py
│   └── test_reporters.py
├── pyproject.toml
├── LICENSE
└── README.md
```

---

## Requirements

- Python 3.10+
- Dependencies: `httpx`, `pyyaml`, `rich`

---

## Installation

```bash
# Clone the repo
git clone https://github.com/your-username/distributed-load-bench.git
cd distributed-load-bench

# Install (editable mode recommended for development)
pip install -e .

# Install with dev dependencies (for tests + linting)
pip install -e ".[dev]"
```

---

## Quickstart

### 1. Configure your targets

Edit `examples/targets.json` to point at your service(s):

```json
{
  "targets": [
    { "name": "users-list",  "method": "GET", "url": "http://localhost:8080/users",  "weight": 60 },
    { "name": "orders-list", "method": "GET", "url": "http://localhost:8081/orders", "weight": 30 },
    { "name": "health",      "method": "GET", "url": "http://localhost:8080/health", "weight": 10 }
  ]
}
```

Traffic is distributed across targets proportionally to `weight`. All fields except `url` are optional.

### 2. Adjust the benchmark config

See `examples/config.yaml`:

```yaml
duration_s: 20              # Active benchmark duration per concurrency level
warmup_s: 5                 # Warmup phase (results discarded)
timeout_s: 2.0              # Per-request timeout
think_time_ms: 0            # Delay between requests per worker (0 = max throughput)
max_in_flight_per_worker: 200

concurrency_levels: [1, 5, 10, 25, 50, 100]

saturation:
  p99_ms_threshold: 1500    # Flag if p99 exceeds this (ms)
  error_rate_threshold: 0.02    # Flag if error rate exceeds 2%
  timeout_rate_threshold: 0.01  # Flag if timeout rate exceeds 1%
```

### 3. Run the benchmark

```bash
# Multi-target benchmark
bench run --config examples/config.yaml --targets examples/targets.json --out out/

# Single URL
bench run --config examples/config.yaml --url http://localhost:8080/health --out out/

# Override concurrency levels at the CLI
bench run --config examples/config.yaml --targets examples/targets.json --levels 10,50,100,250 --out out/

# Verbose debug output
bench run --config examples/config.yaml --url http://localhost:8080/ --out out/ --verbose
```

---

## Output

### Console (real-time progress + summary table)

```
────────────── Distributed Load & Latency Benchmark ──────────────
  Targets     : 3 endpoint(s)
  Concurrency : [1, 5, 10, 25, 50, 100]
  Duration    : 5s warmup + 20s active per level
  Timeout     : 2.0s per request
  Output      : /path/to/out/

  c=    1  rps=    47.2  p50=   21.1ms  p99=   38.4ms  err=0.00%  OK   → run_c0001.json
  c=    5  rps=   231.8  p50=   21.3ms  p99=   42.1ms  err=0.00%  OK   → run_c0005.json
  c=   10  rps=   452.3  p50=   21.9ms  p99=   51.2ms  err=0.00%  OK   → run_c0010.json
  c=   25  rps=   987.1  p50=   24.8ms  p99=  189.3ms  err=0.14%  OK   → run_c0025.json
  c=   50  rps=  1203.4  p50=   39.2ms  p99= 1721.4ms  err=1.87%  SATURATED → run_c0050.json
  c=  100  rps=  1198.6  p50=   82.1ms  p99= 3402.1ms  err=8.21%  SATURATED → run_c0100.json

────────────────────────────────────────────────────────────────────

  ╭───────────────────────────────── Load Benchmark Summary ─────────────────────────╮
  │ conc. │  RPS   │ total │ success% │ error% │ timeout% │ p50 ms │ p99 ms │ sat.  │
  │     1 │   47.2 │   944 │  100.0%  │  0.00% │   0.00%  │   21.1 │   38.4 │  NO   │
  │    50 │ 1203.4 │ 24068 │   98.1%  │  1.87% │   0.42%  │   39.2 │ 1721.4 │  YES  │
  ╰───────────────────────────────────────────────────────────────────────────────────╯

⚠  Saturation first detected at concurrency=50: p99=1721.4ms exceeds threshold 1500ms
```

### `out/summary.csv`

One row per concurrency level. Columns: `concurrency`, `rps`, `total_requests`, `success`, `errors`, `timeouts`, `success_rate`, `error_rate`, `timeout_rate`, `min_ms`, `avg_ms`, `p50_ms`, `p75_ms`, `p90_ms`, `p95_ms`, `p99_ms`, `p999_ms`, `max_ms`, `saturated`, `saturation_reason`.

### `out/runs/run_c0050.json`

Full per-run data including totals, latency breakdown, per-target breakdown, and a 2000-request sample.

```json
{
  "concurrency": 50,
  "totals": {
    "total_requests": 24068,
    "rps": 1203.4,
    "error_rate": 0.018742
  },
  "latency": {
    "p50_ms": 39.2,
    "p99_ms": 1721.4
  },
  "target_breakdown": [
    { "name": "users-list", "total": 14441, "latency": { "p99_ms": 1850.1 } }
  ]
}
```

### `out/saturation_report.txt`

Human-readable sweep summary showing saturation status for every concurrency level.

---

## Target configuration reference

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | Full URL including scheme and path |
| `name` | string | | Label for output grouping (default: `target_N`) |
| `method` | string | | HTTP method (default: `GET`). Case-insensitive. |
| `weight` | int | | Relative traffic weight (default: `1`) |
| `headers` | object | | Additional request headers as key/value pairs |
| `body` | string | | Raw request body (UTF-8 encoded) |

---

## Config reference

| Key | Type | Default | Description |
|---|---|---|---|
| `duration_s` | int | `20` | Active benchmark duration per level (seconds) |
| `warmup_s` | int | `5` | Warmup duration per level — results discarded |
| `timeout_s` | float | `2.0` | Per-request timeout in seconds |
| `think_time_ms` | int | `0` | Delay between requests per worker (ms) |
| `max_in_flight_per_worker` | int | `200` | Semaphore cap on concurrent requests |
| `concurrency_levels` | list[int] | `[1,5,10,25,50]` | Concurrency levels to sweep |
| `saturation.p99_ms_threshold` | float | `1500.0` | p99 threshold to flag saturation (ms) |
| `saturation.error_rate_threshold` | float | `0.02` | Error rate threshold (fraction) |
| `saturation.timeout_rate_threshold` | float | `0.01` | Timeout rate threshold (fraction) |

---

## Saturation detection

A concurrency level is flagged as **saturated** when **any** of the following are true:

- `p99 latency > p99_ms_threshold`
- `error_rate > error_rate_threshold` (4xx/5xx responses)
- `timeout_rate > timeout_rate_threshold` (requests exceeding `timeout_s`)

The report identifies the **first** concurrency level where saturation occurs and lists all triggered reasons.

---

## Running the tests

```bash
pip install -e ".[dev]"
pytest -q
```

The test suite covers:

- **Metrics**: percentile computation edge cases, unsorted input, p-ordering invariants
- **Saturation**: all three trigger conditions, multi-violation reporting, boundary conditions
- **Config**: YAML parsing, defaults, validation errors
- **Targets**: loading, method validation, weighted picker distribution
- **Reporters**: JSON structure, CSV columns, summary row field types

---

## Design decisions

**Constant concurrency model** — Each level spawns exactly N worker coroutines that loop continuously for the duration. This gives stable, comparable results across runs and makes tail percentile analysis meaningful. Burst/spike modes would make percentile comparisons across levels unreliable.

**`httpx` + `asyncio`** — Native async HTTP client; handles thousands of concurrent requests without thread overhead or GIL contention. Connection pools are sized proportionally to concurrency.

**Warmup phase** — Allows TCP connection pools, JIT warm paths, and service-side caches to stabilise before recording metrics. Results from the warmup window are discarded.

**Linear interpolation percentiles** — Industry-standard approach (used by NumPy, NIST). More accurate than nearest-rank for small samples.

**In-memory per-request results** — Acceptable for typical test sizes (millions of results at ~200 bytes each ≈ a few hundred MB). For very large runs, switch to a streaming histogram (e.g. HdrHistogram) — the `metrics.py` module is isolated and can be swapped independently.

**Per-target breakdown** — Each run JSON includes aggregated stats per target, making it easy to identify which endpoint is the bottleneck in a multi-service sweep.

---

## Contributing

1. Fork the repo and create a feature branch
2. Make changes with tests
3. Run `pytest -q` and `ruff check bench/ tests/`
4. Open a pull request

---

## License

MIT — see [LICENSE](LICENSE).
