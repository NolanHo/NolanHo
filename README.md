# Nolan Ho (NolanHo)

**RL & Post-Training Researcher — working at the intersection of long-context RL, continual learning, and large-scale multi-LoRA systems.**

Research Scientist @ [Mind Lab](https://macaron.im/mindlab) ([MindLab-Research](https://github.com/MindLab-Research)) · ex-SRE @ [DeepSeek](https://github.com/deepseek-ai), storage @ [ByteDance / Volcengine](https://github.com/bytedance) · Co-founder @ [NoEdgeAI / Doc2X](https://github.com/NoEdgeAI) (MiraclePlus '23 Fall) · Cryptography @ [HUST](https://www.hust.edu.cn)

> Treading stars to exhaust the Truth.

**Links** — [axi.moe](https://axi.moe) · [X (@KuJyo_SERIAS)](https://x.com/KuJyo_SERIAS) · [Google Scholar](https://scholar.google.com/citations?user=LsbBsqcAAAAJ) · [Email](mailto:kujyo.eia.serias@gmail.com) · WeChat `Nolan-Ho`

---

## 📄 Selected Research

Working on **RL post-training and continual learning at scale** at Mind Lab — building the training, serving, and harness infrastructure behind 2M+ token long-context RL, self-improving agents, and million-policy LoRA systems.

### RL & Continual Learning

- **[Macaron-V1: Towards Open Continual Learning with Self-Improvement and Mixture-of-LoRA](https://arxiv.org/abs/2608.09819)** (2026) — Open agent-model family exploring continual post-deployment learning with self-improvement and Mixture-of-LoRA co-design.
- **[LongStraw: Long-Context RL Beyond 2M Tokens under a Fixed GPU Budget](https://arxiv.org/abs/2607.14952)** (2026) — Objective- and architecture-aware systems enabling ultra-long-context RL training under fixed GPU memory budgets.

### Multi-Policy Post-Training & PEFT Scaling

- **[Multi-LoRA Training: Synchronization Is All Devices Don't Need](https://arxiv.org/abs/2612.15016)** (2026) — *MintZero*: asynchronous multi-LoRA training that removes inter-GPU collective barriers via one-sided frozen-base reads, host-offloaded adapter updates, and dynamic work-stealing.
- **[MinT: Managed Infrastructure for Training and Serving Millions of LLMs](https://arxiv.org/abs/2605.13779)** (2026) — Managed infrastructure for post-training and online serving across millions of concurrent LoRA policies over shared base models.
- **[On the Scaling of PEFT: Towards Million Personal Models of Trillion Parameters](https://arxiv.org/abs/2606.02437)** (2026) — Treating lightweight trainable adapters as persistent personal state atop trillion-parameter foundation models.
- **[Scaling Parameter-Efficient Fine-Tuning for Brain Encoding](https://arxiv.org/abs/2610.26802)** (2026) — Scaling PEFT adapters over pretrained multimodal backbones for neural response prediction.

Full list → [Google Scholar](https://scholar.google.com/citations?user=LsbBsqcAAAAJ)

---

## 🔧 Selected Engineering & Open Source

**[dsh-kagari](https://github.com/NolanHo/dsh-kagari)** · TypeScript + Rust

Multi-agent harness, cross-runtime subagent bridge, and extension suite for DeepSeek Harness (DSH). Built for practical model-harness workflows: concurrent role-based subagent orchestration, cross-runtime delegation (Codex, OMP, etc.), a Rust out-of-process execution supervisor, and layered session/memory plugins.

**[pegainfer](https://github.com/pegainfer-project/pegainfer)** · Rust + CUDA

Pure Rust + CUDA LLM inference engine with zero Python runtime in production. Contributed the Qwen3 LoRA serving path: request-level adapters, tensor-parallel adapter loading, mixed LoRA batching, and vLLM-compatible router extensions.

**[DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)** · TypeScript

Extensible agent workspace sidebar where third-party extensions register first-class pages alongside file editing, terminal, Git, and sub-agent views. Active contributor across core sidebar features and companion plugins.

**Upstream contributions** — [vLLM](https://github.com/vllm-project/vllm) · [Curvine](https://github.com/CurvineIO/curvine) (CNCF Sandbox) · [TileLang](https://github.com/tile-ai/tilelang)

---

## 🔥 Spirit

<p align="center">
  <img src="megumin.webp" alt="Megumin — one spell, one path" width="200" />
</p>

Megumin poured her whole life into a single spell, explosion, and refused to diversify. Same instinct here: pick one system, take it apart to the last layer, make it run reliably.

> *何か成す者とは歩み続ける愚者である、成せぬ者とは歩めを止めた賢者である*
>
> "成一事者，矢志不渝之愚者；毁一事者，停滞不前之贤者"
>
> <sub>—— ロクでなし魔術講師と禁忌教典</sub>

<details>
<summary>💥 Explosion Chant</summary>

*黒より黒く　闇より暗き漆黒に* — 比黑色还要黑，暗之漆黑

*我が深紅の混淆を望みたもう* — 融合著我之真红吧

*覚醒のとき来たれり* — 觉醒的时刻已经到来

*無謬の境界に落ちし理* — 坠入无谬之境界

*無行の歪みとなりて* — 形成无形之扭曲

*現出せよ！* — 出现吧！

**Explosion!!**

</details>

---

## 📈 GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="stats/snake-dark.svg" />
    <img src="stats/snake-light.svg" alt="Contribution snake" width="100%" />
  </picture>
</p>

<details>
<summary>Stats card &amp; 3D contribution graph</summary>

<p align="center">
  <img src="stats/insight.svg" alt="NolanHo stats card" width="100%" />
</p>

<p align="center">
  <img src="profile-3d-contrib/profile-night-rainbow.svg" alt="3D contribution graph" width="100%" />
</p>

</details>
