# Multi-Provider Failover & Rate-Limit Load Balancer

> Role: AI Evaluation, Infrastructure & Reliability Engineer · Project 6
> Build order: 26 of 40 · Status: not started

## Goal
Build a resilient inference proxy supporting automatic failover across OpenAI, Anthropic, and local vLLM/Ollama endpoints when rate limits (429) or latency spikes occur.

## Stack
Python or Node.js, provider adapters, circuit breaker pattern, Ollama/vLLM local endpoints, Prometheus metrics

## Build plan
1. Unified provider interface and request normalization
2. Circuit breaker with half-open recovery per provider
3. 429 handling via Retry-After and weighted load balancing
4. Latency-based failover and metrics (error rate, p95 latency, failover count)

## Definition of done
Chaos test (simulated 429s and timeouts) shows automatic failover with no client-visible errors below threshold.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
