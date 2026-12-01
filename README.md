> **이 저장소는 아카이브되었습니다.** 이 스킬은 2026-12-01 에 [opencode-team](https://github.com/pinion05/opencode-team) 에 병합되었습니다
> (레시피 A · `scripts/swarm.sh` · `references/swarm-notes.md`). 아래는 병합 직전의 README 입니다.

# cheap-agent-swarm

저비용 subagent 스웜 프리셋 — 하나의 조사·작업을 10개 이상의 독립 청크로 쪼개,
싼 LLM(vibe-proxy의 deepseek / glm-flash 라인)을 깔린 subagent에 동시 투입한다.
오케스트레이터(메인 세션)는 비싼 모델로 분할·집계만 하고, 실제 수집은 전부 워커가 한다.

OpenCode 하네스의 subagent 도구를 기준으로 작성됐다 (다른 하네스에서도
병렬 서브에이전트 스폰이 가능하면 동일 패턴 적용 가능).

## 실측 (2026-12)

| 스웜 | 구성 | 결과 |
|---|---|---|
| 웹조사 (저비용 LLM 라인업 비교) | 12개 (deepseek 6 + glm-flash 6) | 12/12 생존, 전원 출력 캡·출처 준수 |
| 로컬 고장진단 (서버 타임아웃 원인 추적) | 12개 (쉘 명령 기반) | 12/12 생존, 원인 특정 성공 |

## 설치

```bash
git clone https://github.com/pinion05/cheap-agent-swarm ~/.agents/skills/cheap-agent-swarm
```

SKILL.md의 `description`이 로드 트리거다. "스웜으로 뿌려서 조사해줘" 같은
요청에 자동 발동하도록 각자의 하네스 스킬 설정에서 활성화하면 된다.

모델 ID(`vibe-proxy/...`)는 저자의 프록시 환경 기준이므로,
`opencode models | grep vibe-proxy` 등으로 자신의 환경에 맞게 확인 후 사용.

## 사용 패턴

1. **분할** — 과제를 완전히 독립된 N개 청크로 (순차 의존 작업은 스웜 금지)
2. **동시 발사** — subagent 호출을 한 블록에 전부, 두 모델 교대 배정
3. **수집·집계** — 결과 취합·교차검증은 메인 모델이 직접

자세한 워커 프롬프트 템플릿과 운영 노트는 [SKILL.md](SKILL.md) 참고.

## 라이선스

MIT
