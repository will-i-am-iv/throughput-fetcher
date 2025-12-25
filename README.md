![CI](https://github.com/will-i-am-iv/throughput-fetcher/actions/workflows/ci.yml/badge.svg)

# Throughput Fetcher

A systems-style networking project focused on **web throughput**, **rate limiting**, and **measurable performance**.
The goal is to build a small fetch pipeline and then prove behavior with load tests + percentiles.

---

## Technologies used

- Python 3.12
- `asyncio` (event loop concurrency)
- `socket` / TCP networking (protocol + clients)
- HTTP client (TBD: `aiohttp` or standard library)
- Caching concepts: TTL, LRU (in-memory)
- Rate limiting: token bucket
- `pytest` (tests)
- GitHub Actions (CI)

---

## Features

- ✅ Fetch pipeline that can run many requests concurrently
- ✅ Rate limiting with measurable behavior (token bucket)
- ✅ Cache layer (TTL, then LRU)
- ✅ Load testing harness (throughput + latency percentiles)
- ✅ CI stays green when tests pass

---

## What users can do

- Run the fetcher with a list of URLs
- Apply a rate limit (requests/sec or tokens/sec)
- Enable caching to reduce repeated fetch costs
- Run a benchmark and print:
  - throughput (req/s)
  - p50/p95/p99 latency

---

## Keyboard shortcuts

- Stop the server / worker: `Ctrl + C`

---

## The process

1. Establish a minimal protocol / interface for “fetch jobs”
2. Implement concurrency (event loop first)
3. Add caching (TTL → LRU) and prove correctness with tests
4. Add token bucket rate limiting and measure behavior
5. Build a benchmark harness and write up results

---

## How I built it

- Start with correctness + simple observability (logs, counters)
- Add features one at a time with integration tests
- Measure performance after each major change

---

## What I learned

- TCP/protocol basics and how to design stable command interfaces
- Concurrency tradeoffs: event loop vs threads vs processes
- Cache correctness (TTL/LRU) and eviction edge cases
- How to test “systems behavior” (not just pure functions)
- How to benchmark and reason about bottlenecks

---

## How it could be improved

- Persistent cache (disk-backed or SQLite)
- Smarter retry/backoff for network errors
- Connection pooling and better HTTP tuning
- More realistic load generator and tracing

---

## How to run the project

```bash
# setup
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -U pip
python3 -m pip install -r requirements.txt

# run tests
python3 -m pytest -q

# run the fetcher (example)
python3 src/throughput_fetcher/main.py --urls urls.txt --rps 50 --cache ttl
