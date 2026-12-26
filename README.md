# 🧪 Persona: Synthetic Audience Message Spread Simulator

> **Persona: test the message before the people do.** An agentic AI simulator that shows how any message (alert, campaign, rumour, phishing lure or marketing broadcast) will spread through a synthetic community, who it reaches, who it fools, and which defence works best.

[![Hackathon](https://img.shields.io/badge/Build%202036-Applied%20AI%20%26%20Agentic%20Intelligence-e00000?style=for-the-badge)](https://github.com/annujjguptaa-cpu/Persona-)
[![Status](https://img.shields.io/badge/Status-Working%20Local%20Prototype-34d399?style=for-the-badge)](https://youtu.be/UpJMTa_6gKk)
[![AI Stack](https://img.shields.io/badge/AI%20Stack-Ollama%20%7C%20Qwen2.5--VL%207B%20%7C%20Rule%20Engine-2f4bd8?style=for-the-badge)](https://github.com/annujjguptaa-cpu/Persona-)
[![Offline](https://img.shields.io/badge/Demo%20Mode-100%25%20Offline-e8590c?style=for-the-badge)](https://github.com/annujjguptaa-cpu/Persona-)

---

## 🎥 Demo Video & Access

* **Demo Video (YouTube):** [https://youtu.be/UpJMTa_6gKk](https://youtu.be/UpJMTa_6gKk)
* **Source Code (GitHub):** [https://github.com/annujjguptaa-cpu/Persona-](https://github.com/annujjguptaa-cpu/Persona-)
* **Deployment:** Not deployed. Persona runs locally, and **Demo mode works fully offline** from precomputed results, so reviewers can run it with no API keys and no model download (see [Getting Started](#-getting-started)).

---

## 📌 Problem Statement & Overview

* **Hackathon:** Build 2036 (TiE Global Summit 2026 Indore, co-built with Hack2Skill)
* **Domain:** 1. Applied AI & Agentic Intelligence
* **Team:** Monaders (Team Leader: Anuj Gupta)

### Problem Statement
Every day, organisations, health departments, banks, brands and ordinary people send messages without any way to test them first. Scam warnings are too vague to stop fraud. Health and civic notices miss the people who need them most. Rumours and phishing lures spread through family chats before anyone can respond. Today the only way to learn how a message performs is to send it to real people, which is slow, costly and, for scams and misinformation, unsafe.

### Project Overview
**Persona** is a local web application that simulates how a candidate message spreads through a diverse synthetic audience before it reaches real people. A user pastes a message (or uploads an image), chooses a **domain pack** and an **audience preset**, and Persona runs a six-stage AI pipeline:

1. A **safety layer** isolates the message as data.
2. A **hybrid analyser** (local LLM + rules) extracts urgency, authority, emotional pull and red flags.
3. A **synthetic audience** of about 120 people is built from curated Indian behavioural archetypes and a channel-aware social graph.
4. A **hybrid reaction model** estimates who notices, engages, acts, shares or reports.
5. A **multi-wave cascade engine** spreads the message across the network.
6. **Scoring and insights** return a verdict, reach, R₀, a cohort heatmap and ranked defensive recommendations.

It can also **compare two interventions** (for example a vague warning vs a specific institutional advisory) across 20 randomised seeds, and it includes a **Community Mood** layer that nudges behaviour with aggregate climate signals.

**One engine, any domain:** scams, misinformation, health campaigns, civic notices and marketing broadcasts all run through the same pipeline and the same UI. Only the domain pack, audience and channel change.

---

## ⚙️ How Persona Functions

### 1. Simplified System Flowchart
```mermaid
flowchart TD
    A["👤 User"] -->|"1. Paste message or upload image"| B["🧪 Persona Hub"]
    B -->|"2. Safety check and feature extraction"| C{"🤖 Hybrid Analyser<br/>60% LLM + 40% rules"}
    C -->|"3. Synthetic audience and social graph"| D["👥 ~120 People<br/>NetworkX network"]
    D -->|"4. Reaction model and cascade"| E["🌊 Multi-wave spread"]
    E -->|"5. Scoring and insights"| F["📊 Verdict, R0, heatmap,<br/>defensive recommendations"]
```

### 2. Full System Execution Flowchart
```mermaid
flowchart TD
    subgraph Input_Side ["Input and Safety"]
        A1["Select domain pack, audience preset, channel"] --> A2["Message text (max 500 chars) or image upload"]
        A2 --> A3["safety.py: sanitise, strip control chars, XML isolate, jailbreak guard"]
    end

    subgraph Analysis_Side ["Analysis"]
        A3 --> B1{"Runtime mode"}
        B1 -->|"Demo"| B2["Load precomputed bundle (offline, under 100 ms)"]
        B1 -->|"Live"| B3["analyzer.py: Qwen2.5-VL 7B via Ollama (60%) + rule engine (40%)"]
        B3 -->|"Timeout over 60 s or USE_LLM=false"| B4["Rule-only fallback, degraded=true"]
    end

    subgraph Simulation_Side ["Simulation"]
        B3 & B4 --> C1["population.py: sample people with Gaussian jitter"]
        C1 --> C2["network.py: homophily, family cliques, community hubs, channel physics"]
        C2 --> C3["reactions.py: act <= engage <= notice, logit blend 0.6 LLM + 0.4 rules"]
        C3 --> C4["engine.py: waves, decay 0.85^wave, edge affinity, community immunity"]
    end

    subgraph Output_Side ["Outputs"]
        B2 & C4 --> D1["scoring.py: R0, reach, act fraction, time to peak, verdict tier"]
        D1 --> D2["insights.py: heatmap, trigger x cohort defences"]
        D2 --> D3["frontend/index.html: D3.js graph, verdict card, SSE stage stream"]
    end
```

---

## 🏗️ System Architecture

### 1. Simplified Architecture Diagram
```mermaid
flowchart LR
    FE["🎨 Frontend<br/>HTML + D3.js v7"] <-->|"REST APIs / SSE stream"| BE["⚙️ FastAPI Backend<br/>Python"]
    BE <-->|"JSON-schema prompts"| AI["🤖 Local LLM<br/>Ollama + Qwen2.5-VL 7B"]
    BE <-->|"Graph and maths"| SIM["🌐 Simulation Core<br/>NetworkX + rule engine"]
    BE <-->|"Cache"| DB["🗄️ Disk cache<br/>precomputed bundles"]
```

### 2. Full Detailed Architecture Diagram
```mermaid
flowchart TD
    subgraph Frontend_Layer ["Frontend Layer (frontend/index.html)"]
        UI_Input["Input panel: message, image upload, pack, preset, samples"]
        UI_Graph["D3.js v7 force-directed network"]
        UI_Verdict["Verdict card, mood sliders, heatmap, recommendations"]
        UI_Compare["Compare Interventions tab"]
        UI_Mode["Demo / Live mode toggle and health badge"]
    end

    subgraph Backend_Layer ["Backend Layer (FastAPI)"]
        API_Main["main.py: routes, GET /health, static mount, SSE"]
        Safety["safety.py: validation, sanitisation, guardrails"]
        Domain["domain_packs.py: 5 packs, tiers, weights"]
        Arch["archetypes.py: 9 presets x 10 archetypes + generator"]
        Pop["population.py and network.py"]
        Ana["analyzer.py and reactions.py"]
        Eng["engine.py: multi-wave cascade"]
        Score["scoring.py and insights.py"]
        Cache["cache.py: disk and memory cache"]
    end

    subgraph AI_Layer ["AI Layer"]
        LLM["llm.py: Ollama client, structured JSON prompts"]
        Model["qwen2.5vl:7b (local)"]
        Rules["Deterministic rule engine (fallback)"]
    end

    UI_Input & UI_Compare --> API_Main
    API_Main --> Safety --> Ana
    API_Main --> Domain & Arch
    Arch --> Pop --> Eng
    Ana --> LLM --> Model
    Ana --> Rules
    Ana --> Eng --> Score --> API_Main
    API_Main --> Cache
    API_Main --> UI_Graph & UI_Verdict
    UI_Mode --> API_Main
```

---

## 📑 Step-by-Step Functioning

### A. Single Message Simulation
1. **Choose context:** the user selects a domain pack (for example *Scam & Fraud*), an audience preset, a channel and a message, or clicks a built-in sample.
2. **Safety:** `safety.py` limits the text to 500 characters, strips control characters, wraps it in `<message>...</message>` so it is only ever treated as data, and refuses any request to rewrite or optimise harmful content.
3. **Feature extraction:** `analyzer.py` blends a local Qwen2.5-VL 7B reading (60%) with a deterministic rule engine (40%) into urgency, authority claim, emotional pull, call-to-action strength, red flags and legitimacy cues.
4. **Audience:** `population.py` samples about 120 people from the preset's archetypes with Gaussian trait jitter (SD 0.08). `network.py` links them by homophily, family cliques of 3 to 5, and 5 to 6 community hubs, shaped by the channel.
5. **Reactions:** `reactions.py` computes each archetype's probabilities to ignore, notice, engage, act, share and report, then personalises them per person. The rule `act ≤ engage ≤ notice` is always enforced.
6. **Cascade:** `engine.py` spreads the message wave by wave. Forwarding decays as 0.85^wave, scaled by edge affinity (family 1.0, neighbour 0.6, hub 0.8). Reporters create **community immunity** by lowering neighbours' susceptibility.
7. **Verdict and insights:** `scoring.py` computes reach, act fraction, R₀ and time to peak and maps them to a verdict tier. `insights.py` builds the cohort heatmap and ranked defensive recommendations.
8. **Live streaming:** in Live mode, progress streams over Server-Sent Events across all six stages while the D3 graph animates.

### B. Compare Interventions (Monte Carlo)
1. The user enters the message under evaluation plus **Candidate A** (for example a vague warning) and **Candidate B** (for example a specific institutional advisory).
2. Persona runs each candidate across **20 randomised seeds** on the same audience topology.
3. It reports the mean ± standard deviation of acts, the median and the **P10 to P90 range** for each candidate, plus the percentage by which one reduced victims.
4. The result is always labelled a *relative comparison under identical assumptions*, never a forecast.

### C. Community Mood Layer
1. Three aggregate indices (0.00 to 1.00) are adjustable in the UI: **Anxiety Index**, **Trust in Health System** and **Rumour Saturation**.
2. They nudge trait values for the whole synthetic audience and **decay exponentially over 5 days**.
3. Only aggregates are used, with **zero per-person tracking**. State is persisted in `mood.json`.

### D. Image Upload
1. An optional image (PNG, JPG or WEBP, up to 8 MB) can be attached instead of, or alongside, text.
2. In Live mode the vision-capable model reads the image, and its content joins the message that goes through the same safety, analysis and simulation pipeline.

### E. Demo Mode vs Live Mode
| | Demo mode (offline) | Live mode (Ollama) |
|---|---|---|
| Source | Precomputed bundles | Local model `qwen2.5vl:7b` |
| Coverage | 5 packs × 3 samples × 3 presets = 45 combinations, plus 3 Monte Carlo comparisons | Any message, audience and channel |
| Speed | Under 100 ms | Seconds to a minute |
| Needs | Nothing | Ollama running locally |
| Failure handling | n/a | 60 s timeout falls back to rules with `degraded=true` |

---

## ✨ Features & UI

* **Five domain packs:** scam and fraud, health campaign, product marketing, civic policy, misinformation, each with its own meaning of "act" and its own four verdict tiers.
* **Nine Indian audience presets** with 10 hand-curated archetypes each, plus an LLM-assisted custom-audience generator with validation and fallbacks.
* **Channel-aware networks:** WhatsApp, SMS, social feed and call each produce different spread physics.
* **Hybrid reaction engine:** local LLM reasoning blended with deterministic domain rules and enforced behavioural axioms.
* **Multi-wave cascade** with forwarding decay, edge affinity and community immunity.
* **Verdict card** with reach, victims, R₀, waves and the weakest cohort and main psychological trigger.
* **Demographic archetype heatmap** with exposure, engage, act and share rates by cohort.
* **Defensive recommendations** ranked by priority and keyed to trigger and cohort.
* **Compare Interventions** with 20-seed Monte Carlo and P10 to P90 ranges.
* **Community Mood sliders** with 5-day exponential decay.
* **Explain this result** panel documenting every modelling assumption, and a built-in **Responsible Use Policy**.
* **Live telemetry:** health and Ollama status badge, SSE stage stream, interactive D3.js v7 graph with legend (unaware, noticed, engaged, acted, sharer, reporter).

### Screenshots
> Save the screenshots in `docs/screenshots/` with the filenames below so the images render on GitHub.

| | |
|---|---|
| ![Live simulation graph](docs/screenshots/01-simulation-graph.png) | ![Community mood and verdict](docs/screenshots/02-mood-and-verdict.png) |
| **Live simulation:** network graph with image upload, sample messages and Live (Ollama) mode | **Community mood and verdict:** aggregate mood sliders and the verdict card |
| ![Archetype heatmap](docs/screenshots/03-archetype-heatmap.png) | ![Defensive recommendations](docs/screenshots/04-defensive-recommendations.png) |
| **Archetype heatmap:** exposure, engage, act and share rates by cohort | **Defensive recommendations:** ranked by priority, trigger and cohort |
| ![Methodology and responsible use](docs/screenshots/05-methodology-responsible-use.png) | ![Compare interventions](docs/screenshots/06-compare-results.png) |
| **Methodology and Responsible Use Policy** | **Compare interventions:** 20 seeds, mean ± SD and P10 to P90 |

---

## 📈 Sample Run (from the demo video)

**Scenario:** Scam & Fraud pack, a fake Ayushman KYC message (a simulation sample), 120 synthetic people, Live (Ollama) mode.

| Metric | Result |
|---|---|
| Verdict | **Outbreak** |
| Reach | 87.5% of the audience |
| Victims (acted) | 24 (20.0%) |
| R₀ | 4.89 |
| Waves | 4 (peak at wave 1) |
| Weakest cohort | Health Anxious Elder, 60% act rate |
| Primary trigger | Authority |

**Compare Interventions (20 seeds, N = 60):** Candidate A averaged 3.7 ± 2.45 acts (median 4, P10 to P90 of 1 to 7), and Candidate B averaged 2.75 ± 2.07 acts (median 3, P10 to P90 of 0.9 to 5.2), a 25.7% reduction in victims. The ranges overlap, so the result is read as a **directional** difference, which the app states explicitly.

---

## 🧠 Domain Packs

| Pack | Valence | "Act" means | Verdict tiers |
|---|---|---|---|
| `scam_fraud` | Harmful | Pays or clicks | Contained / Niche hit / Wide spread / Outbreak |
| `health_campaign` | Beneficial | Takes the health action | Ignored / Niche reach / Strong reach / Breakout |
| `product_marketing` | Beneficial | Buys or signs up | Flop / Niche hit / Strong hit / Viral |
| `civic_policy` | Beneficial | Complies or enrols | Unnoticed / Patchy reach / Good reach / Universal |
| `misinformation` | Harmful | Believes and reshares | Fizzles out / Local rumour / Widely believed / Viral falsehood |

Each pack has exactly 4 verdict labels, 3 sample messages (including at least one legitimate benchmark), 3 calibrated audience presets, and trait and feature weights applied in logit space. `allow_message_improvement` is **false** for harmful packs and **true** for beneficial packs.

## 👥 Audience Archetypes

Nine hand-crafted Indian presets, each with 10 archetypes:

| Preset | Example archetypes |
|---|---|
| `urban_seniors` | Pensioners, WhatsApp uncles, devotional matriarchs, RWA secretaries |
| `college_students` | Intern hustlers, exam crammers, meme influencers, CS skeptics |
| `rural_farmers` | Progressive growers, marginal smallholders, mandi dealers |
| `working_parents` | Dual-career parents, class group admins, pediatric researchers |
| `small_shopkeepers` | Kirana veterans, soundbox traders, kiosk vendors, GST-anxious merchants |
| `community_health_workers` | ASHA didis, Anganwadi workers, PHC nurses, counsellors |
| `gig_workers` | Quick-commerce riders, cab drivers, daily wagers, night couriers |
| `urban_professionals` | Team leads, fintech adopters, security skeptics, consultants |
| `homemakers` | Budget CFOs, family network hubs, Ayurvedic enthusiasts, ward volunteers |

**Guarantees:** all traits lie in [0, 1], shares sum to 1, and every preset includes at least 2 skeptical (`skepticism > 0.6`) and 2 vulnerable (`digital_literacy < 0.4`) segments. Custom audiences are generated by Ollama with a JSON schema, trait clamping, share renormalisation, up to 2 retries and a fallback to the closest preset.

## 🌐 Population & Social Graph

* **Sampling:** reproducible by seed, with Gaussian jitter (SD 0.08) on trait means, culturally appropriate Indian names by language (`hi`, `mr`, `ta`, `te`, `bn`, `kn`, `en`) and area (`metro`, `suburban`, `rural`), and realistic age ranges.
* **Topology:** homophily by archetype, geography and language; household clusters of 3 to 5 with high-weight `family` edges; 5 to 6 community hubs.
* **Channel physics:**

| Channel | Structure |
|---|---|
| `whatsapp` | Dense small-world clusters with group-chat cliques (C > 0.15) |
| `sms` | Sparse point-to-point links |
| `social_feed` | Scale-free star hubs reaching 50%+ of the audience |
| `call` | Near-zero forwarding, mostly dyadic family ties |

* **Connectivity guarantee:** the giant component contains more than 90% of nodes.

---

## 🔢 How Scores Are Computed

### 1. Reaction model (per action)
Each reaction probability combines a base rate, person traits and message features in logit space:

$$z = \operatorname{logit}(b) + K_T \sum_t w_t\,(\text{trait}_t - 0.5) + K_F \sum_f v_f\,\text{feature}_f, \qquad p = \frac{1}{1+e^{-z}}$$

The pack supplies the base rate $b$ and weights $w_t$ and $v_f$; the scaling constants $K_T$ and $K_F$ live in `backend/domain_packs.py`. The final reaction blends **0.6 LLM + 0.4 rules**, then enforces $\text{act} \le \text{engage} \le \text{notice}$.

### 2. Basic Reproduction Number ($R_0$)
$$R_0 = \frac{\sum_{w=1}^{W} \text{NewExposures}_w}{\max\left(1, \; \sum_{w=0}^{W-1} \text{UniqueSharers}_w\right)}$$
* $R_0 < 1.0$: the message fades.
* $R_0 \ge 1.0$: self-sustaining spread.

### 3. Reach Fraction
$$\text{Reach Fraction} = \frac{|\bigcup_{w=0}^{W} \text{ReachedNodes}_w|}{N_{\text{population}}}$$

### 4. Act Fraction (victim or conversion rate)
$$\text{Act Fraction} = \frac{\sum \text{Actors}}{\max\left(1, \; |\bigcup_{w=0}^{W} \text{ReachedNodes}_w|\right)}$$

### 5. Time-to-Peak
$$w^* = \arg\max_w \left( |\text{NewlyReached}_w| \right)$$

### 6. Verdict Tier Thresholds
* **Tier 0 (Contained / Ignored):** Reach < 0.10 and R₀ < 0.70
* **Tier 1 (Niche):** Reach ≥ 0.10 or R₀ ≥ 0.70
* **Tier 2 (Wide spread / Strong reach):** Reach ≥ 0.30 or R₀ ≥ 1.00
* **Tier 3 (Outbreak / Breakout):** Reach ≥ 0.55 or R₀ ≥ 1.40

### 7. Cascade rules
* Forwarding probability decays as $0.85^{\text{wave}}$.
* Edge affinity: family 1.0, neighbour 0.6, community hub 0.8.
* Community immunity: each reporting neighbour applies a −0.05 belief friction in later waves.
* Community mood: trait shifts decay exponentially over 5 days.

---

## 🛠️ Detailed Tech Stack Breakdown

### Languages
| Language | Usage |
|---|---|
| **Python 3.10+** | Backend, simulation engine, scoring, LLM client |
| **JavaScript (ES6+)** | Single-page dashboard and D3.js graph |
| **HTML5 / CSS3** | Dark-mode dashboard and responsive layout |

### Technologies & Libraries
| Layer | Technology | Purpose |
|---|---|---|
| **Backend** | FastAPI + Uvicorn | Async API, static hosting, SSE streaming |
| **Backend** | Pydantic v2 | Strict domain models with bounded probabilities |
| **Simulation** | NetworkX | Social graph generation and diffusion |
| **Simulation** | Python random / NumPy-style sampling | Seeded, reproducible population and cascade |
| **AI Layer** | Ollama + Qwen2.5-VL 7B | Local LLM for feature extraction, reactions and image reading |
| **AI Layer** | Deterministic rule engine | 40% blend and full fallback when the LLM is off or slow |
| **Frontend** | D3.js v7 | Force-directed network graph |
| **Frontend** | Server-Sent Events | Live six-stage progress stream |
| **Quality** | pytest | Model and health-check tests |

*Exact dependency versions are listed in `requirements.txt`.*

---

## 🔌 API Endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | `/health` | Service status and Ollama telemetry |
| GET | `/packs` | Public view of all domain packs (no internal weights) |
| GET | `/presets` | Curated audience presets and segment distributions |
| POST | `/archetypes/generate` | Generate or retrieve custom audience archetypes |
| POST | `/population/generate` | Generate a synthetic population |
| POST | `/network/build` | Build and serialise a social graph with degree telemetry |
| GET | `/demo/precomputed` | Precomputed offline demo bundles |
| GET | `/stream/{job_id}` | SSE stage stream for a live job |
| GET | `/docs` | Interactive Swagger documentation (full route list, including simulation and comparison routes) |

---

## 🚀 Getting Started

### Prerequisites
* Python 3.10 or higher and Git
* (Optional) [Ollama](https://ollama.com/) for Live mode

### Configuration (no `.env` file needed)
Persona reads **environment variables with safe defaults**, so there is no `.env` to create.

| Variable | Default | Description |
|---|---|---|
| `OLLAMA_URL` | `http://127.0.0.1:11434` | Local Ollama endpoint |
| `MODEL` | `qwen2.5vl:7b` | Active model |
| `USE_LLM` | `true` | `false` forces the rule-based fallback |
| `N_PEOPLE` | `120` | Default synthetic audience size |
| `SEED` | `42` | Random seed for reproducibility |
| `MAX_WAVES` | `6` | Maximum cascade horizon |

### 1. Clone and install
```bash
git clone https://github.com/annujjguptaa-cpu/Persona-.git
cd Persona-
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Run tests
```bash
python -m pytest -v
```

### 3. Start the server (run from the repository root)
```bash
uvicorn backend.main:app --reload --port 8000
```

* **Dashboard:** [http://127.0.0.1:8000](http://127.0.0.1:8000)
* **Health and Ollama telemetry:** [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)
* **Precomputed demo data:** [http://127.0.0.1:8000/demo/precomputed](http://127.0.0.1:8000/demo/precomputed)
* **Swagger docs:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### 4. Choose a mode
* **No model needed (recommended for reviewers):** open the dashboard and switch to **Demo mode**. Everything runs offline.
* **Rule-based live runs without Ollama:**
  * PowerShell: `$env:USE_LLM="false"`
  * macOS/Linux: `export USE_LLM=false`

  then start the server as above.
* **Full Live mode with Ollama:**
```bash
ollama pull qwen2.5vl:7b
ollama serve
```
  then start the server and switch to **Live mode**.

---

## 📁 Repository Structure

```
Persona-/
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── mood.json                  # Persisted Community Mood state
├── backend/
│   ├── main.py                # FastAPI entrypoint, /health, static mount, SSE
│   ├── config.py              # Environment settings
│   ├── models.py              # Strict Pydantic v2 domain models
│   ├── domain_packs.py        # 5 domain packs, tiers, weights
│   ├── archetypes.py          # 9 presets x 10 archetypes + custom generator
│   ├── population.py          # Population sampling with Gaussian jitter
│   ├── network.py             # Channel-aware social graph
│   ├── analyzer.py            # Message feature extraction (LLM + rules)
│   ├── reactions.py           # Archetype response probability matrix
│   ├── engine.py              # Multi-wave cascade simulation
│   ├── scoring.py             # R0, reach, act fraction, time to peak, verdict
│   ├── insights.py            # Defensive recommendations and narrative
│   ├── llm.py                 # Ollama client and structured prompts
│   ├── cache.py               # Disk and memory caching
│   └── safety.py              # Validation, sanitisation, guardrails
├── frontend/
│   └── index.html             # Dashboard UI (D3.js v7)
├── data/
│   ├── cache/                 # Transient simulation cache (.gitignored)
│   └── presets/               # Reusable scenario presets
├── scripts/                   # Helper scripts (for example demo precompute)
├── docs/
│   └── screenshots/           # Screenshots used in this README
└── tests/
    └── test_models.py         # Pytest suite for models and health check
```

---

## 🛡️ Safety, Responsible Use & Risk Mitigation

### Responsible Use Policy
Persona is an analytical research and defence tool for evaluating communication vulnerabilities and testing defensive counter-messaging.

1. **Strict guardrails:** it refuses requests to generate, optimise, rewrite or polish fraudulent, misleading or deceptive content (`backend/safety.py`).
2. **Defensive guidance only:** for harmful packs (`scam_fraud`, `misinformation`) it produces only defensive recommendations such as call-back verification, bank cooldowns and vernacular advisories. Message-improvement tips are limited to beneficial domains (`health_campaign`, `civic_policy`).
3. **Data isolation:** all message text is passive data inside `<message>...</message>` delimiters to neutralise prompt injection and jailbreaks.
4. **Aggregate-only mood data:** the Community Mood layer uses aggregate indices with zero per-person tracking.

### Risk Mitigation Strategy
| Risk Factor | Potential Impact | Mitigation | Where |
|---|---|---|---|
| **Local LLM slow or offline** | Simulation stalls | 60 s timeout, automatic rule-only fallback with `degraded=true`, plus fully offline Demo mode | `llm.py`, `cache.py` |
| **Prompt injection or jailbreak** | Model follows instructions hidden in a message | XML data isolation, input length limits, control-character stripping | `safety.py` |
| **Misuse for scam optimisation** | Tool helps craft better scams | Refuses rewriting or optimising harmful packs, defensive-only output | `safety.py`, `insights.py` |
| **Invalid model output** | Probabilities out of range or inconsistent | Pydantic v2 bounds (0 to 1), `act ≤ engage ≤ notice` enforcement, retries and preset fallback | `models.py`, `reactions.py` |
| **Non-reproducible results** | Hard to audit or compare | Seeded sampling and cascade, cached runs | `config.py`, `cache.py` |
| **Overclaiming accuracy** | Results mistaken for forecasts | Honest Scenario Notice, relative-comparison labels, P10 to P90 ranges | UI and README |

---

## ⚠️ Key Modelling Assumptions & Limitations

### Assumptions
1. **Cognitive hierarchy:** an agent cannot act without engaging, nor engage without noticing.
2. **Channel structure:** information cannot travel through ties that do not exist on that channel.
3. **Transmission decay:** forwarding probability attenuates as 0.85^wave.
4. **Relational affinity:** transmission depends on trust, with family 1.0, neighbour 0.6 and hub 0.8.
5. **Community immunity:** vigilant reporters lower neighbours' susceptibility by 0.05 in later waves.

### Limitations
* **Synthetic behaviour vs ground truth:** agents are computational entities driven by trait distributions and LLM reasoning. They have no real memories, finances or relationships.
* **Cross-platform bleed:** real rumours move across platforms. Persona models one channel per run.
* **Closed topology:** simulations run on bounded networks (N = 120 to 500), not the open web.
* **LLM bias:** local LLMs can under-represent real-world spread, which is why the model blends them with rules and compares options instead of claiming exact numbers.

> **Honest scenario notice:** Persona outputs are synthetic comparative scenarios, **not** real-world forecasts. When comparing two messages or interventions, the winner and percentage difference show directional behavioural friction under identical assumptions. They do not predict exact victim counts or conversion rates.

---

## 🧪 Demo Strategy & Verification

1. **Health check:** start the server and open `/health` to confirm the service (and Ollama, if running).
2. **Offline demo:** open the dashboard, switch to **Demo mode**, choose **Scam & Fraud**, click the sample *Fake KYC update (simulation sample)* and press Run. Watch the network animate and read the verdict, heatmap and defensive recommendations.
3. **Compare Interventions:** open the tab, enter a message and two candidate advisories, and run the 20-seed comparison.
4. **Community Mood:** move the three sliders and rerun to see how climate affects spread.
5. **Live mode (optional):** with Ollama running, switch to Live mode and run your own message or upload an image.
6. **Another domain:** switch to **Health Campaign** and run a sample to see the same engine with a beneficial meaning of "act".

---

## 📊 Judging Criteria Alignment

| Judging Dimension | Persona Capability & Implementation | Status |
|---|---|---|
| **Problem-Solution Fit** | Tests messages on a synthetic audience before sending: who is reached, who is fooled, which defence works | Implemented & Working |
| **Applied AI & Agentic Intelligence** | Six-stage AI pipeline with hybrid LLM + rule reasoning, structured outputs and a multi-wave agent-based simulation | Implemented & Working |
| **Technical Feasibility** | FastAPI + Pydantic v2 + NetworkX backend, local Ollama model, D3.js UI, pytest suite | Implemented & Working |
| **Resilience & Reliability** | Offline Demo mode, 60 s timeout with rule fallback, seeded reproducibility | Implemented & Working |
| **Safety & Responsible AI** | Prompt-injection isolation, defensive-only outputs for harmful packs, aggregate-only mood data, honest scenario notice | Implemented & Working |
| **Generality** | One engine and UI across 5 domain packs and 9 audience presets | Implemented & Working |
| **User Experience** | Live graph, verdict card, heatmap, recommendations, compare tab, explain panel | Implemented & Working |
| **Real-world calibration** | Validation against real campaign outcomes | Roadmap |

---

## ✅ Must-Haves Checklist

- [x] **Six-stage simulation pipeline (safety, features, audience, reactions, cascade, scoring)**
- [x] **Five domain packs with verdict tiers and sample messages**
- [x] **Nine Indian audience presets and a custom-audience generator**
- [x] **Channel-aware social graph (WhatsApp, SMS, social feed, call)**
- [x] **Hybrid reaction model (0.6 LLM + 0.4 rules) with enforced axioms**
- [x] **Multi-wave cascade with decay, edge affinity and community immunity**
- [x] **R₀, reach, act fraction, time to peak and verdict tiers**
- [x] **Cohort heatmap and ranked defensive recommendations**
- [x] **Compare Interventions with 20-seed Monte Carlo and P10 to P90 ranges**
- [x] **Community Mood layer with 5-day decay**
- [x] **Image upload with a vision-capable local model**
- [x] **Demo mode (offline) and Live mode (Ollama) with SSE progress**
- [x] **Safety layer and Responsible Use Policy**
- [x] **Pytest suite for models and health check**
- [ ] **Hosted deployment** *(not deployed; runs locally)*
- [ ] **Gurugram data layers (yearly structure, quarterly surveys, live mood feeds)** *(Roadmap)*
- [ ] **Message Checker with trusted registry** *(Roadmap)*
- [ ] **Instagram and Reels module, care funnel, equity gap, messenger planner** *(Roadmap)*
- [ ] **Calibration against real campaign outcomes** *(Roadmap)*

---

## 🔮 Future Scope & Extension Paths

1. **Real data layers for a city (Gurugram first):** a yearly *structure* layer from Census and ward data, a quarterly *behaviour* layer from consented surveys and field interviews, and a 2 to 3 day *mood* layer from aggregate, legitimate signals.
2. **Calibration loop:** compare predictions with real campaign outcomes (attendance, platform insights) and refit the model constants.
3. **Message Checker:** verify sender, organisation and links against a curated trusted registry and flag, never guess, with sources shown.
4. **Platform modules:** an Instagram and Reels spread module, plus care-funnel, equity-gap and best-messenger views for health and civic campaigns.
5. **Languages and access:** Hindi and regional-language UI and outputs, and a hosted demo mode.
6. **Human validation:** replicate the validation approach used in recent LLM social-simulation research, comparing synthetic agents with real survey participants.

---

## 🔗 Related Work & References

Persona builds on ideas from existing research and tools. Our difference is the focus on community-level message testing with trusted messengers, defensive comparison of interventions, and a fully offline workflow.

* **Simulating Rumor Spreading in Social Networks using LLM Agents:** [https://arxiv.org/abs/2502.01450](https://arxiv.org/abs/2502.01450)
* **OASIS: Open Agent Social Interaction Simulations with One Million Agents:** [https://arxiv.org/abs/2411.11581](https://arxiv.org/abs/2411.11581) · [https://github.com/camel-ai/oasis](https://github.com/camel-ai/oasis)
* **MOSAIC: Modeling Social AI for Content Dissemination and Regulation:** [https://arxiv.org/html/2504.07830v2](https://arxiv.org/html/2504.07830v2)
* **WHO EARS (social listening):** [https://www.who.int/news-room/feature-stories/detail/who-launches-pilot-of-ai-powered-public-access-social-listening-tool](https://www.who.int/news-room/feature-stories/detail/who-launches-pilot-of-ai-powered-public-access-social-listening-tool)
* **FastAPI:** [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
* **NetworkX:** [https://networkx.org/](https://networkx.org/)
* **D3.js:** [https://d3js.org/](https://d3js.org/)
* **Ollama:** [https://ollama.com/](https://ollama.com/)

---

## 👨‍💻 Team

**Team Monaders** · Team Leader: **Anuj Gupta**
Built for **Build 2036** (TiE Global Summit 2026 Indore × Hack2Skill), Domain 1: Applied AI & Agentic Intelligence.
