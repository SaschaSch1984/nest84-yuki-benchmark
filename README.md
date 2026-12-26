# NEST84 · Yuki — Local Ollama Benchmark

**Compare local language models without sacrificing the home server's primary services.**

Yuki is a small, CPU-oriented benchmarking tool born from a personal home-server project. It helps makers evaluate installed Ollama text models on modest hardware using repeatable German-language tasks, logic problems, and simulated home-lab coordination scenarios.

The **public 1.1 development preview** is adapted from the existing private 1.0 utility. Test identities and infrastructure examples are fictionalized; no real server configuration, credentials, or benchmark results are included. Eight offline regression tests pass. Live Ollama performance and hardware compatibility have not yet been verified for this public revision.

## Hardware and software requirements

| Component | Requirement / recommendation |
|---|---|
| Host | Linux computer with /proc (x86-64 recommended); no root required |
| CPU | 64-bit modern multicore processor recommended; one inference thread requested by default |
| RAM | At least 13 GiB *available* before a run; 16 GiB installed may work on an otherwise idle machine, 32 GiB recommended |
| Reference use case | HP ProDesk-class mini/tower workstation, 32 GiB RAM, CPU-only inference |
| GPU | Not required; the default profile requests zero GPU layers |
| Storage | Space for an already-installed model and local JSON/CSV/HTML reports; models larger than 3.75 GiB on disk are intentionally excluded |
| Python | Python 3.9+ with standard library only |
| Ollama | Running locally at 127.0.0.1:11434; requires model metadata and chat streaming support; install and model selection are the operator's responsibility |

The conservative defaults reserve 8 GiB for existing services and allow roughly 5 GiB for visible model/process memory. These are **monitoring thresholds, not enforced OS memory limits**; they cannot guarantee that a busy host will be unaffected. Larger models, even with ample hardware, are outside this profile.

## Getting started

```bash
git clone https://github.com/SaschaSch1984/nest84-yuki-benchmark.git
cd nest84-yuki-benchmark

# Offline regression tests; no Ollama or model download
python3 yuki_benchmark.py --selftest

# Inspect the installed model and readiness; no generation
python3 yuki_benchmark.py --check

# Six tasks, then all twelve tasks
python3 yuki_benchmark.py --quick
python3 yuki_benchmark.py

# Choose an installed model if more than one candidate qualifies
python3 yuki_benchmark.py --model YOUR_INSTALLED_MODEL --quick
```

If the machine is busy or a backup is running, defer the benchmark. A model already loaded by someone else causes the benchmark to wait or stop. Do not execute this during production-critical workloads. A manually managed pause file can defer new requests:

```bash
python3 yuki_benchmark.py --quick --pause-file ~/yuki-pause --wait 0
```

Create that file before a maintenance window, then remove it when ready. Model inference is still subject to the actual Ollama service configuration.

## What is measured?

- Rule-based quality scoring: German grammar, instructions, factual accuracy, JSON compliance, scheduling and prompt-injection resistance in fictional tickets.
- Model identity/digest and Ollama version; task suite and hardware fingerprint to restrict automatic comparisons.
- Time to first visible text, end-to-end response latency, load time and tokens/sec.
- Sampled process RSS, host load, CPU, I/O wait, available RAM and swap activity.
- Raw individual responses, results and compatible reference comparisons.

The default report folder is `~/Yuki-Benchmarks`. Each run receives its own timestamped folder with `lauf.html`, `lauf.json` and `lauf.csv`. Open the HTML report locally in a browser. Use `--history` for offline result history, or `--baseline RUN_ID` for an explicitly selected compatible completed run.

## Responsible benchmarking

The tool uses the local Ollama API only; it does not pull, delete, update or start models or services. It never executes model output. Each task begins from an unloaded model when the guard permits it; the operating system cache may remain warm. Model unload is requested with keep_alive=0. Other clients, detected backup processes, free RAM, swaps, I/O and CPU are monitored, but the guard is best-effort and cannot see every queued task or prevent every transient spike. The model file size is not a guaranteed RAM requirement.

Scores are deterministic rule checks, not a universal intelligence ranking; manually review naturalness and correctness. Only complete compatible runs are used for automatic comparisons. Raw outputs can contain unexpected text: keep generated reports private unless reviewed and deliberately sanitized.

## Roadmap and contribution

- [x] Local candidate discovery, conservative CPU profile, 6/12 task suites and result history.
- [x] Local report generation and offline tests for scoring, filtering and load guard.
- [ ] Verify on the intended HP ProDesk-class host with representative small models.
- [ ] Document reproducible runs (model digest, model settings, hardware, software versions).
- [ ] Add more German test cases and a documented optional advanced GPU profile.
- [ ] Investigate hard resource limits beyond the current software watchdog.

Issues and pull requests welcome. Include OS version, anonymized CPU/RAM information, Python/Ollama versions, model identity and sanitized logs. Never post credentials or private model output. Readable, reproducible tests are especially helpful.

## Deutsch

Yuki vergleicht bereits lokal installierte Ollama-Modelle auf einem Linux-Rechner, prüft Deutsch, Logik und fiktive Koordinationsaufgaben und speichert vergleichbare Berichte. Die Lastprüfung schützt den Betrieb anderer Dienste nach Möglichkeit; sie ist keine harte Ressourcenbegrenzung. Empfohlen sind 32 GiB RAM und ein kleines lokal installiertes Modell. Nutzungs- oder Leistungszahlen werden erst nach tatsächlichen Messungen veröffentlicht.

## License

MIT. Ollama and models have their own licensing terms.

## Development tracking

See [ROADMAP.md](ROADMAP.md) for milestones and [GitHub Actions](https://github.com/SaschaSch1984/nest84-yuki-benchmark/actions) for automated checks. Offline tests deliberately do not contact Ollama or download models.
