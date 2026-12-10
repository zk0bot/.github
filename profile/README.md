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

## Elsewhere

- Website: [zk0.bot](https://zk0.bot)
- Datasets and models: [huggingface.co/zk0bot](https://huggingface.co/zk0bot)
