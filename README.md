# Hi, I'm Juhani Merilehto 👋

**AI Engineer & Researcher** · LLM interpretability, abliteration & red-teaming · Agentic security testing · Energy-system scenario modelling

Doctoral Researcher, University of Vaasa · MTech studies, University of Turku · Market analysis of Nordic electricity, gas and EU ETS markets

### Current work

- **[Exact Circuit Specialists](https://github.com/juhanimerilehto/exact-circuit-specialists)** – three from-scratch 124M models that write OpenQASM 2.0 circuits for narrowly specified quantum states; a router picks the specialist and a simulator checks every answer ([arXiv:2612.16559](https://arxiv.org/abs/2612.16559) · [models](https://huggingface.co/merileijona) · [benchmark](https://huggingface.co/datasets/merileijona/exact-circuit-specialists-benchmark))
- **[neuron-atlas](https://github.com/juhanimerilehto/neuron-atlas)** – single-neuron clamping in small LMs (SmolLM2-135M, Qwen3-0.6B/1.7B, Llama-3.2-1B) with matched random-direction controls, held-out validation and pre-specified stability criteria
- **Abliteration & red-teaming** – how abliterated small models differ from their base and instruct checkpoints ([models on Hugging Face](https://huggingface.co/merileijona))

### Security tooling (authorized testing only)

- **[artex-lite](https://github.com/juhanimerilehto/artex-lite)** – single-binary agentic security-testing tool rebuilt from ARTEX: planner, gated worker, scope gate; a finding is kept only when recorded traffic proves it ([evaluation data](https://doi.org/10.5281/zenodo.25205332))
- **[artex-lite-hornet](https://github.com/juhanimerilehto/artex-lite-hornet)** – ARTEX Lite with a frozen scope: targets are declared and resolved once, then locked
- **[scadawatch](https://github.com/juhanimerilehto/scadawatch)** – passive finder of internet-exposed ICS/SCADA hosts that builds a per-host map of exposed services, CVEs, public exploits and the attack techniques each exposure enables
- **[scadawatch-artex](https://github.com/juhanimerilehto/scadawatch-artex)** – bridge that turns scadawatch priority hosts into a scoped, frozen-target artex engagement

### Energy-system reports (open, reproducible)

- [Battery energy storage in Finland to 2050](https://github.com/juhanimerilehto/bess-finland-2050) · [doi:10.5281/zenodo.24322467](https://doi.org/10.5281/zenodo.24322467)
- [Road transport electrification in Finland to 2050](https://github.com/juhanimerilehto/road-electrification-2050-fi) · [doi:10.5281/zenodo.24106473](https://doi.org/10.5281/zenodo.24106473)
- [Quantum computing as an electricity load in Finland to 2050](https://github.com/juhanimerilehto/qc-electricity-finland-2050) · [doi:10.5281/zenodo.24014827](https://doi.org/10.5281/zenodo.24014827)
- [Electricity demand from humanoid robots to 2050](https://doi.org/10.5281/zenodo.24014697)

### Earlier work

QuantumGPT – GPT-2 models trained from scratch for OpenQASM ([training](https://github.com/juhanimerilehto/quantumgpt-training) · [inference](https://github.com/juhanimerilehto/quantumgpt) · [21k dataset](https://huggingface.co/datasets/merileijona/quantum-circuits-21k)) · Finnish-language RAG · local LLM inference (CPU/GPU, GGUF quantization) · GPT-4 systematic literature review · Whisper + pyannote transcription · automated statistical analysis scripts

🔗 [LinkedIn](https://www.linkedin.com/in/juhanimerilehto) · [Google Scholar](https://scholar.google.com/citations?user=23A1DPMAAAAJ) · [ORCID](https://orcid.org/0000-0002-8010-3725) · [arXiv](https://arxiv.org/search/?searchtype=author&query=Merilehto%2C+Juhani) · [Hugging Face](https://huggingface.co/merileijona) · [Zenodo](https://zenodo.org/search?q=creators.name%3AMerilehto&sort=newest)
