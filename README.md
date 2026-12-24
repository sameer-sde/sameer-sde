<div align="center">

<img alt="Sameer Ahmed: Software Engineer, Systems Builder, Open Source" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=Sameer%20Ahmed&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineer%20%7C%20Systems%20Builder%20%7C%20Open%20Source&descAlignY=58&descSize=20&descColor=a78bfa" width="100%"/>

[![Portfolio](https://img.shields.io/badge/Portfolio-FF4500?style=for-the-badge&logo=google-chrome&logoColor=white)](https://portfolio-chi-two-1deo18r4x1.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sameer-ahmed-profile)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/SameerAhmedDev/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ameersameer252@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white)](https://instagram.com/__sameer__ahmed_)
[![Twitter](https://img.shields.io/badge/Twitter-%231DA1F2.svg?style=for-the-badge&logo=Twitter&logoColor=white)](https://x.com/__sameer_ahmed)

</div>

## 👋 About me

<img align="right" alt="Coding" width="340" src="https://cdn.dribbble.com/users/1162077/screenshots/3848914/programmer.gif"/>

**I build and test the systems underneath AI: LLM serving, caching and distributed infrastructure.**

- 🎓 3rd-year Computer Science student at Osmania University, Hyderabad (2024–2028)
- 🔬 Independently found **2 real bugs in LMCache** with my own testing tool, Phantom
- 📦 Published a Python package: `pip install phantom-kv`
- 📄 Wrote 2 technical papers, on LLM cache testing and on quantization, with a third on crash recovery in draft
- 🛒 Founder of **[Flock](https://www.flockgrocery.in)**, group grocery buying for housing societies
- 🤝 **Open to software engineering internships**

<br clear="right"/>

## 📌 Results, with proof

Every number links to the place where you can check it.

| Result | Project | Proof |
|---|---|---|
| **2 real bugs** found in LMCache, and both proposed fixes tested | Phantom | [Comment on #6106](https://github.com/LMCache/LMCache/pull/6106#issuecomment-6950649098) · [Comment on #6540](https://github.com/LMCache/LMCache/pull/6540#issuecomment-6950628749) |
| **180 answers** interrupted by real crashes and freezes, **0 changed** | Revenant | [Results](https://github.com/sameer-sde/revenant#results-at-a-glance) · [Crash test](https://github.com/sameer-sde/revenant/blob/main/router/crash_test.py) |
| **48K requests/s** with varied inputs, **71K** when cached | Sentinel | [Benchmark report](https://github.com/sameer-sde/sentinel/blob/main/bench/RESULTS.md) |
| **+61% throughput**, from 11,657 to 18,769 requests/s | Rate Limiter | [Before](https://github.com/sameer-sde/ratelimit/blob/main/benchmarks/results_before_tuning.txt) · [After](https://github.com/sameer-sde/ratelimit/blob/main/benchmarks/results_after_tuning.txt) |
| **105 of 105** corrupted claims stopped | Leadline | [Evaluation](https://github.com/sameer-sde/leadline/tree/main/eval) |
| **0.98 recall@10** on 1,000 vectors | Vektr | [Test code](https://github.com/sameer-sde/vektr/blob/main/src/test/java/com/vektr/index/HnswIndexTest.java) |
| **20 of 20** leader failovers recovered, 195 ms on average | RaftKV | [Benchmark code](https://github.com/sameer-sde/raftKv/blob/main/tests/benchmark.py) |
| **360 runs** comparing LLM quantization | Benchmark study | [Paper](https://github.com/sameer-sde/llm-quantization-benchmark/blob/main/quantization_apple_silicon_paper.pdf) · [Raw data](https://github.com/sameer-sde/llm-quantization-benchmark/blob/main/results.csv) |

---

## 🏆 Featured projects

### 🔬 1. [Phantom](https://github.com/sameer-sde/phantom-kv): finds data leaks in LLM serving caches

[![CI](https://github.com/sameer-sde/phantom-kv/actions/workflows/ci.yml/badge.svg)](https://github.com/sameer-sde/phantom-kv/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/phantom-kv)](https://pypi.org/project/phantom-kv/) `Python` `vLLM` `LMCache` `GitHub Actions`

**The problem.** LLM servers save GPU memory by sharing cached data between users. If the bookkeeping goes wrong, nothing crashes. One user can silently receive output built from another user's data.

**What I built.** A fake model with no weights that runs inside the real, unmodified server. It writes a tag into every cache slot saying who wrote it, so any wrong read is caught exactly. It needs no GPU.

| What I measured | Result |
|---|---|
| Real bugs found in LMCache | **2**: missed server restarts, and locks leaked by cancelled requests |
| Faults caught in transfers between two vLLM engines | 115 to 199 of 200 runs, depending on the fault |
| False alarms on unmodified vLLM and LMCache | **0** (one early alarm was a bug in my own test code, now fixed) |
| Shrinking a failure to its smallest form | 41 events down to 7 |

Both bugs had already been reported upstream. Phantom found them independently, and I tested the open fixes and posted the evidence.

📄 [Paper](https://github.com/sameer-sde/phantom-kv/blob/main/docs/paper/phantom.pdf) · ✍️ [Blog post](https://github.com/sameer-sde/phantom-kv/blob/main/docs/blog/phantom.md) · 📦 [PyPI](https://pypi.org/project/phantom-kv/) · 💻 [Code](https://github.com/sameer-sde/phantom-kv)

---

### 👻 2. [Revenant](https://github.com/sameer-sde/revenant): does an LLM's answer survive a server crash?

[![CI](https://github.com/sameer-sde/revenant/actions/workflows/ci.yml/badge.svg)](https://github.com/sameer-sde/revenant/actions/workflows/ci.yml) `C++` `Go` `Python` `MLX`

<img src="https://raw.githubusercontent.com/sameer-sde/revenant/main/docs/demo.gif" alt="Worker 1 is killed in the middle of an answer and worker 2 finishes it" width="100%"/>

*Worker 1 is killed after 100 tokens. Worker 2 continues 0.5 seconds later, and the finished answer matches one with no crash.*

**The problem.** When an LLM server dies mid-answer, another one can rebuild its memory and continue. But tiny rounding differences can send the answer down another path, with no error to show for it.

**What I built.** A C++ engine and a Go router that keep answers exact when a worker is killed or frozen, or when the router itself dies. The key is keeping the shape of the computation the same: moved to a different batch, even a perfect copy of the lost state changed 42 of 60 answers.

**What I learned.** Simulated crashes exposed a real bug in my own design: two requests with the same key could share a cache. I fixed it, then planted six bugs on purpose to check that the simulation would catch them. It caught all six.

| What I measured | Result |
|---|---|
| Answers cut off by really killing or freezing workers and the router | **180, with 0 changed** |
| Simulated crashes, over 9,000 scenarios | **49,362 answers, 0 wrong** |
| The same idea on an NVIDIA T4 | One-by-one replay changed **0 of 20** answers, one-pass recovery 5 of 20 |
| Median pause for answers of up to 400 tokens | **7.7 s down to 1.3 s** with cache copies on a standby |
| Answers changed by the simple one-pass recovery | 47 of 76, which is why the method matters |
| Tests | 215 in Python |

💻 [Code](https://github.com/sameer-sde/revenant) · 📄 [Paper (draft)](https://github.com/sameer-sde/revenant/blob/main/docs/paper/revenant.pdf) · 🎬 [Router crash demo](https://github.com/sameer-sde/revenant/blob/main/docs/demo_router.gif) · 📐 [Design](https://github.com/sameer-sde/revenant/blob/main/docs/DESIGN.md) · 📓 [Dev log](https://github.com/sameer-sde/revenant/blob/main/docs/DEVLOG.md)

---

### 🛡️ 3. [Sentinel](https://github.com/sameer-sde/sentinel): real-time fraud detection

`Go` `Python` `XGBoost` `ONNX` `Prometheus` `React`

<img src="https://raw.githubusercontent.com/sameer-sde/sentinel/main/dashboard/screenshots/dashboard-live.png" alt="Sentinel dashboard showing live traffic, A/B test controls and drift detection" width="100%"/>

*The live dashboard during an A/B test, with drift detection flagging changed inputs.*

**What I built.** A fraud model trained in Python on 284,000 card transactions and served in Go. The server groups requests into batches, caches repeats, swaps models without downtime, splits traffic between two models and warns when incoming data changes.

| Load test (200 users, one MacBook Air) | Requests/s | p95 latency | Errors |
|---|---|---|---|
| Every request different | **48,203** | 5.20 ms | 0 |
| 80% repeated | **53,636** | 5.46 ms | 0 |
| All repeated, served from cache | **71,483** | 3.88 ms | 0 |

The model reaches **86% recall and 74% precision** on held-out data.

💻 [Server](https://github.com/sameer-sde/sentinel) · 🖥️ [Dashboard code](https://github.com/sameer-sde/sentinel-dashboard) · 📊 [Benchmark report](https://github.com/sameer-sde/sentinel/blob/main/bench/RESULTS.md)

---

### ⚡ 4. [Distributed Rate Limiter](https://github.com/sameer-sde/ratelimit)

`Go` `Redis` `Lua` `Docker` `React`

<img src="https://raw.githubusercontent.com/sameer-sde/ratelimit/main/docs/images/load-test.png" alt="Rate limiter dashboard: 1,000 requests sent, 100 allowed, 900 denied" width="100%"/>

*1,000 requests against a limit of 100: exactly 100 allowed and 900 denied.*

**What I built.** Four rate limiting algorithms (fixed window, sliding log, sliding counter and token bucket). Each runs as one atomic Lua script, so two requests can't slip through together. Keys are spread over three Redis shards with a consistent hash ring.

**What I learned.** The slow part was the default 10-connection Redis pool. I measured, tuned and measured again:

| | Before | After | Change |
|---|---|---|---|
| Requests/s | 11,657 | **18,769** | **+61%** |
| p95 latency | 28.08 ms | **15.93 ms** | **-43%** |

💻 [Server](https://github.com/sameer-sde/ratelimit) · 🖥️ [Dashboard code](https://github.com/sameer-sde/ratelimit-dashboard) · ✍️ [Article on atomic Lua](https://github.com/sameer-sde/ratelimit/blob/main/blog/lua-atomic-rate-limiter.md)

---

### 🏗️ 5. [Leadline](https://github.com/sameer-sde/leadline): an AI agent that cites every number

[![tests](https://github.com/sameer-sde/leadline/actions/workflows/tests.yml/badge.svg)](https://github.com/sameer-sde/leadline/actions/workflows/tests.yml) `Python` `Gemini` `MCP`

[<img src="https://raw.githubusercontent.com/sameer-sde/leadline/main/docs/banner.png" alt="Leadline: the latest safe day to order long-lead equipment" width="100%"/>](https://youtu.be/bxzKSafjegQ)

**What we built (team of four).** An agent that reads vendor quotes and equipment manuals, then works out the latest safe day to order data center equipment and what waiting costs. Each value is checked against the exact sentence in the source PDF before it is used. If something isn't supported, it says so. Built for the Kaya AI Grand Challenge.

| What I measured | Result |
|---|---|
| Wrong values, on 7 real documents and 39 hand-checked facts | **0** (the model alone gave 2) |
| Deliberately corrupted claims stopped | **105 of 105** |
| Cost and time per document | about $0.0035 and 4.4 s |

▶️ [4-minute demo](https://youtu.be/bxzKSafjegQ) · 💻 [Code](https://github.com/sameer-sde/leadline) · 🏆 [Devpost](https://devpost.com/software/leadline-procurement-timing-intelligence-for-data-centers)

---

### 🔍 6. [Vektr](https://github.com/sameer-sde/vektr): search engine with a vector index written from scratch

`Java` `Python` `HNSW` `BM25`

<img src="https://raw.githubusercontent.com/sameer-sde/vektr/main/docs/images/search-results.png" alt="Vektr search results for the difference between BERT and GPT" width="100%"/>

*A search across 31 Wikipedia articles.*

**What I built.** The HNSW index, the same family of algorithm many vector databases use, written in Java without a vector library. It combines search by meaning with keyword search and saves its index safely to disk. It finds **98% of the true top 10 results** on 1,000 test vectors.

💻 [Code](https://github.com/sameer-sde/vektr) · 📊 [Benchmarks](https://github.com/sameer-sde/vektr/blob/main/benchmarks/RESULTS.md)

---

### 🔀 7. [RaftKV](https://github.com/sameer-sde/raftKv): a database that survives losing its leader

`Python` `Raft` `No dependencies`

| Healthy: n1 leads | n1 killed: n3 takes over |
|---|---|
| <img src="https://raw.githubusercontent.com/sameer-sde/raftKv/main/dashboard/screenshots/healthy-cluster.png" alt="Three healthy nodes with n1 as leader" width="100%"/> | <img src="https://raw.githubusercontent.com/sameer-sde/raftKv/main/dashboard/screenshots/leader-failover.png" alt="n1 offline and n3 elected as the new leader" width="100%"/> |

**What I built.** The Raft consensus algorithm from the original paper: leader election, log replication and crash-safe storage. Three nodes agree on every write, so data survives when one dies.

**What I learned.** Killing nodes on purpose exposed a lock held during network calls, which could stall elections for over 3 seconds. After the fix, a new leader takes over in **195 ms on average**, in 20 of 20 trials.

💻 [Code](https://github.com/sameer-sde/raftKv) · 🧪 [Fault-injection tests](https://github.com/sameer-sde/raftKv/blob/main/tests/fault_injection.py)

---

### 🍎 8. [LLM quantization benchmark](https://github.com/sameer-sde/llm-quantization-benchmark)

`Python` `MLX` `llama.cpp` `LaTeX`

<div align="center">

<img src="https://raw.githubusercontent.com/sameer-sde/llm-quantization-benchmark/main/figures/fig1_speed_comparison.png" alt="MLX is faster than llama.cpp on all three models tested" width="75%"/>

</div>

360 automated runs over 3 models on an Apple M4. **MLX was 17–64% faster** than llama.cpp. 8-bit models passed all 90 accuracy checks, while 4-bit models scored 80–93%.

📄 [Paper](https://github.com/sameer-sde/llm-quantization-benchmark/blob/main/quantization_apple_silicon_paper.pdf) · 📊 [Raw data](https://github.com/sameer-sde/llm-quantization-benchmark/blob/main/results.csv)

---

## 🤖 AI apps and hackathons

### 🗣️ [Sarkari Saathi](https://github.com/sameer-sde/sarkari-saathi): find government support by speaking

<img src="https://raw.githubusercontent.com/sameer-sde/sarkari-saathi/main/docs/screenshots/results-desktop.png" alt="Sarkari Saathi showing four likely schemes and the next steps" width="100%"/>

A voice assistant that helps people in Telangana find welfare schemes in **Telugu, Hindi or English**. It shows the official rule behind each answer and what to do next. Built for the Scaler × Wispr Flow hackathon.

| Project | What it does | Built with |
|---|---|---|
| ✋ [Thehro](https://github.com/sameer-sde/thehro) | Notices when a bank customer is paying under pressure from a scam caller, and holds only that payment. I led a team of three at the RAKSHAM hackathon (IIT Delhi × Amazon). [Demo video](https://github.com/sameer-sde/thehro/blob/main/docs/Thehro_demo.mp4) | Kotlin, FastAPI, scikit-learn |
| 📝 [Meeting Agent](https://github.com/sameer-sde/meeting-agent) | Joins Teams and Meet calls, understands Hindi, Telugu and English, and emails a report about 2 minutes after the call. [Live](https://meeting-agent-alpha.vercel.app) | Python, Flask, Gemini |
| 🧠 [NexusNews](https://github.com/sameer-sde/nexusnews) | AI news intelligence dashboard | React, Claude |
| 🔰 [GlobalPD](https://github.com/sameer-sde/globalpd) | Demo operations platform for police teams, with 18 pages | React, Claude |
| 🕯️ [Deadline Detective](https://github.com/sameer-sde/deadline-detective) | 1920s murder mystery where you question AI suspects | React, Claude |
| 🥕 [StreetMart](https://github.com/sameer-sde/streetmart) | Marketplace for local vegetable vendors in 10 languages | React, PWA |

## 🚀 Startup

**[Flock](https://www.flockgrocery.in)** (founder, launching soon): families in a housing society order groceries together, and prices drop as more flats join. Built with React, Supabase and PostgreSQL. [Try the demo](https://www.flockgrocery.in).

## 🌟 Open source

| Project | What I did | Status |
|---|---|---|
| [vLLM #54832](https://github.com/vllm-project/vllm/pull/54832) | Added LoRA token counts for Phi-4-multimodal's vision and audio towers, with tests | 🟡 In review |
| [LangChain4j #5341](https://github.com/langchain4j/langchain4j/pull/5341) | Removes repeated text when retrieved segments overlap, with 9 tests | 🟡 In review |
| [Cruise Control #2377](https://github.com/cruise-control-for-kafka/cruise-control/pull/2377) | Added missing mock verification to unit tests | 🟡 In review |
| [LMCache #6540](https://github.com/LMCache/LMCache/pull/6540#issuecomment-6950628749) and [#6106](https://github.com/LMCache/LMCache/pull/6106#issuecomment-6950649098) | Tested other contributors' fixes and posted before-and-after results | 💬 Evidence posted |

## 🛠️ Tech stack

<div align="center">

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

**Systems**

![Redis](https://img.shields.io/badge/Redis-DD0031?style=for-the-badge&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white)

**AI and ML**

![vLLM](https://img.shields.io/badge/vLLM-4B32C3?style=for-the-badge&logo=vllm&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-1E88E5?style=for-the-badge&logoColor=white) ![scikit learn](https://img.shields.io/badge/scikit%20learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

## 📊 GitHub and LeetCode

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=sameer-sde&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sameer-sde&layout=compact&theme=tokyonight&hide_border=true" height="165" alt="Most used languages"/>

[![LeetCode stats](https://leetcard.jacoblin.cool/SameerAhmedDev?theme=dark&font=Karma&ext=contest)](https://leetcode.com/u/SameerAhmedDev/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sameer-sde/sameer-sde/output/github-snake-dark.svg"/>
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/sameer-sde/sameer-sde/output/github-snake.svg"/>
</picture>

</div>

## 📬 Contact

I'm looking for a **software engineering internship** in backend, infrastructure or ML systems. The best way to reach me is [email](mailto:ameersameer252@gmail.com) or [LinkedIn](https://linkedin.com/in/sameer-ahmed-profile).

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=100&section=footer" width="100%" alt=""/>

</div>
