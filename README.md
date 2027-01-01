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

### 일일 연구 — 2026-12-06 (KST)

확인일: 2026-12-06. 첫 연구이므로 최신 검색(최근 30일)과 기존 핵심 자료의 재검증을 병행했다. 신규 발행과 이번에 처음 확인한 기존 자료를 구분한다.

| 인물 | 확인 자료 및 발행일 | 핵심 내용 / 적용 판단 |
|---|---|---|
| Andrej Karpathy | [개인 블로그 목록](https://karpathy.bearblog.dev/blog/) | 목록 접근 확인. 최근 관련 신규 원문 및 X 게시글 직접 검증 미완료. 기존 원칙 유지. |
| Boris Cherny | [Anthropic Claude Code Best Practices](https://www.anthropic.com/research/claude-code-best-practices), 2025-04-18, 2026-01-26 이전 안내 추가 | 공식 팀 자료는 최신 문서로 이전되었음을 명시. 개인 발언으로 귀속하지 않음. 향후 [현행 문서](https://code.claude.com/docs/en/best-practices) 우선. 신규 개인 글 미확인. |
| Mitchell Hashimoto | [Writing](https://mitchellh.com/writing) | 목록 접근 확인. 신규 관련 본문과 날짜 검증 미완료. 보류. |
| Ryan Lopopolo | [Harness Engineering](https://openai.com/index/harness-engineering/), 2026-02-11 | 기존 자료: 짧은 지침을 저장소 지식의 탐색 지도처럼 활용하고 런타임 관측 가능성을 제공. 기존 Context Minimalism/Enforcement와 중복되어 추가 규칙 없음. |
| Simon Willison | [First run the tests](https://simonwillison.net/guides/agentic-engineering-patterns/first-run-the-tests/), [Red/green TDD](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/), 발행일 미표기 | 기존 가이드 원문: 변경 전 테스트 실행 및 테스트의 실패를 확인한 뒤 구현. 채택: 기존 7번의 사후 검증 중심 문구를 기준 상태 및 Red/Green 검증으로 구체화. |
| Peter Steinberger | [개인 블로그](https://steipete.me/), 목록의 최신 표시 글 2026-02-14 | 최신 표시 글은 OpenClaw 관련 소식. 새 일반 개발 지침으로 채택할 근거 없음. X 및 저장소 전체 변경 미검증. |
| Dex Horthy | [HumanLayer is joining Factory](https://www.humanlayer.dev/blog/humanlayer-joins-factory), 2026-11-04 | 최근 조직 합류 발표. 자율 개선 소프트웨어 방향은 연구 대상이지만 구체적 공통 규칙을 도출하기에는 부족해 보류. |
| Geoffrey Huntley | [개인 블로그](https://ghuntley.com/) | 목록에서 루프, backpressure, property-based testing 관련 발표 확인. 개별 원문 날짜 및 세부 주장 검증 미완료로 보류. |
| Steve Yegge | [개인 사이트](https://yegge.ai/), 최근 목록 11-24, 11-11 (사이트 2026년) | 최근 팟캐스트 및 Software Factories 발표 목록 확인. Gas Town 후속 Gas City 소개 확인. 발표 본문 미검증으로 일반 지침 채택 보류. |
| Addy Osmani | [Audit your Agent files](https://addyosmani.com/blog/audit-your-agent-files/), 2026-08-27 | 기존 자료: 모델 및 harness 변화로 지침 효용이 감소할 수 있어 정기 감사와 삭제 효과 평가를 권장. 채택: 10번에 대표 작업 비교 검증 및 재평가 추가. 인용 연구의 수치는 별도 원문 검증하지 않아 채택하지 않음. |

**편집자 종합 및 적용:** 변경 전 테스트 결과와 Red/Green 실패 원인을 기록하면 기존 실패를 새 회귀와 구별하고 무효 테스트를 줄일 수 있다. 지침 변경도 대표 작업에서 동일 조건으로 비교하는 것이 바람직하다. 비용이 큰 전체 테스트나 모든 작업의 TDD를 강제하지 않으며, 필수 테스트 통과는 CI/검증 게이트로 강제할 대상이다. 기존 12개 원칙 유지. 실제 에이전트 성능 개선은 아직 실험하지 않았으므로 입증된 효과로 보고하지 않는다.

**검증:** 두 지침 파일을 main에서 재조회하여 예상 본문 및 동일 blob SHA (01df8ed194590512ef9af7628a51d165ccdec4c6) 확인. 이번 연구는 X 직접 원문, 모든 공개 저장소의 최신 커밋 및 인터뷰 전문을 전수 검증하지 못했다. 신규 자료 없음으로 단정하지 않는다.

### 일일 연구 — 2026-12-07 (KST)

확인일: 2026-12-07. 최근 30일 검색과 전일 미확인 자료의 보충 검증을 수행했다. 신규 발행이 아니라 기존 원문의 추가 확인을 통해 개선점을 도출했다.

| 인물 | 확인 자료 및 판단 |
|---|---|
| Andrej Karpathy | [블로그 목록](https://karpathy.bearblog.dev/blog/), 최신 표시 2026-10-31 HackerTube. 신규 지침 근거 미확인. 유지. |
| Boris Cherny | [Willison의 인용 기록](https://feeds.simonwillison.net/tags/agentic-engineering/), 2026-09-11: 품질 가드레일 강조. X 직접 원문 미검증, 기존 Enforcement와 중복. 보류. |
| Mitchell Hashimoto | [Writing](https://mitchellh.com/writing), 최신 표시 2026-11-06 Libghostty 1.0. 목록 수준 확인, 신규 공통 지침 근거 미확인. |
| Ryan Lopopolo | [Harness Engineering](https://openai.com/index/harness-engineering/), 2026-02-11. 전일 확인 자료. 별도 신규 원문 미확인. |
| Simon Willison | [Agentic Engineering Patterns](https://feeds.simonwillison.net/guides/agentic-engineering-patterns/), 목록 및 소개(2026-02-23) 확인. 지속 개선 원칙은 기존 10번과 중복. 유지. |
| Peter Steinberger | [블로그](https://steipete.me/), 최신 표시 2026-02-14. 신규 원문 미확인. |
| Dex Horthy | 최근 검색에서 제3자 인터뷰 요약 및 저장소 변경 기록 발견. 직접 원문 검증 부족으로 채택 보류. |
| Geoffrey Huntley | [nobody should type code by hand anymore. here's what's left.](https://ghuntley.com/agency/), 2026-10-13. 직접 작성한 인터뷰 요약에서 진단 라이브러리 우회 호출을 diff 검사로 차단하고 수정 방향을 에이전트에 전달한 사례 확인. 채택: Enforcement에 실행 가능한 실패 진단 추가. |
| Steve Yegge | [개인 사이트](https://yegge.ai/), 최근 목록 11-24, 11-11, 11-03. 발표 전문 미검증으로 보류. |
| Addy Osmani | 2026-11-09 제3자 요약에서 검증 인프라 관련 자료 발견. 직접 원문 미확인으로 신규 주장 채택 보류. |

**편집자 종합:** 기존 Enforcement는 기계적 강제를 요구하지만 실패 시 에이전트에 어떤 정보를 제공할지 명시하지 않았다. 반복 위반을 판별 가능한 검사로 전환하고 실패 메시지에 위치와 수정 방향을 제공하도록 한 문장 추가했다. 예: 아키텍처 경계 위반 시 파일·행·허용된 호출 경로를 출력하는 CI 검사. Huntley의 권한 확대, 직접 main 푸시, 주기적 지침 전면 삭제는 일반화하지 않는다. 기존 권한 및 검증 정책 유지. 효과에 대한 자체 벤치마크는 미수행.

**검증:** 두 지침 파일을 기본 브랜치에서 재조회하여 예상 내용과 동일 blob SHA (e623e1ac682d7c16e0932b80ec542bf735e9b446) 확인. X 직접 원문, 공개 저장소 커밋 전수 조사, 인터뷰 전문 검증은 미완료. 신규 자료가 없다고 단정하지 않는다.

### 일일 연구 — 2026-12-08 (KST, 보완)

확인일: 2026-12-16. 당시 실행 기록은 복원하지 않았다. 12월 9일 항목에서 재검증한 [Ryan Lopopolo 인터뷰의 Google Cloud 공식 요약](https://cloud.google.com/blog/topics/developers-practitioners/agent-factory-recap-agent-harnesses-shifting-left-and-autonomous-coding) (2026-09-25)을 다시 확인했다. 기존 실행기의 기능을 재사용하고 도구와 문맥을 튜닝하는 접근은 12월 9일 기록을 기준으로 한다. 별도 규칙은 추가하지 않았다.

### 일일 연구 — 2026-12-09 (KST)

확인일: 2026-12-09. 12월 8일 미반영 후보를 재검증했다. [Google Cloud 공식 인터뷰 요약](https://cloud.google.com/blog/topics/developers-practitioners/agent-factory-recap-agent-harnesses-shifting-left-and-autonomous-coding) (2026-09-25), [공식 영상](https://www.youtube.com/watch?v=F8EZJAm9iO8) (2026-09-14, 영상 전문 미검증). Ryan Lopopolo는 인터뷰 요약의 14:38 구간에서 기존 실행기의 기본 기능을 재사용하고 도구와 컨텍스트 품질에 투자할 것을 권장한다. 신규 발행이 아니라 미반영 기존 근거다.

**편집자 종합 / 채택:** Simplicity First를 실행 환경까지 명시적으로 확장했다. 예: 기존 CLI와 CI로 검증 가능한 작업에 별도 라우터를 추가하지 않는다. 기존 Enforcement 및 권한 정책은 유지하며, 필요한 보안·검증 계층까지 제거하라는 뜻은 아니다. 신규 원칙 추가 없음. 자체 효과 측정은 미수행.

**조사 범위:** Karpathy, Cherny, Hashimoto, Willison, Steinberger, Horthy, Huntley, Yegge, Osmani에 대해서도 최근 30일 그룹 검색을 요청했으나 이번 반환 결과에서 개별 신규 원문을 확인하지 못했다. X 직접 열람, 개인 블로그 개별 최신 목록, 공개 저장소 커밋 및 인터뷰 전문 전수 검증은 미완료. 신규 자료 부재로 단정하지 않으며 해당 인물 관련 지침 변경은 보류한다. 12월 8일 연구 로그가 원격에 없음을 확인했으며 오늘 재검증한 근거만 오늘 날짜로 기록한다.

**검증:** 두 지침의 원격 재조회 결과 예상 본문과 일치, 동일 blob SHA b2553e4273d38771c451d05727e4e1141772c3cd. README 기존 기록 보존.

### 일일 연구 — 2026-12-10 (KST)

확인일: 2026-12-10. 최근 30일 검색을 요청했으나 반환된 자료는 주로 기존 글이었다. 신규 발행으로 분류하지 않는다.

- Addy Osmani: [Stop Using /init for AGENTS.md](https://addyosmani.com/blog/agents-md/) (2026-02-23), [Audit your Agent files](https://addyosmani.com/blog/audit-your-agent-files/) (2026-08-27). 작성자는 코드 탐색으로 쉽게 얻을 수 있는 정보를 지침에 중복 기재하지 말고 비자명한 도구 사용법과 제약을 우선하라고 제안한다. 편집자 판단: 기존 Context Minimalism 및 Compound Learning과 상당 부분 중복된다. 프로젝트별 지침 감사 시 적용하되 공통 규칙 추가는 보류한다. 논문 원문 및 정량 효과는 별도 검증하지 않았다.
- Addy Osmani: [Brownfield Agentic Engineering](https://addyosmani.com/blog/brownfield-agentic-engineering/) (2026-09-14). 작성자는 레거시 시스템의 실제 제약이 저장소 밖에도 존재할 수 있으며 변경 전 이를 파악하고 호환성을 검증해야 한다고 설명한다. 편집자 판단: Spec First 및 Verification Loop의 기존 호환성·기준 테스트 원칙으로 적용 가능하므로 신규 규칙은 보류한다. 예: 외부 서비스 계약과 운영 설정을 확인하고 관련 회귀 테스트를 수행한다.
- Karpathy, Cherny, Hashimoto, Lopopolo, Willison, Steinberger, Horthy, Huntley, Yegge: 최근 검색 요청에서 개별 신규 원문을 검증하지 못했다. 자료 부재를 단정하지 않는다. X 직접 열람, 개인별 최신 목록, GitHub 커밋 및 인터뷰 전문 전수 조사는 미완료다.

**결정:** 기존 12개 원칙과 Enforcement 유지. 새 규칙을 정당화할 만큼 독립적인 근거를 확보하지 못했다. Hooks/CI/권한의 강제 정책도 변경하지 않는다. 지침의 실제 효과 벤치마크는 미수행.

**변경 전 검증:** 두 지침의 내용 및 blob SHA 일치 (b2553e4273d38771c451d05727e4e1141772c3cd). README 기존 본문을 보존하고 이 기록만 추가한다.

### 일일 연구 — 2026-12-11 (KST)

확인일: 2026-12-11. 최근 30일 그룹 검색 및 Willison의 기존 가이드 추가 분석을 수행했다.

- Simon Willison: [Linear walkthroughs](https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/) (개별 발행일 미표기; 가이드 소개 2026-02-23), [변경 이력](https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/changes/)에는 변경 기록 없음. 작성자는 에이전트가 실제 소스에서 명령으로 추출한 코드와 설명을 결합하여 코드 이해를 돕는 사례를 제시한다. 편집자 적용: 복잡한 변경의 리뷰에서 파일·함수·실제 호출 경로를 근거로 설명하고 필요한 경우 재현 가능한 명령 출력을 첨부한다. 기존 Think Before Coding, Evidence-Based Completion 및 독립 리뷰와 중복되므로 신규 공통 규칙은 보류한다. Showboat 도입은 선택 사항이며 강제하지 않는다.
- Dex Horthy: [X 게시글 수집 페이지](https://thetokendepartment.com/agentic-engineering-on-x/)에 2026-12-08 게시물로 표시된 내용은 테스트 환경, 결정적 검사, canary 및 feature flag를 활용한 평가를 제안한다. X 원문 직접 확인 불가, 날짜는 수집 페이지 기준. 기존 Verification Loop/Enforcement와 중복되고 운영 실험에는 별도 권한과 안전 조건이 필요하므로 채택 보류.
- Karpathy: [2026-03-20 인터뷰 자동 전사](https://content.delphi.co/karpathy/skill-issue-andrej-karpathy-on-code-b2a262651c1f)에서 실행 루프 및 지침 최적화 관련 내용 확인. 원본 영상 전문 미검증, 기존 Compound Learning과 중복되어 보류.
- Lopopolo: [Google Cloud 공식 요약](https://cloud.google.com/blog/topics/developers-practitioners/agent-factory-recap-agent-harnesses-shifting-left-and-autonomous-coding) (2026-09-25) 재검색 결과는 12월 9일 채택 자료와 동일하다.
- Cherny, Hashimoto, Steinberger, Huntley, Yegge, Osmani: 그룹 검색에서 개별 신규 원문을 확보하지 못했다. 신규 자료 부재를 단정하지 않는다.

**결정:** 12개 원칙 및 Enforcement 유지. 신규 규칙을 정당화할 독립적인 근거가 부족하다. X 직접 열람, 개별 최신 목록 및 공개 저장소 커밋 전수 조사, 인터뷰 전문, 지침 효과 벤치마크는 미완료. Hooks/CI/권한 정책 변경 없음.

**변경 전 검증:** 두 지침의 내용 및 blob SHA 일치 (b2553e4273d38771c451d05727e4e1141772c3cd). README 기존 본문을 보존하고 오늘 기록만 추가한다.

### 일일 연구 — 2026-12-12 (KST)

확인일: 2026-12-12. 최근 30일 검색과 개인 사이트 목록 및 기존 미분석 자료의 보충 조사를 수행했다.

- Simon Willison: [External sandboxes for coding agents](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/) (2026-11-17). 작성자 본인의 공개 설명에서 에이전트와 코드 실행 환경을 분리하고, 실행 환경의 네트워크 목적지를 제한하며, 비밀정보를 에이전트에 직접 전달하지 않는 프록시 방식을 소개한다. 편집자 적용: 신뢰할 수 없는 코드 실행은 격리하고 네트워크 및 자격증명 접근은 실행기 외부의 정책으로 제어한다. 기존 Controlled Autonomy 및 Enforcement의 구체적 구현 사례로 채택하되 공통 문구는 유지한다. 특정 샌드박스 제품의 도입이나 안전성 보장은 하지 않는다. [12월 아카이브](https://simonwillison.net/2026/dec/)의 12월 4일 뉴스레터는 후원자 전용이므로 전문 미검증.
- Mitchell Hashimoto: [A Terminal Protocol for Program Status (OSC 7501)](https://mitchellh.com/writing/program-status-osc7501) (2026-10-06). 프로그램이 작업 중, 사용자 입력 대기, 완료, 실패 등의 상태와 이유를 터미널에 명시적으로 전달하는 프로토콜 제안. 편집자 적용: Harness의 상태 표시는 추측이 아닌 실행기의 명시적 상태 이벤트를 기반으로 하고, 차단 사유를 구분한다. 기존 Evidence-Based Completion 및 Controlled Autonomy를 구현하는 프로젝트별 설계 후보로 보류한다. 프로토콜 호환성 및 실제 구현은 미검증. [글 목록](https://mitchellh.com/writing)의 최신 표시 글은 11월 6일 Libghostty 1.0.
- Addy Osmani: [Agentic Code Review](https://addyosmani.com/blog/agentic-code-review/) (2026-06-15). 작성자는 코드 생성 속도가 증가할수록 결과를 신뢰할 수 있는지 판단하는 리뷰의 중요성이 커지며 프로젝트 위험에 따라 접근이 달라진다고 설명한다. 편집자 적용: 영향 범위와 위험에 따라 독립 리뷰 및 검증 깊이를 조절한다. 기존 Goal-Driven Execution 및 Parallel Isolation과 중복되어 신규 규칙 보류. [개인 블로그 목록](https://addyosmani.com/blog/) 최신 표시 글은 9월 14일이며 Substack 최신 글은 미검증.
- Peter Steinberger: [글 목록](https://steipete.me/posts) 최신 표시 2026-02-14, 기존 기록과 동일.
- Steve Yegge: [Gas Town 소개](https://www.yegge.ai/gastown) (발행일 미표기). 작성자 사이트에서 Gas City로의 전환을 설명한다. 프로젝트 소개이며 성능 및 확장성 주장을 독립 검증하지 않아 공통 규칙 채택 보류.
- Geoffrey Huntley: [기존 인터뷰 요약](https://ghuntley.com/agency/) (2026-10-13) 재검색, 12월 7일 반영 내용과 중복.
- Andrej Karpathy: 3월 20일 인터뷰 자동 전사 재검색, 기존 기록과 중복. Boris Cherny: Willison의 9월 11일 인용 기록 재검색, X 원문 미검증. Ryan Lopopolo: 그룹 검색에서 신규 원문 미확인. Dex Horthy: 12월 2일 X 게시물의 제3자 수집 기록만 확인, 원문 미검증 및 일반 지침 근거 부족.

**결정:** 기존 12개 원칙과 Enforcement 유지. 오늘 확인한 자료는 실행 환경 설계의 참고 사례로 유용하나 신규 공통 규칙을 추가할 필요는 확인되지 않았다. 외부 코드 실행, 네트워크 및 자격증명 제약은 프롬프트가 아닌 Sandbox/권한/검증 게이트에서 강제할 대상이다. X 직접 열람, 공개 저장소 커밋 전수 조사, 인터뷰 전문, 지침 효과 벤치마크는 미완료이며 신규 자료 부재를 단정하지 않는다.

**변경 전 검증:** 두 지침 내용 일치 및 blob SHA b2553e4273d38771c451d05727e4e1141772c3cd. 기존 README를 보존하고 오늘 기록만 추가한다.

### 일일 연구 — 2026-12-13 (KST)

12월 13일 조사에서 원격에 반영되지 않은 기록을 12월 14일에 검증해 보완했다. 아래 확인 자료는 12월 신규 발행으로 분류하지 않는다.

- Simon Willison: [Datasette 보안 릴리스 및 감사 회고](https://simonwillison.net/2026/sep/11/datasette-security/) (2026-09-11). 작성자와 공동 작업자는 여러 모델로 감사를 진행한 뒤, 다수의 변경에서 한 사람이 자동 검사를 작성하고 다른 사람이 수정하도록 분리했다. **편집자 판단: 참고로 채택.** 영향이 큰 변경은 수정자와 독립된 검증자가 같은 수용 조건을 확인하도록 하고, 작은 변경에는 이를 일률적으로 강제하지 않는다. 기존 Verification Loop 및 Parallel Isolation의 사례로 기록하며 비교 실험이나 비용 대비 효과는 확인하지 않았다.
- Addy Osmani, Steve Yegge: 조사에서 인용·수집 기록은 확인했으나 그 기록이 가리킨 원문의 정확한 범위는 검증하지 못해 보류했다. 나머지 인물의 신규 원문은 이 회차 기록에서 확인되지 않았다. 부재로 단정하지 않는다.

**결정:** 새 공통 규칙 및 강제 정책 변경 없음. AGENTS.md와 CLAUDE.md는 동일한 원본 그대로 유지했다.

### 일일 연구 — 2026-12-14 (KST, 보완)

확인일: 2026-12-16. 12월 14일 오전 예약은 실패로 기록됐고 결과나 오류 본문은 남지 않았다. GitHub 쓰기가 원인이었다는 근거는 없다.

- 새 자료: Mitchell Hashimoto, [The Peterman Pod 원문과 주최자 전사](https://www.developing.dev/p/e079-mitchell-hashimoto) (주최자 표기 2026-12-14, 01:26~04:09). Hashimoto는 명세와 비교 대상이 명확한 Swift 바인딩을 기존 터미널 동작과 비교하는 반면, 여러 기능에 영향을 주는 libghostty는 직접 읽어 검토한다고 설명한다. 개인 작업 사례로, 동일한 검토 방식의 일반적 효과를 입증한 것은 아니다.
- 적용: 표면 증상과 기준 동작을 자동 비교할 수 있는 얇은 바인딩과, 코어·권한·데이터 보존처럼 변경 파급이 큰 부분의 리뷰 깊이를 다르게 잡는다. 기존 Verification Loop와 위험 기반 검증의 적용 사례로 기록하고 공통 문구는 유지한다.

### 일일 연구 — 2026-12-15 (KST, 보완)

확인일: 2026-12-16. 이날 예약 실행은 확인되지 않았다. 당일 새 발행으로 확인된 근거 대신 기존 미분석 원문을 기록한다.

- Dex Horthy, [AI Engineer Code Summit 2026 공식 발표와 자료](https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship) (2026년 발표, 해당 페이지에 게시일 미표기, 04:55 및 06:02). Horthy는 시작을 자동화하는 신호와 수정 필요성을 알려주는 검사를 따로 설명한다. CI·리뷰·회귀 검사에서 받은 결과는 새 구현이나 수정으로 돌아간다. 발표의 생산성 수치와 벤치마크를 독립적으로 재현하지는 않았다.
- 적용: 예약이 시작됐다는 로그와 실제 변경을 검증한 결과를 분리한다. 예를 들어 성공 메시지가 없어도 배포 후 읽기 검사에서 저장 여부는 확인할 수 있다. 검사 실패를 원래 작업에 반환하되 자동 재시도는 횟수와 중복 방지 조건에 묶는다. Verification Loop 및 Enforcement와 중복돼 공통 규칙을 추가하지 않았다.

### 일일 연구 — 2026-12-16 (KST)

확인일: 2026-12-16. Addy Osmani의 [Agentic Code Quality](https://addyosmani.com/blog/agentic-code-quality/) (2026-08-08)를 재검토했다. 새 발행이 아니라 미반영 기존 자료다. 작성자는 단위 테스트 외에 인수 테스트, 변이 테스트, 복잡도 검사 같은 서로 다른 검사를 두고 각각 다른 품질 문제를 확인한다고 설명한다. **편집자 적용:** 자동화 검증기에는 ‘수동으로 저장한 결과’, ‘중복 저장’, ‘다른 날짜 데이터’를 일부러 넣는다. 정상 표본만 통과하는 테스트는 완료 판정의 신뢰성을 보여주지 못한다. 기존 증거 기반 완료 및 위험도 기반 검토의 구체적 사례로 기록하고 별도 공통 규칙은 보류한다.

Karpathy·Cherny·Lopopolo·Willison·Steinberger·Huntley·Yegge에 대해서는 검색 가능 범위에서 이번 공백 기간에 채택할 별도 새 원문을 확인하지 못했다. X 비공개·미색인 글, 유료 글 전문, 모든 PR·커밋을 전수 확인한 것은 아니다. 12월 14일 예약 실패 이후 15·16일 실행 기록은 없으며, 과거 예약 성공으로 소급 표기하지 않았다. 두 지침 파일은 변경하지 않았다.

### 일일 연구 — 2026-12-23 (KST)

확인일: 2026-12-23. 12월 17일~22일 예약 실행은 저장소 쓰기 권한이 연결되지 않아 기록하지 못했다. 그 기간 자료는 이번 회차에서 함께 확인했고, 실행되지 않은 날을 소급 기록하지 않는다.

- Geoffrey Huntley: [automatically verifying software via loops of agony](https://ghuntley.com/agony/) (2026-12-14). 작성자는 AI가 만든 소프트웨어 검증에 형식 기법을 바로 들이기보다, 코드베이스에서 성질(property) 목록을 뽑아 속성 기반 테스트로 반례를 찾고, 에이전트들이 기존 소프트웨어에 시계·디스크·네트워크·CPU·메모리 장애를 주입해 반례를 찾되 수정하지 말고 보고서를 쓰게 하라고 설명한다. 형식 기법 열풍에는 경험자가 드물다며 주의를 당부한다. **편집자 판단: 참고로 채택.** 증명이 없다는 것보다 반례를 찾았다는 사실이 더 강한 신호라는 점, 장애 주입 에이전트와 수정 주체를 분리하는 점은 기존 Verification Loop 및 증거 기반 완료와 겹친다. 특정 라이브러리·플랫폼의 효과는 검증하지 않았고 공통 규칙은 추가하지 않는다.
- Simon Willison: [Claude 5.6 Sonnet and Opus](https://simonwillison.net/2026/Dec/21/claude-5-6/) (2026-12-21). 작성자는 Opus 5.6이 최대 추론 설정에서 약 50분 동안 코드만으로 애니메이션을 만들고, 오디오를 들을 수 없자 소리 파일을 이미지로 렌더링해 시각 입력으로 음량을 스스로 확인했다고 적는다. **편집자 판단: 참고.** 직접 관찰할 수 없는 결과를 다른 형태로 바꿔 자체 검증한 사례로, 기존 Verification Loop의 사례에 해당한다. 창작 과제 한 건의 관찰이라 소프트웨어 개발 일반에 대한 근거로 쓰지 않는다. 같은 기간 나머지 글은 Datasette 연재·릴리스·인용이며 공통 지침과 관련된 새 주장은 확인하지 못했다.
- Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 표시 11월 6일, 기존 기록과 동일. Andrej Karpathy: [블로그 피드](https://karpathy.bearblog.dev/feed/) 최신 10월 31일, 공통 지침 관련 새 글 없음. Peter Steinberger: [글 목록](https://steipete.me/posts) 최신 2월 14일. Addy Osmani: [블로그 목록](https://addyosmani.com/blog/) 최신 9월 14일. Steve Yegge: [사이트](https://www.yegge.ai/) 최신 표시 11월 24일. Dex Horthy: HumanLayer의 Factory 합류 글은 12월 6일 항목에 이미 기록됨. Boris Cherny·Ryan Lopopolo: 검색에서 12월 신규 원문을 확인하지 못했다. X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. 두 지침 파일은 변경하지 않았다(내용 일치, blob SHA b2553e4273d38771c451d05727e4e1141772c3cd).

### 일일 연구 — 2026-12-27 (KST)

확인일: 2026-12-27. 12월 24~26일 예약 실행은 작업 세션을 시작하지 못해 기록이 없다. 그 기간을 포함해 12월 23일 항목 이후 자료를 확인했고, 실행되지 않은 날을 소급 기록하지 않는다.

- Boris Cherny: [We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html) (2026-12-21, 작성자 본인 블로그. [Willison 인용](https://simonwillison.net/2026/Dec/23/boris-cherny/) 2026-12-23으로 발견). 작성자는 Anthropic에서 병합되는 코드 중 Claude 작성 비율이 Claude Code 출시 당시 한 자릿수에서 15개월 뒤 80% 이상, 현재 거의 100%가 됐다고 말한다. 팀은 장기 로드맵을 포기하고 "반복하며 다음에 무엇을 만들지 정하는 과정"을 개선하는 데 집중하며, 엔지니어의 주된 일은 무엇을 만들지와 가정을 어떻게 검증할지 명확히 하는 것이라고 설명한다. 모든 사람·자동 검사를 통과한 버그를 더 새로운 모델이 리뷰 재실행에서 잡은 사례를 들고, 실수마다 테스트 케이스로 다뤄 같은 실패가 재발하지 않도록 수정을 자동화한다고 쓴다. **편집자 판단: 참고.** 실패를 재발 방지 검사로 전환하는 부분은 기존 Compound Learning·Enforcement와 중복된다. 코드 작성 비율과 로드맵 주기는 한 조직의 자기 보고로, 독립 검증하지 않았고 공통 규칙 근거로 쓰지 않는다.
- Geoffrey Huntley: [the answer to ai is engineering](https://ghuntley.com/answer/) (2026-11-12, 페이지 메타데이터는 UTC 11-11). 기존 기록에 없던 자료다. 작성자는 모델의 선의에 기대기보다 해로운 능력을 제거하라고 하며(예: git 강제 푸시를 막도록 래핑), 루프가 잘못된 결과로 닫히지 않게 pre-commit 훅·정적 분석 같은 결정적 검사를 두고, 단위 테스트가 놓치는 경계 사례는 속성 기반 테스트로, 인프라는 코드로 정의된 운영과 같은 환경에서 검증하라고 설명한다. 격리된 개발 머신 안에서는 권한을 넓혀도 되지만 운영 호스트와 운영 DB에는 에이전트를 연결하지 말라고 경고한다. **편집자 판단: 참고로 채택.** 기존 Controlled Autonomy·Enforcement·Verification Loop의 구체 사례이며 새 원칙은 아니다. 특정 도구(Nix, Hegel, Bombadil)의 효과는 검증하지 않았다.
- Addy Osmani: [Agentic Verification](https://addyo.substack.com/p/agentic-verification) (2026-10-14, Substack). 기존 기록은 addyosmani.com 목록(최신 9월 14일)만 확인해 이 글이 빠져 있었다. 작성자는 병목이 코드 작성에서 정확성 확인으로 옮겨갔다고 보고, 에이전트가 스스로 확인할 수 있는 루프, 속이기 어려운 소수의 고가치 E2E 테스트, "무엇이 일어나면 안 되는지"를 적는 속성 테스트와 구·신 시스템을 비교하는 차등 테스트를 권한다. 테스트가 느리거나 불안정하면 에이전트가 수정 대신 재시도를 배운다고 경고하고, 사람은 모든 diff 대신 증거를 검토한다고 설명한다. **편집자 판단: 참고.** 기존 Verification Loop와 Evidence-Based Completion에 해당한다. "불안정한 테스트는 재시도 학습을 유도한다"는 관찰은 12월 15일 항목의 재시도 횟수 제한과 같은 방향이라 별도 규칙은 추가하지 않는다. 같은 Substack의 [The Code Nobody Reads](https://addyo.substack.com/p/the-code-nobody-reads) (2026-09-28)는 목록만 확인하고 본문은 검토하지 않았다.
- Simon Willison: 12월 22~26일 일별 아카이브([22일](https://simonwillison.net/2026/Dec/22/), [23일](https://simonwillison.net/2026/Dec/23/), [25일](https://simonwillison.net/2026/Dec/25/))를 확인했다. 22일 datasette-export-database 0.3a3 보안 수정은 다른 프로젝트에 통합하던 중 Claude Opus 5.6이 발견했다고 적혀 있고, 25일 영상은 cookiecutter 템플릿·GitHub Actions·Claude Code로 플러그인을 만들고 배포하는 과정을 다룬다. 공통 지침에 반영할 새 주장은 확인하지 못했다. 24·26일 항목은 열어보지 않았다.
- Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 11월 6일로 변화 없음. Karpathy·Steinberger·Lopopolo·Horthy·Yegge: 이번 회차에서 개별 확인하지 않았다(12월 23일 항목 기준 이후 변화 미확인). X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. 세 자료 모두 기존 원칙(결정적 검사, 격리된 권한, 속성·E2E 검증, 실패의 재발 방지 검사화)을 뒷받침하는 사례이며 새 공통 규칙을 정당화하지 않는다. 두 지침 파일은 변경하지 않았다.

### 일일 연구 — 2026-12-29 (KST)

확인일: 2026-12-29. 12월 28일 예약 실행은 PC에 연결되지 않아 기록하지 못했다. 12월 27일 항목 이후 자료와, 기존 기록에 빠져 있던 작성자 본인 자료를 함께 확인했다. 기록되지 않은 날을 소급 기록하지 않는다.

- Simon Willison: [Hacker News 댓글](https://news.ycombinator.com/item?id=51035138#51072289) (2026-12-27, [블로그 보관본](https://simonwillison.net/2026/Dec/27/hn-51072289/)). 작성자는 코딩 에이전트에 크게 의존하면서 기술 부채에 대한 허용도가 크게 낮아졌다고 말한다. 예전에는 기술 부채를 나중에 갚을 단기 거래로 받아들였지만, 이제는 코드·테스트·문서를 함께 고치는 리팩터링을 에이전트에 맡기고 몇 분 뒤 결과를 검토할 수 있다고 설명한다. **편집자 판단: 참고.** 리팩터링 요청에 테스트와 문서 갱신을 함께 포함하는 점은 기존 Verification Loop와 겹친다. 비용이 낮아졌다고 범위 밖 정리를 일상화하면 기존 최소 변경 원칙과 부딪치므로, 부채 정리는 별도 작업으로 범위를 정해 맡기는 편이 맞다. 공통 규칙은 추가하지 않는다. 같은 날 링크된 Armin Ronacher의 글은 관찰 대상 밖이라 근거로 쓰지 않았다.
- Andrej Karpathy: [Sequoia Ascent 2026 summary](https://karpathy.bearblog.dev/sequoia-ascent-2026/) (2026-04-30, 작성자 본인 블로그). 기존 기록은 3월 20일 인터뷰 자동 전사만 다뤘고 이 글은 빠져 있었다. 작성자는 최근 LLM이 "검증할 수 있는 것"을 자동화하므로 테스트·벤치마크·실행 결과처럼 성공 신호가 분명한 작업이 가장 빨리 좋아지고, 모델 능력은 들쭉날쭉해 학습에서 강조되지 않은 영역에서는 이상하게 약할 수 있다고 설명한다. 엔지니어는 명세를 쓰고 계획과 diff를 검토하고 테스트·평가 루프와 권한을 관리하는 감독자 역할을 해야 하며, 생성된 코드를 그대로 받아들이지 않는다고 쓴다. 결제와 사용자를 이메일로 연결한 에이전트 코드를 영구 사용자 ID로 바꾸게 한 사례를 든다. **편집자 판단: 참고로 채택.** 기존 Spec First·Verification Loop·Controlled Autonomy와 중복된다. 성공 신호가 약한 영역(설계 품질, 식별자 선택처럼 테스트가 잡기 어려운 결정)은 사람이 직접 검토한다는 점은 12월 14일 항목의 위험 기반 리뷰 깊이 조절과 같은 방향이다.
- Dex Horthy: [Context engineering with Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy) (2026-07-15, The Pragmatic Engineer 인터뷰). 기존 기록에 없던 자료다. Horthy는 컨텍스트 창을 적게 쓸수록 결과가 대체로 좋고, 큰 창이 모델을 더 똑똑하게 만들지 않는다고 말한다. 긴 세션은 Markdown 문서로 의도적으로 압축해 새 세션에서 이어가고, 조사·설계·계획을 별도 세션으로 나누며, 설계와 아키텍처는 사람이 검토해야 한다고 설명한다. 모델이 "You're completely right!" 같은 말을 반복하면 이미 잘못된 흐름에 빠진 신호이므로 새 세션을 시작하라고 권한다. 아무도 읽지 않은 코드를 배포해 운영 장애 진단에 며칠이 걸린 경험을 교훈으로 들며, 야간 에이전트 구성에서도 병합 전 사람이 모든 PR을 읽는다고 한다. **편집자 판단: 참고로 채택.** 기존 Context Minimalism과 Research-Plan-Implement 흐름에 해당한다. "실수가 이어지면 고치기보다 요약해 새 세션에서 다시 시작한다"는 관찰은 유용하지만 기존 원칙 범위 안이다. 컨텍스트 크기별 수치("dumb zone" 300~400K 등)와 생산성 배수는 인터뷰 속 개인 추정이라 독립 검증하지 않았고 규칙 근거로 쓰지 않는다.
- Geoffrey Huntley: [patch the planet](https://ghuntley.com/patch/) (2026-10-21, 페이지 메타데이터는 UTC 10-20). 기존 기록에 없던 자료다. 작성자는 인증서 관련 보안 사고 대응에서, 자연어 요청 한 번으로 자기 NixOS 장비들의 영향 여부를 확인하고 수정 계획과 수정까지 진행했다고 설명한다. 어려운 부분은 전이 의존성이며, 무언가를 만들면 그것이 의존하는 모든 것까지 소유하는 것이라고 쓴다. 임시 우회 패치는 AGENTS.md에 기록해 두고 며칠 뒤 에이전트가 제거하게 한다고 말한다. **편집자 판단: 참고.** 임시 조치를 지침 파일에 기록하고 나중에 제거하는 방식은 기존 Compound Learning의 사례다. 사고 관련 사실관계와 패치·자동 배포 흐름의 안전성은 검증하지 않았고, 자동 배포는 프로젝트별 권한 정책에 맡긴다.
- Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 11월 6일로 변화 없음. Andrej Karpathy: [블로그 피드](https://karpathy.bearblog.dev/feed/) 최신 10월 31일로 변화 없음. Peter Steinberger: [글 목록](https://steipete.me/posts) 최신 2월 14일로 변화 없음. Simon Willison: [12월 27일 아카이브](https://simonwillison.net/2026/Dec/27/)는 확인했고 12월 28일 아카이브는 열리지 않았다. Boris Cherny·Ryan Lopopolo·Steve Yegge·Addy Osmani: 이번 회차에서 개별 신규 원문을 확인하지 못했다. X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. 네 자료 모두 기존 원칙(검증 가능한 성공 신호, 감독자로서의 검토, 컨텍스트 최소화와 세션 분리, 임시 조치의 기록과 제거)을 뒷받침하는 사례이며 새 공통 규칙을 정당화하지 않는다. 두 지침 파일은 변경하지 않았다.

### 일일 연구 — 2026-12-30 (KST)

확인일: 2026-12-30. 12월 29일 항목 이후 자료와, 기존 기록에 빠져 있던 작성자 본인 자료를 확인했다.

- Simon Willison: [Datasette video advent calendar retrospective](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/) (2026-12-29). 작성자는 12월 1~25일 영상 시리즈 후반부 편집을 Claude Code와 Codex에 맡겼고, 결과가 자신의 수작업 편집과 "비슷하거나 약간 낫다"고 평가한다. 모델은 오디오 입력을 받지 못해도 파형 이미지와 오디오 분석 코드로 편집했고, 영상별 피드백을 이어받도록 한 대화를 길게 유지했다고 쓴다. 자막과 프레임으로 만든 대본 페이지는 미리보기 서버에서 모두 검토했고, 이 반복 작업을 나중에 skill로 추출했으며, 공개 전 비공개 업로드로 최종 확인했다고 설명한다. **편집자 판단: 참고.** 직접 관찰할 수 없는 결과를 다른 형태로 바꿔 확인하는 점은 12월 23일 항목과 같은 사례이고, 반복된 작업을 skill로 추출하는 점은 기존 Compound Learning과 겹친다. 같은 대화를 길게 유지하는 방식은 12월 29일 항목의 컨텍스트 최소화·세션 분리 권고와 다른 방향이지만, 영상 편집이라는 비코딩 작업 한 건의 관찰이라 기존 원칙을 바꾸는 근거로 쓰지 않는다. 같은 기간 배포한 Datasette 기능을 에이전트가 작성·테스트했는지는 글에 적혀 있지 않다. 12월 28일 아카이브는 열리지 않았다.
- Boris Cherny: [I am often wrong](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html) (2026-09-19, 작성자 본인 블로그). 기존 기록에 없던 자료다. 작성자는 정보 파악, 부족한 정보 수집, 문제 정의, 단순한 접근 정의, 목표 설정, 실행을 반복하고 새 데이터가 들어오면 판단을 고친다고 설명한다. 가장 흔한 실패로 "문제를 명확히 정의하지 않는 것"과 "명확하고 단순한 접근을 정의하지 않는 것"을 들고, 계획을 세운 본인은 불명확함을 알아차리기 어려워 외부 피드백이 중요하다고 쓴다. 코딩 에이전트를 직접 다루지는 않는다. **편집자 판단: 참고.** 기존 Spec First·Simplicity First·독립 리뷰와 중복되며 새 규칙은 추가하지 않는다.
- Andrej Karpathy: [블로그 피드](https://karpathy.bearblog.dev/feed/) 최신 10월 31일로 변화 없음. Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 11월 6일로 변화 없음. Peter Steinberger: [글 목록](https://steipete.me/posts) 최신 2월 14일로 변화 없음. Steve Yegge: [사이트](https://www.yegge.ai/) 최신 11월 24일로 변화 없음. Geoffrey Huntley: [블로그 목록](https://ghuntley.com/) 상단 세 글은 기존 기록에 있고, 네 번째 글(구독 풀링·지역 용량 제한 우회)은 날짜가 표시되지 않으며 공통 지침 주제와 관련이 없어 열어보지 않았다. Addy Osmani: [Substack 목록](https://addyo.substack.com/archive)은 12월 14일 저장본만 받아 최신 10월 14일까지 확인했다. Boris Cherny: [블로그 목록](https://borischerny.com/) 최신 12월 21일로 기존 기록과 같다. Ryan Lopopolo·Dex Horthy: 검색에서 12월 29일 이후 작성자 본인 원문을 확인하지 못했다. X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. 두 자료 모두 기존 원칙(관찰할 수 없는 결과의 변환 검증, 반복 작업의 skill화, 문제와 단순한 접근의 명확한 정의)을 뒷받침하는 사례이며 새 공통 규칙을 정당화하지 않는다. 두 지침 파일은 변경하지 않았다.

### 일일 연구 — 2026-12-31 (KST)

확인일: 2026-12-31. 12월 30일 항목 이후 자료와, 기존 기록에 빠져 있던 작성자 본인 자료를 확인했다.

- Addy Osmani: [The Code Nobody Reads](https://addyo.substack.com/p/the-code-nobody-reads) (2026-09-28, Substack). 12월 27일 항목에서 목록만 확인하고 본문을 검토하지 않았던 글이다. 작성자는 에이전트가 만든 코드를 모든 줄 읽는 것만이 유일한 리뷰 방식은 아니며 일부 변경은 에이전트가 1차 리뷰를 맡을 수 있다고 본다. 다만 모든 변경에는 배포 결정을 책임지는 사람이 있어야 하고, 검증은 모델 자신의 출력이 아니라 모델 바깥의 독립 검사에서 나와야 하며, 코드를 쓴 같은 에이전트가 쓴 테스트는 증명력이 약하다고 쓴다("Agents do the first pass and humans cover blast radius."). 운영에서 실패하는 코드가 diff에서는 멀쩡해 보이는 경우가 많다고도 말한다. 본문 전체가 열람 가능했고, 받은 페이지는 2026-11-26 저장본이다. **편집자 판단: 참고.** 사람은 영향 범위가 큰 부분과 증거를 검토한다는 점은 12월 14일 항목의 위험 기반 리뷰 깊이 조절, 12월 13일 항목의 수정자·검증자 분리와 중복된다. "같은 작성자가 쓴 테스트만으로는 완료 근거가 약하다"는 관찰은 기존 Verification Loop·독립 리뷰 범위 안이라 새 규칙은 추가하지 않는다.
- Geoffrey Huntley: [state of agentic coding #11: the curiosity test, lisp, and labs that can't fail](https://ghuntley.com/toronto/) (2026-10-16, 페이지 수정일 10-22). 기존 기록에 없던 자료로, Armin Ronacher·Ben Vinegar 팟캐스트 11화를 정리한 글이며 중간부터 구독자 전용이라 전문은 확인하지 못했다. 공개 부분에서 작성자 본인은 "Markdown is not a spec", "code is the spec"이라고 말하고, AGENTS.md와 상당수 skill은 모델이 새로 나올 때마다 지우고 다시 써야 한다는 의견을 스스로 "hot take"로 제시한다. 실행 중인 Lisp 이미지에 LLM을 연결해 식 평가와 함수 정의 두 도구만으로 루프를 돌리는 실험도 소개한다. 게스트(Ronacher)의 "LLM은 계약의 형태와 API의 사람다운 감각에 약하다"는 발언은 관찰 대상 밖 인물의 주장이라 근거로 쓰지 않는다. **편집자 판단: 보류.** 모델 교체 때 지침을 재평가하는 방향은 기존 10번(대표 작업 비교 검증·재평가)과 같지만, 매번 전면 삭제하는 방식은 12월 7일 항목에서 이미 일반화하지 않기로 한 것과 같은 주장이고 효과 근거도 제시되지 않았다. "코드가 명세"라는 주장은 기존 Spec First와 표현상 부딪치지만, 기존 원칙은 수용 조건을 먼저 정하라는 뜻이라 실질 충돌로 보지 않는다. 공통 규칙은 바꾸지 않는다.
- Simon Willison: [12월 30일 아카이브](https://simonwillison.net/2026/Dec/30/)는 인용 2건과 메모 1건이다. 메모는 음성으로 3D 모델링 앱을 조작한 경험이고, 인용 중 Amos Wenger의 글은 관찰 대상 밖 인물이라 근거로 쓰지 않는다. 공통 지침과 관련된 작성자 본인의 새 주장은 없다.
- Andrej Karpathy: [블로그 피드](https://karpathy.bearblog.dev/feed/) 최신 10월 31일로 변화 없음. Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 11월 6일로 변화 없음. Boris Cherny: [블로그 목록](https://borischerny.com/) 최신 12월 21일로 변화 없음. Peter Steinberger: [글 목록](https://steipete.me/posts) 최신 2월 14일로 변화 없음. Steve Yegge: [사이트](https://www.yegge.ai/) 최신 11월 24일로 변화 없음. Addy Osmani: [Substack 목록](https://addyo.substack.com/archive)은 12월 14일 저장본만 받아 최신 10월 14일까지 확인했다. Geoffrey Huntley: [블로그 목록](https://ghuntley.com/) 상위 다섯 글 중 위 글 외에는 기존 기록에 있거나 주제와 무관하다. Ryan Lopopolo·Dex Horthy: 검색에서 작성자 본인 신규 원문을 찾지 못했다(검색 결과가 무관한 동명이인 위주). X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. Osmani 글은 기존 독립 검증·위험 기반 리뷰의 사례이고, Huntley의 지침 전면 삭제 주장은 근거 없는 의견이라 보류한다. 두 지침 파일은 변경하지 않았다.

### 일일 연구 — 2027-01-01 (KST)

확인일: 2027-01-01. 12월 31일 항목 이후 자료와, 기존 기록에 빠져 있던 작성자 본인 자료를 확인했다.

- Geoffrey Huntley: [9,502 programming languages in one self-reproducing loop](https://ghuntley.com/quine/) (페이지 메타데이터 발행 2026-12-31 13:54 UTC, 화면 표기 2027-01-01). 본문 전체 공개. 작성자는 LLM이 현존하는 모든 프로그래밍 언어로 프로그래밍할 수 있다고 주장하며("Syntax was never the moat people thought it was, and it definitely isn't the bottleneck now."), 병목은 "the loop and the back-pressure"라고 쓴다. 방법은 에이전트에게 바이트 단위로 정확한 피드백을 주고 출력이 마지막 바이트까지 일치할 때까지 반복시키는 것이며, 각 단계는 오프라인 Wasm 샌드박스에서 실행하고 출력이 바이트 단위로 일치할 때만 연쇄가 닫힌다고 설명한다. **편집자 판단: 참고.** 판별 가능한 정답과의 정확 비교를 루프의 종료 조건으로 삼고 실행을 격리하는 점은 기존 Verification Loop·Enforcement·Controlled Autonomy의 사례다. 정답이 바이트 단위로 정해진 quine 과제라는 특수한 조건이라, 성공 신호가 흐린 일반 개발 작업에 대한 근거로 쓰지 않는다. "모든 언어를 다룰 수 있다"는 주장은 독립 검증하지 않았다.
- Peter Steinberger: [Shipping at Inference-Speed](https://steipete.me/posts/2025/shipping-at-inference-speed) (2025-12-28, 작성자 본인 블로그). 기존 기록은 글 목록의 최신 글(2026-02-14)만 확인해 이 글이 빠져 있었다. 작성자는 직접 만든 CLI를 에이전트가 호출해 출력을 확인하게 해 루프를 닫는다고 쓰고("Agents can call it directly and verify output - closing the loop."), 한 번에 해결하지 못한 결과는 의심한다고 말한다. 프로젝트별 문서를 docs 폴더에 두고 스크립트와 AGENTS 지침으로 읽게 하며, 계획 모드 대신 대화로 탐색·계획한 뒤 구현을 지시하거나 계획을 문서로 먼저 쓰게 한다고 설명한다. 생성된 코드는 대부분 읽지 않고 스트림과 핵심 부분만 보며, 다시 읽는 과정이 리뷰 역할을 해 버그를 찾는다고 하고, 막히면 별도 모델 CLI로 두 번째 의견을 받는다고 쓴다. 되돌리기·체크포인트를 거의 쓰지 않고 main에 직접 커밋하며, 다중 에이전트 오케스트레이션에는 "usually I'm the bottleneck"이라며 회의적이다. **편집자 판단: 부분 참고, 일부 보류.** 출력 확인용 CLI로 루프를 닫는 점과 문서를 통한 컨텍스트 제공은 기존 Verification Loop·Context Minimalism과 겹친다. main 직접 커밋과 코드를 거의 읽지 않는 방식은 기존 독립 리뷰·위험 기반 리뷰 원칙과 상충하며, 시스템 구조를 잘 아는 개인 프로젝트 작성자 한 명의 작업 방식이라 일반화하지 않는다. 긴 세션 유지가 문제없다는 관찰은 특정 모델 버전에 대한 개인 경험으로, 12월 29일 항목의 컨텍스트 최소화 권고를 바꾸는 근거로 쓰지 않는다.
- Simon Willison: [12월 월별 아카이브](https://simonwillison.net/2026/Dec/)는 12월 31일 06:13 UTC 저장본만 받아 12월 31일 항목은 확인하지 못했고, [12월 31일 일별 아카이브](https://simonwillison.net/2026/Dec/31/)는 열리지 않았다. 12월 30일 항목은 12월 31일 기록에 이미 있다.
- Andrej Karpathy: [블로그 피드](https://karpathy.bearblog.dev/feed/) 최신 10월 31일로 변화 없음. Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 11월 6일로 변화 없음. Boris Cherny: [블로그 목록](https://borischerny.com/) 최신 12월 21일로 변화 없음. Steve Yegge: [사이트](https://www.yegge.ai/) 최신 11월 24일로 변화 없음. Addy Osmani: [Substack 목록](https://addyo.substack.com/archive)은 12월 14일 저장본으로 최신 10월 14일까지 확인했다. Ryan Lopopolo: 검색 결과가 기존 발표의 제3자 요약 위주라 작성자 본인 신규 원문을 찾지 못했다. Dex Horthy: 이번 회차에서 개별 확인하지 않았다. 여러 목록이 저장본으로 반환돼 12월 31일 이후 게시물이 빠졌을 수 있다. X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. Huntley 글은 정확 비교를 종료 조건으로 삼는 검증 루프의 사례이고, Steinberger 글의 main 직접 커밋·최소 리뷰 방식은 기존 원칙과 상충하지만 개인 작업 방식이라 보류한다. 두 지침 파일은 변경하지 않았다.

### 일일 연구 — 2027-01-02 (KST)

확인일: 2027-01-02. 1월 1일 항목 이후 자료와, 기존 기록에 빠져 있던 작성자 본인 자료를 확인했다.

- Simon Willison: [12월 31일 일별 아카이브](https://simonwillison.net/2026/Dec/31/)를 이번에 확인했다(1월 1일 19:34 UTC 저장본). 항목은 세 개다. [unkernel](https://simonwillison.net/2026/Dec/31/unkernel/) (2026-12-31 23:47, 사이트 표기)에서 작성자는 Linux 커널을 WebAssembly로 컴파일한 프로젝트를 소개하며 "I'm also excited about its potential application as a robust sandbox for server-side code."라고 쓴다. 가능성에 대한 기대이며 코딩 에이전트의 코드 실행에 써 본 결과는 아니다. [Grok 5 and River-1-Base](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)는 모델 출시 소식이라 발췌만 확인했고, 나머지 하나는 관련 없는 게시물이다. **편집자 판단: 참고.** 12월 12일 항목의 실행 환경 격리(Controlled Autonomy·Enforcement) 후보 구현이 하나 늘어난 것일 뿐, 안전성이 검증된 것이 아니라 공통 규칙은 바꾸지 않는다.
- Andrej Karpathy: [2025 LLM Year in Review](https://karpathy.bearblog.dev/year-in-review-2025/) (2025-12-19, 작성자 본인 블로그). 기존 기록에 없던 자료다. 작성자는 2025년에 검증 가능한 보상을 이용한 강화학습(RLVR)이 주요 학습 단계가 됐다고 정리하고, 벤치마크는 검증 가능하기 때문에 그 자체에 최적화되기 쉬워 신뢰를 잃었다고 쓴다("Training on the test set is a new art form."). Claude Code를 LLM 에이전트의 첫 설득력 있는 사례로 들고, 에이전트는 클라우드 컨테이너보다 기존 맥락·데이터·설정이 있는 개발자 자신의 머신에서 도는 편이 맞다고 본다. 코드를 읽지 않고 자연어로 만드는 vibe coding이 소프트웨어와 직무를 바꿀 것이라고도 쓴다. **편집자 판단: 참고.** 검증 가능한 성공 신호가 있는 작업이 잘 된다는 관찰은 12월 29일 항목(Sequoia Ascent 요약)과 같다. 벤치마크가 최적화 대상이 되면 신호가 오염된다는 점은, 에이전트가 볼 수 있는 테스트만으로 완료를 판단하지 않는다는 기존 독립 검증 원칙과 같은 방향이다. 로컬 실행 선호는 12월 12일 항목의 실행 격리 권고와 긴장 관계이지만, 작성자의 제품 방향 평가이지 안전 기준이 아니라 기존 격리·권한 정책을 바꾸는 근거로 쓰지 않는다. vibe coding은 개인 프로토타입 맥락의 주장이라 공통 지침 근거로 쓰지 않는다.
- Addy Osmani: [Agentic Skill Decay](https://addyo.substack.com/p/agentic-skill-decay) (2026-08-31, Substack, 본문 전체 공개, 받은 페이지는 2026-11-18 저장본). 기존 기록은 Substack 목록의 최근 세 글만 다뤄 이 글이 빠져 있었다. 작성자는 에이전트가 작업을 끝내도 엔지니어의 역량은 쌓이지 않을 수 있으므로 연습을 의도적으로 해야 한다고 쓰고("When a task is finished, it doesn't necessarily mean that you have learned something."), 프롬프트 전에 가설을 세우고 diff를 읽고 실패를 예측하며, 에이전트에게 이유 설명을 요청하고, 배운 것을 테스트·lint 규칙·문서처럼 대화 밖에서 남는 형태로 남기라고 권한다. 본문이 인용한 2026년 Anthropic 연구 결과는 원문을 확인하지 않았다. **편집자 판단: 참고.** 교훈을 테스트·규칙으로 고정하는 점은 기존 Compound Learning·Enforcement와 중복된다. 사람의 학습 습관에 관한 권고라 에이전트 행동 지침에는 추가하지 않는다.
- Dex Horthy: [dex still thinks long running coding agents stink](https://aaif.io/blog/dex-still-thinks-long-running-coding-agents-stink) (2026-09-10, Agentic AI Foundation 편집장 Alex Salkever의 인물 기사, Horthy 발언 직접 인용). 기존 기록에 없던 자료다. Horthy는 에이전트가 디버깅·테스트 작성 같은 범위가 정해진 작업에는 강하지만 긴 변경 연쇄에서는 코드베이스를 망가뜨리는 경향이 있고, 나쁜 코드가 다음 코드의 선례가 된다고 말한다("Each slop pattern in your codebase increases the chance that more code is also going to be sloppy"). 가볍게 감독한 "software factory"를 서너 달 운영하다 보관 처리한 경험을 들고, 진짜 병목은 검증이며 취향 수준의 실패는 잡기 어렵다고 설명한다. 기사에 인용된 벤치마크 통과율은 표본이 작다고 본인이 단서를 달았고 독립 검증하지 않았다. **편집자 판단: 참고.** 작업 범위를 좁히고 사람이 설계를 검토한다는 점은 12월 29일 항목의 같은 인물 인터뷰, 기존 Context Minimalism·위험 기반 리뷰와 중복된다. "나쁜 패턴이 선례로 퍼진다"는 관찰은 기존 최소 변경·Enforcement(반복 위반의 검사화)로 다룰 수 있어 새 규칙은 추가하지 않는다.
- Andrej Karpathy: [블로그 피드](https://karpathy.bearblog.dev/feed/) 최신 10월 31일로 변화 없음. Mitchell Hashimoto: [글 목록](https://mitchellh.com/writing) 최신 11월 6일로 변화 없음. Boris Cherny: [블로그 목록](https://borischerny.com/) 최신 12월 21일로 변화 없음. Geoffrey Huntley: [블로그 목록](https://ghuntley.com/) 상위 여섯 글이 모두 기존 기록에 있거나 주제와 무관하다. Peter Steinberger: [글 목록](https://steipete.me/posts) 최신 2월 14일로 변화 없음. Steve Yegge: [사이트](https://www.yegge.ai/) 최신 11월 24일로 변화 없음. Addy Osmani: [Substack 목록](https://addyo.substack.com/archive)은 12월 14일 저장본으로 최신 10월 14일까지 확인했다. Ryan Lopopolo: 검색에서 작성자 본인 신규 원문을 찾지 못했다. 여러 목록이 1월 1일 또는 그 이전 저장본으로 반환돼 그 이후 게시물이 빠졌을 수 있다. X 직접 열람, 유료·비색인 글, 저장소 커밋 전수 조사는 하지 않았으므로 신규 자료 부재를 단정하지 않는다.

**결정:** 기존 공통 원칙과 Enforcement 유지. 네 자료 모두 기존 원칙(실행 격리, 최적화로 오염되지 않는 독립 검증, 교훈의 검사화, 좁은 작업 범위와 사람의 설계 검토)을 뒷받침하는 사례이며 새 공통 규칙을 정당화하지 않는다. 두 지침 파일은 변경하지 않았다.
