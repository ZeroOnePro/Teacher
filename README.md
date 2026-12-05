# Teacher — Agentic Engineering Research

코딩 에이전트의 행동 지침과 개발 방법론을 지속적으로 연구하고 개선하는 저장소.

- [CLAUDE.md](CLAUDE.md): Claude Code 공통 행동 지침
- [AGENTS.md](AGENTS.md): Codex 등 코딩 에이전트 공통 행동 지침
- 갱신 일정: 매일 오전 9시 (Asia/Seoul)

## 관찰 대상과 출발점

| 인물 | 연구 주제 | 출발점 |
|---|---|---|
| Andrej Karpathy | 단순성, 검증 가능성, 평가 기반 자율 실행 | [블로그](https://karpathy.bearblog.dev/), [AutoResearch](https://github.com/karpathy/autoresearch) |
| Boris Cherny | Claude Code 워크플로우, 검증, 지속적 학습 | [X](https://x.com/bcherny), [Claude Code best practices](https://www.anthropic.com/research/claude-code-best-practices) |
| Mitchell Hashimoto | Harness Engineering | [블로그](https://mitchellh.com/) |
| Ryan Lopopolo | Agent-first 아키텍처, 기계적 강제 | [Harness Engineering](https://openai.com/index/harness-engineering/) |
| Simon Willison | 테스트 및 Agentic Engineering Patterns | [패턴 가이드](https://simonwillison.net/guides/agentic-engineering-patterns/) |
| Peter Steinberger | 실전 개발 생산성, 피드백 루프 | [블로그](https://steipete.me/) |
| Dex Horthy | Context Engineering, Research-Plan-Implement | [HumanLayer](https://www.humanlayer.dev/) |
| Geoffrey Huntley | 반복 실행, Ralph Loop | [블로그](https://ghuntley.com/) |
| Steve Yegge | 멀티 에이전트 오케스트레이션 | [블로그](https://yegge.ai/) |
| Addy Osmani | 엔지니어링 품질, 명세, 테스트 | [블로그](https://addyosmani.com/) |

## 편집 정책

- 원문 우선: 작성자 본인의 글, 공식 문서, 공개 코드, 인터뷰를 확인한다. 발행일과 확인일, URL을 기록한다.
- 새 자료와 기존 지침을 비교하고, 중복·상충·적용 비용·검증 가능성을 평가한다.
- 인물의 직접 주장과 편집자의 종합·추론을 구분한다.
- 의미 있는 변화가 있을 때만 두 지침 파일을 동기화한다. 규칙의 무분별한 추가를 금지한다.
- 프롬프트에 적합한 행동 원칙과 Skills, Hooks, CI, sandbox에서 강제할 정책을 구분한다.
- 접근 제한, 검증 실패, 새 자료 없음도 사실대로 기록한다.
- 기존 사용자 변경을 보존하고 변경 diff 및 커밋을 검증한다.

## Daily research log

### 초기화 — 2026-12-06 (KST)

- 앞선 연구 대화에서 도출한 12개 공통 원칙을 초기 기준으로 설정한다.
- 위 링크는 조사 출발점이며, 이번 초기화 자체가 모든 원문을 재검증한 결과는 아니다.
- 후속 일일 기록에는 신규 자료, 발행일, 출처, 핵심 요점, 채택/보류 판단, 지침 변경 및 검증 결과를 남긴다.
