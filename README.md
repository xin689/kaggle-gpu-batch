# Kaggle GPU Batch Jobs

An agent skill for running batch GPU jobs on Kaggle without the usual
self-inflicted failures: correctly packaged datasets, patient dispatch and
polling, output verification before declaring success, and a planned CPU
fallback when the queue wins.

## 中文简介

Kaggle GPU 批量任务技能：把模型权重正确打包成数据集、派发 kernel、
耐心轮询到完成、核验输出再报成功，排队超时则按计划切 CPU 兜底。
沉淀的是真实踩过的坑——zip 多套一层目录、数据集挂载加载极慢、
后台看守超时后任务无人盯、脚本报成功但产物其实没写出来。

## Features

- **Dataset packaging rules** — model and weight files at the root of the
  archive with no extra folder level; list the zip contents after building
  and confirm each expected path appears exactly once; keep a second copy
  of large weights outside Kaggle; record the mounted dataset version for
  reproducibility.
- **Dispatch and polling discipline** — treat dataset mounts as slow by
  default (observed load times from seconds to over an hour for the same
  kind of dataset); poll long jobs about every 20 minutes and keep the
  polling loop alive for queue plus run time; a peak-time queue past
  roughly 40 minutes is a signal to check the fallback, not proof of
  failure.
- **Output verification** — read the kernel log for the completion marker
  and output file size before calling a job done; check every step wrote
  its expected file (a script once reported success while a step had
  silently failed); compare output size and dimensions against the input;
  rerun only the failed step, not the whole job.
- **Fallback planning** — CPU fallback only after the queue has genuinely
  timed out; report queue time, processing time and final output size so
  the next run can plan around them.
- **Batch shaping** — split large batches before they hit session limits;
  smoke-test with a small job whenever the dataset layout changes; GPU for
  batches, CPU for single items.

## Install / Usage

This is an agent skill (a `SKILL.md` playbook), meant to be loaded by an
AI agent with access to the Kaggle API.

1. Copy `SKILL.md` (and `skill.yaml` if your skill system uses it) into
   your agent's skills directory.
2. Configure your own Kaggle API credentials through your agent's normal
   credential flow — this repository contains no credentials and no
   account-specific configuration.
3. Ask the agent to package the dataset, dispatch the kernel, poll it to
   completion, and verify outputs following the playbook.

## Repository structure

```
.
├── SKILL.md      # the full batch-job playbook
├── skill.yaml    # skill metadata (name, title, description, category)
├── LICENSE
└── .gitignore
```

## Roadmap

- Dataset-packaging checklist script (root-layout and duplicate-path check).
- Polling-loop template with queue/run phase reporting.
- Output-verification manifest format (expected files, sizes, dimensions).

## Contributing

Issues and pull requests are welcome — especially new failure modes
(mount behaviour, session limits, silent step failures) with the check
that catches them.

## License

MIT — see [LICENSE](LICENSE).
