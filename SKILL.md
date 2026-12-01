---
name: cheap-agent-swarm
version: 1.0.2
source: https://github.com/pinion05/cheap-agent-swarm
description: >-
  저비용 subagent 스웜 프리셋. 하나의 조사·작업을 10개 이상의 서브태스크로
  쪼개 vibe-proxy의 deepseek / glm-flash 모델에 병렬로 뿌려 처리한다.
  Use when the user asks to swarm, fan out, 병렬 조사, 뿌려서 조사,
  분산 작업, "싼 모델로 여러 개 띄워서", cheap agents, 10개 이상 에이전트,
  대량 웹조사·리서치·코드베이스 다탐색을 빠르고 저렴하게 돌릴 때.
  단일 질문이나 순차 의존 작업에는 쓰지 않는다.
---

# cheap-agent-swarm

하나의 과제를 N개의 독립 청크로 분할해, 저비용 모델(vibe-proxy deepseek / glm-flash)을
깔린 subagent에 동시 투입하는 프리셋. 오케스트레이터(메인 세션)는 비싼 모델로
분할·집계만 하고, 실제 조사·작업은 전부 싼 워커가 수행한다.

## 모델 프리셋

| 모델 ID | 용도 |
|---|---|
| `vibe-proxy/deepseek-v4-1-flash-1017` | 웹조사·코드탐색 겸용. 에이전트 성능 좋음 |
| `vibe-proxy/zai-glm-5-3-flash` | 웹조사·코드탐색 겸용. 속도 빠름 |

모델 ID는 바뀔 수 있다. 스폰 전에 항상 확인:

```bash
opencode models | grep vibe-proxy
```

`deepseek`와 `flash`가 이름에 들어간 저비용 라인을 골라 쓴다.
(`mistral-large`, `zai-glm-5-3` 등도 고를 수 는 있으나 저비용이 아님)

## 워크플로

### 1. 분할 (오케스트레이터)

- 과제를 **완전히 독립된** 서브태스크 5~20개 쪼갠다.
  - 웹조사면 주제별 서브주제, 코드베이스면 디렉터리/모듈별 담당 구역,
    고장 진단이면 파티션(프로세스/설정/로그/컨테이너/의존성/최근 변경 등).
  - 워커 간 결과 의존이 생기면 안 된다. 순차 의존 작업은 스웜 금지.
- 각 청크는 한 워커 프롬프트에 다 담기는 크기로. 애매하면 더 잘게 쪼갠다.

### 2. 스폰 (동시 발사)

- subagent 도구 호출을 **하나의 블록에 전부** 넣어 병렬 발사한다.
  순서대로 여러 블록으로 나누면 직렬화돼서 스웜의 의미가 없다.
- 에이전트 선택:
  - 코드베이스 탐색 → `explore` (thoroughness 지정: quick/medium/very thorough)
  - 웹조사·일반 조사·코딩 등 → `general`

### 3. 워커 프롬프트 템플릿

subagent는 **새 컨텍스트에서 시작**한다. 배경·제약을 전부 프롬프트 안에
self-contained로 싣는다. 템플릿:

```
병렬 스웜의 팀원중 한 명입니다.
배경: [한 줄 — 무엇 때문에 조사하는지. 워커가 새 컨텍스트라 이 줄이 전부다]
담당: [구체적 청크] — [필요한 세부 항목 나열].
방법: [대상 경로·필수명령어 등]
출력은 [10~15]줄 이내 불릿 요약으로만. 증거 1개이상 덧붙일 것 (웹조사=출처 URL, 로컬 진단=명령 출력 스니펫).
```

- "중 한 명"이라는 문구로 자기 결과가 전체의 일부임을 인식시키면
  전체 배경을 다시 설명하지 않아도 프롬프트가 짧아진다.
- 로컬 진단·운영 조사라면 "정상/이상 판정"을 명시적으로 요구하면
  워커가 증거 없는 추측 대신 명령 실행으로 답하게 된다.

### 4. 수집·집계 (오케스트레이터)

- background-result는 낱개로 자동 도착한다. **절대 sleep/poll 금지.**
  도착하는 대로 핵심 한 줄씩 메모해 두면 전원 완료 후 합성이 빠르다.
- **중간 보고만 남기고 멈춘 워커**: subagent는 최종 보고 전에 idle 상태로
  빠질 수 있다("프로브 진행 중" 식의 interim 메시지). 이때는 **재스폰하지 말고**
  그 세션의 sessionID로 후속 subagent 콜을 보내 "마무리 + 출력 형식"을
  재지시한다. 이미 확보한 실측은 그대로 살리고 1회 이상 추가 작업 금지를 명시.
- 도착하지 않거나 실패한 워커는 같은 모델 또는 반대 모델로 재스폰.
- 전원 도착 후: 결과를 취합해 중복 제거·교차검증하고 최종 보고서 1개로 합성.
  합성·검증은 메인(고성능) 모델이 직접 한다 — 워커 결과를 그대로 믿지 않는다.
- 싼 모델은 환각·출처 오류가 있을 수 있으니 중요 수치는 2개 이상 워커가
  일치할 때만 채택하거나 집계 단계에서 재검증한다.
- 고장 진단처럼 원인이 특정될 수 있는 과제는, 증거가 수렴하면 남은 워커
  결과는 교차검증(합/부합 여부) 용도로만 읽고 마무리한다. 단 핵심 증거는
  최종 보고서 작성 전에 오케스트레이터가 직접 재검증한다.

## 운영 노트

실측 기록(스웜 구성·생존율·품질)과 비용·운영 교훈은 별도 파일로 관리한다:
**[references/operational-notes.md](references/operational-notes.md)**
새 실측이 생기면 그 파일에 추가하고, 본문(SKILL.md)에는 합치지 않는다.

## 소스·버전·업데이트

- **저장소**: https://github.com/pinion05/cheap-agent-swarm — 이 스킬 디렉터리
  자체가 해당 repo의 git checkout이다 (원본 위치: `~/.agents/skills/cheap-agent-swarm`).
- **버전 확인**: SKILL.md frontmatter의 `version` ↔ git 태그
  (`git -C ~/.agents/skills/cheap-agent-swarm describe --tags`).
- **최신버전 유지**: `git -C ~/.agents/skills/cheap-agent-swarm pull --tags`.
  원격에 로컬 실측 노트와 충돌나는 변경이 있으면 로컬 실측을 우선한다.
- **다른 머신 설치**:
  `git clone https://github.com/pinion05/cheap-agent-swarm ~/.agents/skills/cheap-agent-swarm`
- **수정·배포 절차**: 스킬을 고치면 ① frontmatter `version` 올림
  (버그수정=패치 z, 워크플로 추가=마이너 y, 구조 변경=메이저 x)
  ② CHANGELOG.md에 항목 추가 ③ 커밋 + 태그 + 푸시:
  `git add -A && git commit -m "..." && git tag vX.Y.Z && git push && git push --tags`

## 예시

"요즘 저비용 LLM 라인업 조사해줘" →
① 모델별·제공자별·전략별로 12개 서브주제 분할
② deepseek/glm 교대로 12개 `general` 워커 동시 스폰 (10줄 캡, websearch 지시)
③ 결과 수집 → 가격표·스피드·주의사항으로 취합해 비교표 + 요약 보고서 작성
