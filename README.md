# templates

Notes and guides for building one-click **Railway marketplace templates** that wrap upstream open-source projects.

- [RAILWAY_TEMPLATES_GUIDE.md](RAILWAY_TEMPLATES_GUIDE.md): the complete playbook, from investigating an upstream project to a published and verified template, with the platform facts, component patterns and the gotcha catalogue collected while building twenty-eight templates (cognee, Multica, Fabric, LongMemory, projectmem, gortex, Observal, WeKnora, EverOS, Notesnook, Pipecat, OpenPencil, Persistent mise Workspace, Apache HertzBeat, Laminar, OpenKnowledge, tlbx, codeg, Orca, DSH + LongMemory, Mirage Daemon, Yao Agents, HolyClaude Workstation, Octop, Coddy, PenguinHarness, Scrumboy, Trivy Server).

Template repositories built with it:

| Published (18) | Unpublished (19) |
|---|---|
| [Cognee AI Memory Platform with MCP](https://railway.com/deploy/cognee-ai-memory-p-1) · [repo](https://github.com/RockinPaul/cognee_railway_template) | [LongMemory](https://github.com/RockinPaul/longmemory_railway_template) · `longmemory` |
| [Multica](https://railway.com/deploy/multica) · [repo](https://github.com/RockinPaul/multica_railway_template) | [projectmem](https://github.com/RockinPaul/projectmem_railway_template) · `projectmem` |
| [Fabric](https://railway.com/deploy/fabric) · [repo](https://github.com/RockinPaul/fabric_railway_template) | [gortex](https://github.com/RockinPaul/gortex_railway_template) · `gortex` |
| [WeKnora](https://railway.com/deploy/weknora) · [repo](https://github.com/RockinPaul/weknora_railway_template) | [Observal](https://github.com/RockinPaul/observal_railway_template) · `observal` |
| [Pipecat](https://railway.com/deploy/pipecat) · [repo](https://github.com/RockinPaul/pipecat-railway-template) | [EverOS](https://github.com/RockinPaul/everos_railway_template) · `everos` |
| [Persistent mise Workspace](https://railway.com/deploy/persistent-mise-workspace) · [repo](https://github.com/RockinPaul/mise-railway-template) | [Notesnook Sync Server](https://github.com/RockinPaul/notesnook_railway_template) · `notesnook-sync-server` |
| [Doop](https://railway.com/deploy/doop) · [repo](https://github.com/RockinPaul/doop_railway_template) | [OpenPencil](https://github.com/RockinPaul/openpencil-railway-template) · `openpencil` |
| [tlbx](https://railway.com/deploy/tlbx) · [repo](https://github.com/RockinPaul/tlbx_railway_template) | [Apache HertzBeat](https://github.com/RockinPaul/hertzbeat_railway_template) · `apache-hertzbeat` |
| [codeg](https://railway.com/deploy/codeg) · [repo](https://github.com/RockinPaul/codeg_railway_template) | [Laminar](https://github.com/RockinPaul/lmnr_railway_template) · `laminar` |
| [Orca](https://railway.com/deploy/orca) · [repo](https://github.com/RockinPaul/orca_railway_template) | [Mirage Daemon](https://github.com/RockinPaul/mirage_railway_template) · `mirage-daemon` |
| [DSH + LongMemory](https://railway.com/deploy/dsh-longmemory) · [repo](https://github.com/RockinPaul/dsh_railway_template) | [Yao Agents](https://github.com/RockinPaul/yao_railway_template) · `yao-agents` |
| [HolyClaude Workstation](https://railway.com/deploy/holyclaude-workstation) · [repo](https://github.com/RockinPaul/holyclaude_railway_template) | [Coddy](https://github.com/RockinPaul/coddy_railway_template) · `coddy` |
| [Octop](https://railway.com/deploy/octop) · [repo](https://github.com/RockinPaul/octop_railway_template) | [PenguinHarness](https://github.com/RockinPaul/penguin_railway_template) · `penguinharness` |
| [PaddleOCR](https://railway.com/deploy/paddleocr) · [repo](https://github.com/RockinPaul/paddleocr_railway_template) | [Scrumboy](https://github.com/RockinPaul/scrumboy_railway_template) · `scrumboy-1` |
| [GoModel AI Gateway](https://railway.com/deploy/gomodel-ai-gateway) · [repo](https://github.com/RockinPaul/gomodel_railway_template) | [Trivy Server](https://github.com/RockinPaul/trivy_railway_template) · `trivy-server` |
| [kuvasz](https://railway.com/deploy/kuvasz) · [repo](https://github.com/RockinPaul/kuvasz_railway_template) | [QwenPaw](https://github.com/RockinPaul/qwenpaw_railway_template) · `qwenpaw-1` |
| [doska](https://railway.com/deploy/doska) · [repo](https://github.com/RockinPaul/doska_railway_template) | [ReMe](https://github.com/RockinPaul/reme_railway_template) · `reme` |
| [Trade Journal](https://railway.com/deploy/trade-journal) · [repo](https://github.com/RockinPaul/trade-journal_railway_template) | [Marmot](https://github.com/RockinPaul/marmot_railway_template) · `marmot` |
|  | [OpenKnowledge](https://github.com/RockinPaul/openknowledge_railway_template) · `openknowledge` |

Listing status read from Railway on 2026-12-28. A published name links to its one-click deploy page. An unpublished entry links to its repo and shows its template code: the repo and the template definition remain, and the template still deploys from the owning workspace with `railway deploy -t <code>`. Eighteen were unpublished on 2026-12-03 to fit the workspace limit of 17 live templates. The limit rose to 18 and Trade Journal was published into that slot on 2026-12-27. On 2026-12-28 OpenKnowledge was unpublished, because upstream 1.x accepts only local connections, and Doop took its place.

## Weekly upstream update assessment

[`scripts/assess_template_updates.py`](scripts/assess_template_updates.py) runs every Friday via [GitHub Actions](.github/workflows/weekly-template-assessment.yml), reads the upstream version each template repo pins, compares it with the upstream project's releases and default branch, and writes a report to [`reports/`](reports/) (newest: [`reports/latest.md`](reports/latest.md)). The list of templates and the pin locations live in [`templates.yaml`](templates.yaml); scoring rules and local usage are in [`scripts/README.md`](scripts/README.md).

Source maintenance, 2026-11-17: the initial 14 reviewed PRs plus Cognee, Laminar, Marmot and [Orca PR #1](https://github.com/RockinPaul/orca_railway_template/pull/1) are merged. Current component guidance is in the guide; version pins are read live from the template repos. Orca’s reference rollout is recorded separately from the populated local migration rehearsal in §5.21. Source merges do not republish Railway marketplace definitions or establish that every existing deployment has upgraded. Each dated assessment captures the pins and evidence at its generation time; later source changes do not revise its historical verdicts.

The September 9 additions include component patterns in guide sections 5.11–5.13 and case-file entries in section 8. Section 3.9.1 records the verified CLI/API template-editing workflow; marketplace metadata and defaults are not limited to manual dashboard editing.
