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
- 🛒 Founder of **[Flock](https://www.flockgrocery.in)**, group grocery buying for housing societies
- 🤝 **Open to software engineering internships**

<br clear="right"/>

## 🏆 Selected work

### [Phantom](https://github.com/sameer-sde/phantom-kv): finds data leaks in LLM serving caches
`Python` `vLLM` `LMCache` · [PyPI](https://pypi.org/project/phantom-kv/) · [Paper](https://github.com/sameer-sde/phantom-kv/blob/main/docs/paper/phantom.pdf) · [Blog post](https://github.com/sameer-sde/phantom-kv/blob/main/docs/blog/phantom.md)

LLM servers share memory between users, and a bookkeeping bug there can silently give one user another user's data. Phantom catches these bugs exactly, on a laptop, with no GPU.
- Independently reproduced **2 real bugs in LMCache** and tested both proposed fixes upstream ([#6106](https://github.com/LMCache/LMCache/pull/6106#issuecomment-6950649098), [#6540](https://github.com/LMCache/LMCache/pull/6540#issuecomment-6950628749))
- Any failure replays from one seed and shrinks automatically (one went from 41 events to 7)

### [Revenant](https://github.com/sameer-sde/revenant): does an LLM's answer survive a server crash?
`C++` `Go` `Python` `MLX`

A serving cluster that keeps answering when its workers die, and a study of whether the recovered answer is the same one.
- **180 answers interrupted** by killing or freezing real processes, **0 changed**
- Median pause cut from **7.7 s to 1.3 s** by keeping cache copies on a standby

### [Sentinel](https://github.com/sameer-sde/sentinel): real-time fraud detection serving
`Go` `Python` `XGBoost` `ONNX` `Prometheus`

Trains in Python and serves in Go, with request batching, A/B routing, model hot-swap and drift detection.
- **48K requests/s** with varied inputs and **71K** when cached, p95 under 6 ms, 0 errors in 7.8M requests ([method](https://github.com/sameer-sde/sentinel/blob/main/bench/RESULTS.md), one laptop)

### [Distributed Rate Limiter](https://github.com/sameer-sde/ratelimit)
`Go` `Redis` `Lua` `Docker`

Four algorithms made atomic with Lua, over three Redis shards on a consistent hash ring.
- Found the connection pool bottleneck and raised throughput **61%, to 18,769 requests/s**

### [Leadline](https://github.com/sameer-sde/leadline): procurement agent that cites every number
`Python` `Gemini` `MCP` · [4-minute demo](https://youtu.be/bxzKSafjegQ)

Reads vendor quotes and manuals to find the latest safe day to order data center equipment.
- **0 wrong values** in its evaluation, and **105 of 105** deliberately corrupted claims stopped

## 🚀 More projects

| Project | What it is | Built with |
|---|---|---|
| [Vektr](https://github.com/sameer-sde/vektr) | Search engine with an HNSW vector index written from scratch; recall@10 of 0.98 on 1,000 vectors | Java, Python |
| [RaftKV](https://github.com/sameer-sde/raftKv) | Key-value store on my own Raft implementation, with fault-injection tests | Python |
| [LLM quantization benchmark](https://github.com/sameer-sde/llm-quantization-benchmark) | 360-run study of MLX and llama.cpp on Apple Silicon, with [paper](https://github.com/sameer-sde/llm-quantization-benchmark/blob/main/quantization_apple_silicon_paper.pdf) | Python |
| [Sarkari Saathi](https://github.com/sameer-sde/sarkari-saathi) | Voice assistant for finding welfare schemes in Telugu, Hindi or English | JavaScript |
| [Thehro](https://github.com/sameer-sde/thehro) | Detects bank payments made under pressure from scam callers; hackathon team lead | Kotlin, Python |
| [Flock](https://www.flockgrocery.in) | Group grocery buying for housing societies; founder, launching soon | React, Supabase |

## 🌟 Open source

Pull requests under review:

- **[vLLM #54832](https://github.com/vllm-project/vllm/pull/54832)**: LoRA token counts for Phi-4-multimodal's vision and audio towers
- **[LangChain4j #5341](https://github.com/langchain4j/langchain4j/pull/5341)**: removes repeated text when retrieved segments overlap
- **[Cruise Control #2377](https://github.com/cruise-control-for-kafka/cruise-control/pull/2377)**: adds missing mock verification to unit tests

## 🛠️ Tools I work with

**Languages:** Go, Python, Java, C++, JavaScript  
**Systems:** Redis, Docker, PostgreSQL, Prometheus, GitHub Actions  
**ML serving:** vLLM, LMCache, ONNX Runtime, MLX, XGBoost

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=100&section=footer" width="100%" alt=""/>

</div>
