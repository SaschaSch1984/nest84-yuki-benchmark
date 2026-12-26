# Yuki benchmark roadmap
## Prototype baseline
- [x] Repeatable offline scoring, model filtering, safeguards and report generation.
- [x] Standard-library-only offline tests.

## Next validation milestone
- [ ] Run the benchmark on an idle intended 32 GiB host using an already installed eligible model.
- [ ] Publish sanitized reproducibility notes: suite, model digest, runtime, CPU/RAM and thresholds.
- [ ] Test low-memory, busy-server and cancelled-inference cases against a local Ollama installation.

## Later
- [ ] Expand German tasks and manual qualitative review guidance.
- [ ] Improve result comparisons and investigate hard resource limits.
- [ ] Consider an explicit advanced GPU profile separate from conservative defaults.

Never publish raw private model conversations or real home-network details. Do not equate heuristic quality scores with universal model rankings.
