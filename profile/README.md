# zk0.bot

**Open-source federated learning for robot arms.**

zk0 is a decentralized learning factory: independent operators run robot arms
(SO-101 class) in their own spaces, record demonstrations on their own disks,
and train **one shared model** together. Only model updates move between
nodes — raw data never leaves the operator's machine.

## How the factory works

1. **Ingest** — operators and contributors record and contribute episodes
   (LeRobot format). Every episode is individually certified before it can
   train or evaluate anything.
2. **Sim** — certified episodes get physics twins and task scenes in MuJoCo,
   so skills are tested in simulation before they are trusted on hardware.
3. **Train** — nodes train the shared model on their private data and
   contribute updates; proposers and validators keep the process honest.
4. **Evaluate** — progress is measured on held-out tasks with recorded,
   reproducible scoring. Claims are verified, not vibes.

The operating manual for all of it is the
[factory playbook](https://github.com/zk0bot/zk0/tree/main/factory-playbook)
in the main repository.

## Get involved

- **Node operators** — run an arm, record data, train and validate.
  Node operation rolls out in stages; the playbook describes the path.
- **Data contributors** — record and certify demonstrations.
- **Sim contributors** — build twins, scenes, and task solutions.
- **Evaluators** — verify results and audit claims.

Start at the main repository: **[zk0bot/zk0](https://github.com/zk0bot/zk0)** —
its root `AGENTS.md` onboards human and AI-agent contributors alike.

## Ecosystem Repo Map

**Platform split:** **GitHub** = code, plugins, CI, website · **Hugging Face** = data, weights, sim assets, asset index, bench status. Neither `sim-only` assets nor `internal-bench` status establishes real-world validation.

Full cross-org navigation map (note: merges after `zk0bot/zk0#185`): **[`docs/REPO_MAP.md`](https://github.com/zk0bot/zk0/blob/main/docs/REPO_MAP.md)**.

### GitHub (`github.com/zk0bot`)
- **Code, FL, 3T OODA tooling, specs & agent skills:** [`zk0bot/zk0`](https://github.com/zk0bot/zk0) (`src/`, `sim/`, `ooda/`, `plugins/zk0-operator/`, `docs/3t-ooda/`)
- **TX-101 hardware design & sim verification (decoupled):** [`zk0bot/tx-101`](https://github.com/zk0bot/tx-101)
- **Web app (`zk0.bot`):** [`zk0bot/zk0-web`](https://github.com/zk0bot/zk0-web)
- **Legacy archived humanoid project:** [`zk0bot/zk0-embryo-2024`](https://github.com/zk0bot/zk0-embryo-2024) (archived)

### Hugging Face (`huggingface.co/zk0bot`)
- **3T OODA Loop & Asset Index (pinned collection):** [`zk0 3T OODA Loop & Asset Index`](https://huggingface.co/collections/zk0bot/zk0-3t-ooda-loop-and-asset-index-6b343e24daaf55866fc4dfd4) — leads with [`zk0bot/3t-ooda-assets`](https://huggingface.co/datasets/zk0bot/3t-ooda-assets) (`sim-only` assets & embeddings, `internal-bench` 2×/day live bench status)
- **Simulation Assets collection (`sim-only`):** [`zk0 Simulation Assets`](https://huggingface.co/collections/zk0bot/zk0-simulation-assets)
- **Certified Real-World Episodes collection:** [`zk0 Certified Real-World Episodes`](https://huggingface.co/collections/zk0bot/zk0-certified-real-world-episodes-6b172171ed8b98cd7d928b92)
- **Harness Records & Metadata collection (`internal-bench`):** [`zk0 Harness Records & Metadata`](https://huggingface.co/collections/zk0bot/zk0-harness-records-and-metadata-6b172172607c3c0b24abd1ec)
- **Models:** shipped SmolVLA checkpoint [`ivelin/zk0-smolvla-fl`](https://huggingface.co/ivelin/zk0-smolvla-fl) · all org models [`huggingface.co/zk0bot/models`](https://huggingface.co/zk0bot/models)
- **Historical SO-101 & LeRobot v3 archive:** [`zk0bot/so101-popos-community-v3`](https://huggingface.co/datasets/zk0bot/so101-popos-community-v3) (frozen archive)

## Elsewhere

- Website: [zk0.bot](https://zk0.bot)
- Datasets and models: [huggingface.co/zk0bot](https://huggingface.co/zk0bot)
