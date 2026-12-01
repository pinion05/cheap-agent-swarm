---
name: cheap-agent-swarm
version: 2.0.0
source: https://github.com/pinion05/cheap-agent-swarm
description: "(이전됨) 저비용 병렬 스웜 스킬은 opencode-team 에 병합되었습니다 — https://github.com/pinion05/opencode-team (레시피 A·scripts/swarm.sh·references/swarm-notes.md). 이 저장소는 아카이브됨.)"
---

# cheap-agent-swarm → opencode-team (2026-12-01 병합)

이 스킬은 **[opencode-team](https://github.com/pinion05/opencode-team)** 에 흡수되어 더 이상 따로 쓰지 않습니다.

| 여기 있던 것 | 지금 있는 곳 (opencode-team) |
|---|---|
| 워크플로(분할 → 발사 → 템플릿 → 수집) | `SKILL.md` §8 레시피 A "병렬 스웜" |
| 모델 프리셋·혼합 | `scripts/swarm.sh`(`models`·`spawn`·`status`), 레시피 A |
| `references/operational-notes.md` | `references/swarm-notes.md` (측정 보정 포함) |
| 소스·버전·업데이트 규칙 | `SKILL.md` §10 |

설치: `git clone https://github.com/pinion05/opencode-team ~/.agents/skills/opencode-team`

병합 시 두 스킬의 서술 괴리를 측정해 정리한 기록: `opencode-team/references/experiments.md` E12.
