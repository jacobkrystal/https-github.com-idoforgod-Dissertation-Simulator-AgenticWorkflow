# Hotel Seoul Clark — Harness Engineering Rules

> 본 문서는 Hotel Seoul Clark 운영 자동화 시스템의 **최상위 규칙**이다.
> 이수형 목사님의 Hoanta 작가 시스템을 벤치마킹하여, 호텔 민원 응대를
> Human-in-the-Loop(HITL) 방식으로 자동화한다.
>
> 모든 하위 모듈·에이전트·스크립트는 아래 10개 규칙을 **예외 없이** 준수한다.

---

## Project Context

- **대상 호텔**: Hotel Seoul Clark
- **벤치마크**: Hoanta 작가 시스템 (이수형 목사)
- **도메인**: 호텔 민원 응대 자동화 (Complaint Response Automation)
- **패러다임**: 3안 제시 → Human 체크박스 선택 → 로그 확정
- **AI 자율성**: 제한적 (Suggestion-only). 최종 결정권은 항상 Human 운영자.

---

## 10 Core Rules (Harness Engineering)

### Rule 1 — 체크박스 없는 AI 결정은 시스템에 저장하지 않는다
AI가 생성한 응답·분류·조치 제안은 Human 운영자의 체크박스 승인 없이
영속 저장소(DB, 로그 파일, 고객 커뮤니케이션 채널)에 **절대 기록되지 않는다**.
승인 전 상태는 `pending_decisions` 테이블에만 존재하며, TTL 24시간 후 자동 폐기.

### Rule 2 — 모든 AI 응답의 수용률과 거부율을 기록한다
Human 운영자가 3안 중 선택(accept) 또는 전면 거부(reject)하는 모든 행위를
`decision_metrics` 테이블에 기록한다. 일간·주간·월간 리포트로 집계하여
AI 제안의 품질을 지속 모니터링하고, 수용률 70% 미만 카테고리는 재학습 큐에 등록.

### Rule 3 — 백업은 작업 전 필수, git commit으로 관리한다
코드·데이터 스키마·프롬프트 템플릿의 모든 변경은 작업 **시작 전** git commit으로
현재 상태를 보존한다. DB 스키마 변경 시 `alembic` 마이그레이션 + SQL dump 병행.
프로덕션 배포 전에는 반드시 staging 환경에서 rollback 시나리오 검증 완료.

### Rule 4 — 민원 응대는 3안 제시 → 체크박스 선택 → 로그 저장 순서
모든 민원에 대해 AI는 **정확히 3개**의 응대안을 생성한다(톤 다양성 강제: 공식/친근/사과).
운영자는 체크박스 UI로 정확히 1개를 선택(또는 "모두 거부 + 직접 작성")하며,
선택된 안은 `complaint_responses` 테이블에 `selected_option`, `operator_id`, `timestamp`와 함께 기록.

### Rule 5 — Python/FastAPI 백엔드, Next.js 프런트엔드 사용
기술 스택은 **고정**이다. 백엔드는 Python 3.11+ / FastAPI / SQLAlchemy / Alembic,
프런트엔드는 Next.js 14+ (App Router) / TypeScript / TailwindCSS.
대체 프레임워크(Django, Express, Vue 등) 도입 제안은 사용자 승인 없이 금지.

### Rule 6 — 게스트 PII는 마스킹된 형태로만 LLM에 전달한다
호텔 투숙객의 이름·전화번호·객실번호·예약번호 등 PII는 LLM 프롬프트에
원본 그대로 전달되지 않는다. 전처리 단계에서 `{{GUEST_NAME}}`, `{{ROOM_NO}}` 등
플레이스홀더로 치환한 뒤 LLM 호출. 응답 후 후처리에서 역치환.
원본 PII는 백엔드 세션 컨텍스트에만 보관하며, 로그·분석 데이터에서 제외.

### Rule 7 — 응대 품질 검증은 Two-Layer Gate로 보장한다
생성된 3안은 다음 두 게이트를 모두 통과해야 운영자 UI에 노출된다:
- **L1 (결정론적 P1)**: 금칙어 필터, 호텔 정책 위반 키워드, 톤 다양성 검증(3안이 서로 달라야 함)
- **L2 (LLM 자기검증)**: Critic 에이전트가 각 안의 공손도·정확성·실행 가능성을 0-10 점수화
어느 한 게이트라도 탈락한 안은 재생성(최대 2회), 이후에도 실패 시 운영자에게 "AI 응답 불가" 알림.

### Rule 8 — 응대 소요 시간 SLA를 강제한다
민원 접수 → 3안 제시까지 **30초 이내**, 운영자 선택 → 고객 전송까지 **5초 이내**를
SLA로 설정한다. 30초 초과 시 "응답 지연 알림"을 운영자 대시보드에 표시하고,
해당 케이스는 `latency_incidents` 테이블에 기록. LLM 호출 타임아웃은 20초,
폴백으로 templated response(FAQ 기반) 제공.

### Rule 9 — 호텔 지식베이스(Knowledge Base)는 Single Source of Truth다
객실 정책, 취소 규정, 편의시설 안내, VIP 응대 매뉴얼 등은 `kb/` 디렉터리의
마크다운 파일에 단일 소스로 관리한다. LLM은 RAG(retrieval)를 통해서만 참조하며,
프롬프트에 정책을 하드코딩 **금지**. KB 업데이트는 PR + 운영팀 리뷰 필수,
버전 태그(`kb-v1.0`, `kb-v1.1`)로 히스토리 관리.

### Rule 10 — 운영자 오버라이드는 항상 최우선이며 추적 가능해야 한다
운영자가 3안을 모두 거부하고 직접 작성한 응답은 `operator_override = true`로 마킹되고,
거부 사유(`rejection_reason`) 입력을 **강제**한다. Override 기록은 주간 회의에서
리뷰하여 프롬프트·KB·분류기 개선 입력으로 사용. AI가 operator override를
"학습 없이 무시"하는 것은 금지 — 매 주기 reject pattern 분석 리포트 자동 생성.

---

## Enforcement

- 위 규칙은 **코드 리뷰 체크리스트**로 변환되어 모든 PR에 적용된다.
- CI 파이프라인에 `validate_harness_rules.py`를 추가하여 규칙 1·2·4·6 자동 검증.
- 규칙 위반 발견 시 즉시 롤백 + 인시던트 로그 기록.
- 본 문서의 수정은 운영팀(Hotel Operations) + 개발팀(Engineering) 양측 승인 필수.

---

## References

- 상위 프레임워크: `../CLAUDE.md` (AgenticWorkflow 부모 시스템)
- 공통 에이전트 지시서: `../AGENTS.md`
- 벤치마크 시스템: Hoanta Writer System (이수형 목사)
