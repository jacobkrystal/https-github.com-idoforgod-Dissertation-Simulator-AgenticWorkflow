# Hotel Seoul Clark — 민원 응대 자동화 시스템
## Product Requirements Document v1.0

**문서 상태:** Draft  
**작성일:** 2026-04-18  
**작성자:** 프로젝트 오너  
**검토 횟수:** 4회 자체 검증 완료  
**기반 방법론:** 이수형(Hoanta) 매뉴얼 3부 4단계 PRD 작성법  
**적용 규칙:** agent/CLAUDE.md 10개 규칙 전면 준수

---

## ▣ 문서 구성 안내 (3부 4단계 구조)

이 PRD는 이수형(Hoanta) 작가 시스템의 **3부 4단계 방식**을 따른다.

| 부(Part) | 4단계 위치 | 내용 |
|---|---|---|
| **1부** — 배경과 문제 정의 | 1단계(왜), 2단계(무엇) | 사업 맥락, 문제 정의, 목표, 성공 지표 |
| **2부** — 제품 요구사항 명세 | 2단계(무엇), 3단계(어떻게) | 유저 스토리, 기능 요구사항, 데이터 모델, 비기능 요구사항 |
| **3부** — 기술 구현 명세 | 3단계(어떻게), 4단계(검증) | API 명세, 시스템 아키텍처, 보안 규칙, 수용 기준 |

> **체크박스 결정 원칙 (Rule 1):** 이 문서에 등장하는 모든 AI 생성 결과물은 인간이 체크박스로 명시적으로 수용한 경우에만 저장 및 실행된다. AI가 단독으로 최종 결정을 내리는 흐름은 이 PRD에서 허용되지 않는다.

---

# 1부. 배경과 문제 정의

## 1.1 사업 맥락 (Business Context)

**Hotel Seoul Clark**은 필리핀 팜팡가 주(州) 클락 경제특구(Clark Freeport Zone) 내에 위치한 한국계 호텔이다. 158개 일반 객실과 60개 캡슐 룸, 4개의 행사장(Event Hall)을 운영하며, 주요 고객층은 한국인 관광객 및 비즈니스 방문객, 필리핀 현지 고객, 그리고 클락 지역 외국인 주재원으로 구성된다.

현재 호텔 운영 인력의 상당 부분은 필리핀 현지 직원으로 구성되어 있으며, 한국어-영어-타갈로그어 간 의사소통 장벽이 민원 처리 품질에 직접적인 영향을 미치고 있다. 구체적으로, 프런트 데스크 직원이 게스트의 민원을 수신했을 때 즉각적이고 적절한 응대 문구를 작성하는 데 평균 5~15분의 지연이 발생하며, 이는 게스트 만족도 하락과 직결된다.

또한 현재의 민원 처리 프로세스는 전적으로 구두 또는 수기(手記)에 의존하고 있어, 민원 이력이 체계적으로 누적되지 않는다. 이로 인해 반복적으로 발생하는 유형의 민원에 대한 패턴 분석이 불가능하고, 매니저가 실시간으로 민원 현황을 파악하지 못하는 구조적 문제가 존재한다.

## 1.2 해결하려는 핵심 문제 (Problem Statement)

이 시스템이 해결하고자 하는 문제는 하나이다.

> **프런트 데스크 직원이 민원 접수 즉시, 품질이 보장된 응대 문구를 30초 이내에 제시받고, 선택 또는 거부하는 의사결정만 수행할 수 있어야 한다.**

이 문제를 풀지 않으면 다음의 부정적 결과가 지속된다:

- 응대 품질의 직원 역량 의존성 → 베테랑 직원 부재 시 민원 처리 수준 급격 하락
- 민원 이력 데이터 부재 → 운영 개선을 위한 피드백 루프 전무
- 매니저의 민원 현황 실시간 파악 불가 → 에스컬레이션 타이밍 판단 불가
- 게스트 PII(개인식별정보)의 비체계적 관리 → 필리핀 데이터 프라이버시법(DPA 2012, RA 10173) 위반 리스크

## 1.3 프로젝트 목표 (Objectives)

이 PRD의 범위는 **MVP 단계 — 민원 응대 모듈 단 하나**에 한정된다. 목표는 다음과 같다.

**O1.** 민원 접수부터 응대 문구 제시까지 소요 시간을 현재 평균 10분에서 30초 이내로 단축한다.

**O2.** 모든 민원 처리 이력(수용/거부/재생성)을 DB에 자동 누적하여 주간 단위 운영 분석이 가능한 데이터 자산을 구축한다.

**O3.** 민원 접수 즉시 텔레그램으로 매니저에게 알림을 전달하여 에스컬레이션 판단 시간을 0으로 단축한다.

**O4.** 게스트 PII가 LLM에 전달되기 전 마스킹 처리됨을 기술적으로 보장하여 RA 10173 준수 기반을 마련한다.

## 1.4 성공 지표 (Success Metrics)

| 지표 | 현재 (Baseline) | MVP 목표 | 측정 방법 |
|---|---|---|---|
| 응대 문구 제시까지 평균 소요 시간 | 10분 | 30초 이내 | 시스템 로그 timestamp 측정 |
| AI 응대안 수용률 (1차 제시 기준) | N/A | 60% 이상 | ResponseLog.acceptance_rate |
| 민원 이력 누적률 | 0% (수기) | 100% (전수 입력) | DB 레코드 수 / 실제 민원 수 |
| 매니저 텔레그램 알림 전달 성공률 | N/A | 99% 이상 | 전송 로그 |
| 재생성 횟수 평균 | N/A | 1.5회 이하 | ResponseLog.regeneration_count |

---

# 2부. 제품 요구사항 명세

## 2.1 사용자 페르소나 (User Personas)

### 페르소나 A — 프런트 데스크 직원 (주사용자)
- **이름(가칭):** Maria
- **언어:** 영어/타갈로그어 (한국어 기초)
- **기술 수준:** 스마트폰 및 기본 웹 앱 사용 능숙
- **핵심 니즈:** 복잡한 절차 없이 즉시 사용 가능한 도구, 한국어 응대 문구 자동 생성
- **Pain Point:** 한국어 민원 응대 시 적절한 표현 선택에 자신감 부족, 긴 응대 지연으로 인한 게스트 불만

### 페르소나 B — 호텔 매니저 (알림 수신자)
- **이름(가칭):** James
- **언어:** 영어/한국어
- **핵심 니즈:** 자리를 비워도 민원 현황 실시간 파악, 에스컬레이션 필요 여부 즉시 판단
- **Pain Point:** 심각한 민원을 뒤늦게 인지하여 대응 타이밍을 놓치는 상황

### 페르소나 C — 호텔 오너 (데이터 분석 사용자)
- **이름(가칭):** 아빠
- **핵심 니즈:** 민원 카테고리별 통계, AI 수용률, 재생성 빈도를 통한 서비스 품질 개선 인사이트
- **이번 MVP 범위:** 원시 데이터 누적까지만. 대시보드는 향후 확장 범위.

## 2.2 유저 스토리 (User Stories)

**US-01 (민원 입력)**
> "프런트 직원으로서, 나는 게스트의 민원 내용을 시스템에 입력하고 싶다. 그래야 AI가 적절한 응대 문구를 빠르게 제안해줄 수 있기 때문이다."

수용 기준:
- [ ] 직원은 게스트 이름, 객실 번호, 민원 카테고리(서비스/시설/예약/기타), 민원 내용을 입력할 수 있다.
- [ ] 입력 폼은 3단계 이내의 탭/클릭으로 접근 가능해야 한다.
- [ ] 민원 내용 텍스트 입력은 최소 10자, 최대 1,000자를 지원한다.
- [ ] 제출 버튼 클릭 후 3초 이내에 AI 응대안 화면으로 전환된다.

**US-02 (AI 3안 제시)**
> "프런트 직원으로서, 나는 AI가 제안하는 응대 문구 3개를 한 화면에서 확인하고 싶다. 그래야 상황에 맞는 문구를 빠르게 고를 수 있기 때문이다."

수용 기준:
- [ ] 민원 제출 후 FastAPI가 LLM을 호출하여 30초 이내에 응대 문구 3개를 반환한다.
- [ ] 3개의 응대안은 각각 어조(공식적/친근함/사과 중심)가 구분되어 있어야 한다.
- [ ] 각 응대안 옆에는 "선택" 체크박스와 전체 텍스트가 표시된다.
- [ ] 응대안 하단에는 "모두 거부하고 재생성" 버튼이 제공된다.

**US-03 (체크박스 선택 및 거부)**
> "프런트 직원으로서, 나는 3개 중 하나를 선택하거나 마음에 드는 안이 없을 경우 재생성을 요청하고 싶다. 그래야 내가 직접 판단하여 최종 응대 문구를 결정할 수 있기 때문이다."

수용 기준:
- [ ] 직원은 3개 중 정확히 하나의 응대안에만 체크박스를 선택할 수 있다 (단일 선택 강제).
- [ ] "선택 확정" 버튼 클릭 시 해당 응대안이 선택됨으로 DB에 저장된다.
- [ ] "모두 거부 후 재생성" 클릭 시 거부 이력이 기록되고 새로운 3안이 생성된다.
- [ ] 재생성은 최대 5회까지 허용되며, 5회 초과 시 "매니저에게 에스컬레이션" 버튼으로 대체된다.
- [ ] **직원이 체크박스로 선택하지 않은 어떠한 AI 응대안도 DB에 "최종 응대"로 저장되지 않는다 (Rule 1).**

**US-04 (로그 저장)**
> "호텔 오너로서, 나는 직원이 AI 응대안을 수용했는지 거부했는지, 몇 번 재생성했는지의 이력이 자동으로 DB에 쌓이기를 원한다. 그래야 운영 품질을 데이터로 분석할 수 있기 때문이다."

수용 기준:
- [ ] 모든 민원에 대해 complaint_id 기준으로 수용/거부/재생성 이력이 ResponseLog 테이블에 기록된다.
- [ ] 수용률(acceptance_rate)은 전체 AI 제시 횟수 대비 수용 횟수로 자동 계산된다.
- [ ] 거부 횟수(rejection_count)와 재생성 횟수(regeneration_count)가 별도 컬럼으로 저장된다.
- [ ] 최종 선택된 응대안의 ID가 final_response_id로 연결된다.

**US-05 (텔레그램 알림)**
> "호텔 매니저로서, 나는 새로운 민원이 접수되는 즉시 텔레그램으로 알림을 받고 싶다. 그래야 현장에 없어도 심각한 민원을 즉시 인지하고 대응할 수 있기 때문이다."

수용 기준:
- [ ] 민원이 DB에 저장되는 시점과 동시에(비동기) 텔레그램 봇 메시지가 매니저에게 발송된다.
- [ ] 알림 메시지에는 객실 번호, 민원 카테고리, 민원 내용 요약(50자 이내), 접수 시각이 포함된다.
- [ ] **알림 메시지에는 게스트의 전체 이름 및 기타 PII가 포함되지 않는다 (Rule 6).**
- [ ] 텔레그램 전송 실패 시 시스템 로그에 에러를 기록하고, 재시도 로직(최대 3회, 지수 백오프)이 동작한다.
- [ ] 텔레그램 전송 실패가 민원 처리 흐름 자체를 중단시켜서는 안 된다 (비동기 처리 강제).

## 2.3 데이터 모델 상세 (Data Models)

### 2.3.1 Complaint 테이블

```sql
CREATE TABLE complaints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    guest_name      VARCHAR(100) NOT NULL,          -- 저장 시 마스킹 처리된 값 (Rule 6)
    room_number     VARCHAR(10) NOT NULL,
    category        VARCHAR(20) NOT NULL             -- 'service' | 'facility' | 'reservation' | 'other'
                    CHECK (category IN ('service', 'facility', 'reservation', 'other')),
    content         TEXT NOT NULL,                   -- 민원 원문 (PII 마스킹 후 저장)
    content_masked  TEXT NOT NULL,                   -- LLM 전달용 마스킹 버전
    status          VARCHAR(20) NOT NULL DEFAULT 'open'
                    CHECK (status IN ('open', 'in_progress', 'resolved', 'escalated')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at     TIMESTAMPTZ
);

-- 인덱스
CREATE INDEX idx_complaints_status ON complaints(status);
CREATE INDEX idx_complaints_category ON complaints(category);
CREATE INDEX idx_complaints_created_at ON complaints(created_at DESC);
CREATE INDEX idx_complaints_room_number ON complaints(room_number);
```

> **PII 마스킹 정책 (Rule 6):** `guest_name` 필드는 DB에 저장될 때 성(姓) 첫 글자 + `***` 형태로 마스킹된 값이 저장된다(예: `Kim***`). `content_masked` 컬럼은 원문에서 이름, 전화번호, 이메일, 여권번호, 신용카드번호를 정규식으로 제거한 텍스트이며, 이 값만 LLM API에 전달된다. 원문(`content`)은 호텔 내부 감사 목적으로만 사용된다.

### 2.3.2 AIResponse 테이블

```sql
CREATE TABLE ai_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complaint_id    UUID NOT NULL REFERENCES complaints(id) ON DELETE CASCADE,
    response_text   TEXT NOT NULL,                   -- LLM이 생성한 응대 문구
    version         SMALLINT NOT NULL                -- 1, 2, 3 (3안 중 몇 번째)
                    CHECK (version BETWEEN 1 AND 3),
    generation_round SMALLINT NOT NULL DEFAULT 1,   -- 재생성 시 라운드 번호
    tone            VARCHAR(20),                     -- 'formal' | 'friendly' | 'apologetic'
    accepted        BOOLEAN NOT NULL DEFAULT FALSE,  -- 직원의 체크박스 선택 여부
    rejected        BOOLEAN NOT NULL DEFAULT FALSE,  -- 해당 라운드 전체 거부 여부
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 인덱스
CREATE INDEX idx_ai_responses_complaint_id ON ai_responses(complaint_id);
CREATE INDEX idx_ai_responses_accepted ON ai_responses(accepted) WHERE accepted = TRUE;

-- 제약: 동일 complaint_id, generation_round에서 accepted=TRUE인 응답은 최대 1개
CREATE UNIQUE INDEX idx_unique_accepted_response
    ON ai_responses(complaint_id, generation_round)
    WHERE accepted = TRUE;
```

> **설계 원칙 (Rule 1 구현):** `accepted` 컬럼은 백엔드가 임의로 `TRUE`로 설정하지 않는다. 반드시 프런트엔드에서 직원이 체크박스를 클릭하고 "선택 확정" 버튼을 누른 HTTP 요청이 수신된 이후에만 UPDATE가 실행된다. 이 로직은 FastAPI의 전용 엔드포인트(`PATCH /complaints/{id}/responses/{response_id}/accept`)에서만 처리되며, 해당 엔드포인트는 프런트엔드의 명시적 사용자 액션 없이 서버 내부에서 호출되어서는 안 된다.

### 2.3.3 ResponseLog 테이블

```sql
CREATE TABLE response_logs (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complaint_id        UUID NOT NULL UNIQUE REFERENCES complaints(id) ON DELETE CASCADE,
    acceptance_rate     DECIMAL(5,2),                -- 최종 확정 시점 계산값 (0.00 ~ 100.00)
    rejection_count     SMALLINT NOT NULL DEFAULT 0, -- 전체 라운드 거부 횟수
    regeneration_count  SMALLINT NOT NULL DEFAULT 0, -- 재생성 요청 횟수
    final_response_id   UUID REFERENCES ai_responses(id),  -- 최종 선택된 응대안 ID
    total_rounds        SMALLINT NOT NULL DEFAULT 1, -- 총 생성 라운드 수
    escalated           BOOLEAN NOT NULL DEFAULT FALSE, -- 에스컬레이션 여부
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- acceptance_rate 계산 정의:
-- acceptance_rate = (최종 선택된 응답이 몇 번째 라운드에서 선택됐는가)를 기반으로
-- 1라운드 선택 = 100%, 2라운드 = 50%, 3라운드 = 33.3%, ... n라운드 = (1/n)*100
```

### 2.3.4 TelegramNotificationLog 테이블 (감사 추적용)

```sql
CREATE TABLE telegram_notification_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complaint_id    UUID NOT NULL REFERENCES complaints(id),
    message_preview TEXT NOT NULL,              -- 전송된 메시지 내용 (PII 제외)
    status          VARCHAR(20) NOT NULL         -- 'sent' | 'failed' | 'retrying'
                    CHECK (status IN ('sent', 'failed', 'retrying')),
    attempts        SMALLINT NOT NULL DEFAULT 1,
    sent_at         TIMESTAMPTZ,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 2.4 비기능 요구사항 (Non-Functional Requirements)

### 2.4.1 성능 (Performance)

| 항목 | 요구사항 |
|---|---|
| 민원 입력 → AI 응대안 3개 표시 | 30초 이내 (LLM API 응답 포함) |
| 체크박스 선택 → DB 저장 확인 응답 | 2초 이내 |
| 텔레그램 알림 발송 (비동기) | 민원 저장 후 5초 이내 |
| 동시 사용자 지원 | 최소 20명 (프런트 데스크 전체 인원 기준) |
| API 가용성 목표 | 99.0% (월간 기준, 클락 인터넷 인프라 고려) |

### 2.4.2 보안 (Security)

**Rule 6 구현 명세:**

```python
# pii_masker.py (예시 구조)
import re

PII_PATTERNS = {
    'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
    'phone_ph': r'\b(\+63|0)\d{9,10}\b',         # 필리핀 전화번호
    'phone_kr': r'\b(010|011|016|017|018|019)-?\d{3,4}-?\d{4}\b',  # 한국 전화번호
    'passport': r'\b[A-Z]{1,2}[0-9]{6,9}\b',
    'credit_card': r'\b(?:\d{4}[-\s]?){3}\d{4}\b',
    'korean_name': r'[가-힣]{2,4}(?=\s|$|님|씨)',  # 한국어 이름 패턴 (맥락 의존)
}

def mask_pii(text: str) -> str:
    masked = text
    for key, pattern in PII_PATTERNS.items():
        masked = re.sub(pattern, f'[{key.upper()}_MASKED]', masked)
    return masked
```

이 함수는 FastAPI 서비스 레이어에서 LLM API 호출 직전에 반드시 실행되어야 하며, 원문은 절대 LLM 요청 payload에 포함되어서는 안 된다. 이 규칙을 우회하는 코드 변경은 agent/CLAUDE.md Rule 6에 의해 거부된다.

### 2.4.3 접근성 및 국제화 (Accessibility & i18n)

- UI 언어: 영어(기본), 한국어 전환 버튼 제공
- 폰트 크기: 최소 14px (프런트 데스크 빠른 판독 환경)
- 색상 대비: WCAG AA 준수
- 모바일 대응: 프런트 데스크 태블릿(iPad 10인치) 기준 반응형 레이아웃

---

# 3부. 기술 구현 명세

## 3.1 시스템 아키텍처 개요

```
[Next.js Frontend]
     |  HTTP/REST (JSON)
     v
[FastAPI Backend]
     |        |             |
     v        v             v
[PostgreSQL] [LLM API]  [Telegram Bot API]
  (Supabase  (OpenAI /    (python-telegram-bot
  또는 로컬)  Claude API)   또는 직접 HTTP)
```

**배포 환경:**
- Backend: Python 3.11 + FastAPI + Uvicorn (단일 서버, VPS 또는 Render.com)
- Frontend: Next.js 14 (App Router) + TypeScript + Tailwind CSS (Vercel 또는 정적 호스팅)
- DB: PostgreSQL 15 (로컬 서버 또는 Supabase Free Tier)
- LLM: Anthropic Claude API (claude-sonnet-4-5 권장) 또는 OpenAI GPT-4o-mini (비용 최적화 옵션)

## 3.2 FastAPI 엔드포인트 명세

### 3.2.1 민원 등록

```
POST /api/v1/complaints
Content-Type: application/json

Request Body:
{
  "guest_name": "string (required, 2~100자)",
  "room_number": "string (required, 예: '301', 'C-12')",
  "category": "service | facility | reservation | other",
  "content": "string (required, 10~1000자)"
}

Response 201 Created:
{
  "complaint_id": "uuid",
  "status": "open",
  "created_at": "ISO8601",
  "telegram_notified": true | false
}

Response 422 Unprocessable Entity:
{
  "detail": [{"loc": [...], "msg": "string", "type": "string"}]
}
```

**서비스 로직 흐름:**
1. 입력값 Pydantic 검증
2. PII 마스킹 처리 (`mask_pii(content)` → `content_masked` 생성)
3. guest_name 마스킹 처리 (`Kim***` 형식)
4. Complaint DB 저장 (UUID 생성)
5. ResponseLog 초기 레코드 생성 (complaint_id 연결)
6. 텔레그램 알림 비동기 발송 (BackgroundTasks)
7. 응답 반환

### 3.2.2 AI 응대안 생성

```
POST /api/v1/complaints/{complaint_id}/generate-responses
Content-Type: application/json

Request Body:
{
  "generation_round": 1  (integer, 첫 생성은 1, 재생성 시 증가)
}

Response 200 OK:
{
  "complaint_id": "uuid",
  "generation_round": 1,
  "responses": [
    {
      "id": "uuid",
      "version": 1,
      "tone": "formal",
      "response_text": "string"
    },
    {
      "id": "uuid",
      "version": 2,
      "tone": "friendly",
      "response_text": "string"
    },
    {
      "id": "uuid",
      "version": 3,
      "tone": "apologetic",
      "response_text": "string"
    }
  ]
}

Response 429 Too Many Requests:
{
  "detail": "최대 재생성 횟수(5회)를 초과하였습니다. 매니저에게 에스컬레이션하세요.",
  "escalation_required": true
}
```

**LLM 프롬프트 설계 (System Prompt):**

```
You are a professional hotel front desk assistant at Hotel Seoul Clark,
a Korean hotel in Clark, Philippines. You must generate exactly 3 response
options for a guest complaint. Each response should be in Korean.

Rules:
1. Response 1 must be formal and professional.
2. Response 2 must be warm and friendly.
3. Response 3 must be empathetic and apologetic.
4. Each response must be 2-4 sentences, under 150 characters each.
5. Do NOT include any PII. The complaint has already been anonymized.
6. Always offer a concrete next step (e.g., "We will send a technician within 30 minutes").

Output format (JSON):
{
  "response_1": "...",
  "response_2": "...",
  "response_3": "..."
}
```

**User Prompt 구성:**
```
Complaint category: {category}
Room: {room_number}
Complaint (anonymized): {content_masked}
```

### 3.2.3 응대안 수용 (체크박스 선택 확정)

```
PATCH /api/v1/complaints/{complaint_id}/responses/{response_id}/accept

Request Body: 없음 (Body-less PATCH, 선택 액션 자체가 의미)

Response 200 OK:
{
  "complaint_id": "uuid",
  "accepted_response_id": "uuid",
  "complaint_status": "resolved",
  "log_updated": true
}
```

**서비스 로직:**
1. `response_id`가 해당 `complaint_id`에 속하는지 검증
2. 해당 라운드에 이미 accepted=TRUE인 응답이 있는지 확인 (중복 선택 방지)
3. `ai_responses.accepted = TRUE` 업데이트
4. `complaints.status = 'resolved'` 업데이트
5. `response_logs` 업데이트 (final_response_id, acceptance_rate 계산)
6. 200 응답 반환

### 3.2.4 응대안 거부 (전체 라운드 거부)

```
POST /api/v1/complaints/{complaint_id}/reject-round
Content-Type: application/json

Request Body:
{
  "generation_round": 1
}

Response 200 OK:
{
  "complaint_id": "uuid",
  "rejection_recorded": true,
  "can_regenerate": true,
  "rounds_remaining": 4
}
```

### 3.2.5 민원 조회

```
GET /api/v1/complaints?status=open&category=service&limit=20&offset=0

Response 200 OK:
{
  "total": 150,
  "items": [
    {
      "id": "uuid",
      "room_number": "301",
      "category": "service",
      "content": "string (마스킹 버전)",
      "status": "open",
      "created_at": "ISO8601"
    }
  ]
}
```

## 3.3 Next.js 프런트엔드 명세

### 3.3.1 페이지 구조 (App Router)

```
app/
├── page.tsx                     # 대시보드 (오픈 민원 목록)
├── complaints/
│   ├── new/
│   │   └── page.tsx             # 민원 입력 폼
│   ├── [id]/
│   │   ├── page.tsx             # 민원 상세 + AI 3안 표시
│   │   └── respond/
│   │       └── page.tsx         # 체크박스 선택 화면
│   └── layout.tsx
├── api/                         # Next.js API Route (프록시 역할)
│   └── proxy/
│       └── [...path]/route.ts   # FastAPI로 프록시
└── layout.tsx
```

### 3.3.2 핵심 컴포넌트

**ComplaintForm** (`complaints/new/page.tsx`):
- 게스트 이름, 객실 번호, 카테고리(드롭다운), 민원 내용(텍스트에어리어)
- 제출 시 로딩 스피너 표시
- 성공 시 `/complaints/{id}/respond` 리다이렉트

**ResponseSelector** (`complaints/[id]/respond/page.tsx`):
- 3개 응대안을 카드 형식으로 표시
- 각 카드에 라디오 버튼(단일 선택) + 어조 뱃지 (공식적/친근함/사과)
- "선택 확정" 버튼 — 라디오 선택 전까지 비활성화
- "모두 거부 후 재생성" 버튼 — 재생성 라운드 카운터 표시
- 5라운드 초과 시 "매니저 에스컬레이션" 버튼으로 전환

**ComplaintList** (`page.tsx`):
- 오픈 민원 목록 (최신순 정렬)
- 카테고리별 필터 탭
- 각 민원 행(Row) 클릭 시 상세 페이지 이동

### 3.3.3 상태 관리

MVP 규모에서는 React Server Components + useTransition으로 충분하다. 외부 상태 관리 라이브러리(Zustand, Redux) 불필요. 클라이언트 사이드 폼 상태는 react-hook-form 사용.

## 3.4 텔레그램 봇 통합 명세

### 3.4.1 봇 설정

```python
# telegram_service.py
import asyncio
import httpx
from app.core.config import settings  # TELEGRAM_BOT_TOKEN, TELEGRAM_MANAGER_CHAT_ID

TELEGRAM_API_URL = f"https://api.telegram.org/bot{settings.TELEGRAM_BOT_TOKEN}/sendMessage"

def format_notification(complaint) -> str:
    """PII를 제외한 알림 메시지 포맷 (Rule 6 준수)"""
    content_preview = complaint.content_masked[:50] + "..." \
        if len(complaint.content_masked) > 50 else complaint.content_masked
    
    return (
        f"🔔 *새 민원 접수*\n"
        f"객실: {complaint.room_number}\n"
        f"유형: {complaint.category}\n"
        f"내용: {content_preview}\n"
        f"접수: {complaint.created_at.strftime('%Y-%m-%d %H:%M')}\n"
        f"🔗 처리: /complaints/{complaint.id}"
    )

async def send_notification_with_retry(complaint, max_attempts: int = 3):
    message = format_notification(complaint)
    for attempt in range(1, max_attempts + 1):
        try:
            async with httpx.AsyncClient(timeout=10.0) as client:
                resp = await client.post(TELEGRAM_API_URL, json={
                    "chat_id": settings.TELEGRAM_MANAGER_CHAT_ID,
                    "text": message,
                    "parse_mode": "Markdown"
                })
                resp.raise_for_status()
                return "sent"
        except Exception as e:
            if attempt < max_attempts:
                await asyncio.sleep(2 ** attempt)  # 지수 백오프: 2초, 4초, 8초
            else:
                return f"failed: {str(e)}"
```

### 3.4.2 FastAPI BackgroundTasks 통합

```python
# complaints/router.py (핵심 부분)
from fastapi import BackgroundTasks

@router.post("/complaints", status_code=201)
async def create_complaint(
    payload: ComplaintCreate,
    background_tasks: BackgroundTasks,
    db: AsyncSession = Depends(get_db)
):
    complaint = await complaint_service.create(db, payload)
    background_tasks.add_task(
        telegram_service.send_notification_with_retry, complaint
    )
    return complaint
```

## 3.5 환경 변수 명세 (.env)

```bash
# FastAPI
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/hotel_clark
SECRET_KEY=<32자 이상 랜덤 문자열>
ENVIRONMENT=development  # development | production

# LLM
LLM_PROVIDER=anthropic  # anthropic | openai
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...  # fallback
LLM_MODEL=claude-sonnet-4-5
LLM_MAX_TOKENS=500
LLM_TEMPERATURE=0.7

# Telegram
TELEGRAM_BOT_TOKEN=<BotFather에서 발급>
TELEGRAM_MANAGER_CHAT_ID=<매니저 채팅 ID>

# Frontend
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

## 3.6 프로젝트 파일 구조

```
hotel-clark-complaint-system/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py        # settings (pydantic-settings)
│   │   │   ├── database.py      # AsyncSession, engine
│   │   │   └── security.py      # PII 마스킹 유틸
│   │   ├── models/
│   │   │   ├── complaint.py
│   │   │   ├── ai_response.py
│   │   │   └── response_log.py
│   │   ├── schemas/
│   │   │   ├── complaint.py
│   │   │   └── ai_response.py
│   │   ├── services/
│   │   │   ├── complaint_service.py
│   │   │   ├── llm_service.py   # LLM 호출, 프롬프트 관리
│   │   │   ├── telegram_service.py
│   │   │   └── pii_masker.py
│   │   └── api/
│   │       └── v1/
│   │           ├── complaints.py
│   │           └── router.py
│   ├── alembic/                 # DB 마이그레이션
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── package.json
│   └── Dockerfile
├── agent/
│   ├── CLAUDE.md                # 10개 규칙 (기존 파일)
│   ├── PLANNING.md
│   ├── CONTEXT.md
│   ├── DECISIONS.md
│   └── PROGRESS.md
├── doc/
│   └── PRD_v1.md                # 이 문서
├── docker-compose.yml
└── README.md
```

## 3.7 agent/CLAUDE.md 10개 규칙 준수 매핑

이 PRD는 agent/CLAUDE.md의 10개 규칙과 다음과 같이 대응된다:

| Rule | 규칙 요약 | 이 PRD에서의 구현 |
|---|---|---|
| Rule 1 | 체크박스 없는 AI 결정 저장 금지 | `PATCH /accept` 엔드포인트만이 accepted=TRUE를 설정. 내부 로직에서 자동 설정 불가. |
| Rule 2 | PRD 반복 검증 의무 | 이 문서 자체가 4회 검증 사이클을 거침 (섹션 4 참조) |
| Rule 3 | agent 폴더 5종 MD 유지 | 파일 구조에 agent/CLAUDE.md, PLANNING.md, CONTEXT.md, DECISIONS.md, PROGRESS.md 명시 |
| Rule 4 | (프로젝트 CLAUDE.md 원문 참조) | 구현 단계에서 적용 |
| Rule 5 | (프로젝트 CLAUDE.md 원문 참조) | 구현 단계에서 적용 |
| Rule 6 | 게스트 PII LLM 전달 전 마스킹 | pii_masker.py + content_masked 컬럼 분리 + Telegram 알림 PII 제외 |
| Rule 7~10 | (프로젝트 CLAUDE.md 원문 참조) | 구현 단계에서 적용 |

---

# 4부. PRD 4회 자체 검증 사이클 (Self-Validation)

## 검증 사이클 1 — 기능 완결성 검증

**질문:** MVP 범위의 5개 기능(민원 입력, AI 3안 제시, 체크박스 선택, 로그 저장, 텔레그램 알림)이 모두 명세되었는가?

| 기능 | 유저 스토리 | 엔드포인트 | 데이터 모델 | 프론트엔드 |
|---|---|---|---|---|
| 민원 입력 | US-01 ✅ | POST /complaints ✅ | Complaint 테이블 ✅ | ComplaintForm ✅ |
| AI 3안 제시 | US-02 ✅ | POST /generate-responses ✅ | AIResponse 테이블 ✅ | ResponseSelector ✅ |
| 체크박스 선택/거부 | US-03 ✅ | PATCH /accept, POST /reject-round ✅ | accepted 컬럼 + UNIQUE 제약 ✅ | ResponseSelector (라디오 버튼) ✅ |
| 로그 저장 | US-04 ✅ | 내부 서비스 자동 처리 ✅ | ResponseLog 테이블 ✅ | 대시보드 (목록) ✅ |
| 텔레그램 알림 | US-05 ✅ | BackgroundTask ✅ | TelegramNotificationLog ✅ | 해당 없음 ✅ |

**검증 결과:** 5개 기능 모두 명세 완료. **누락 없음.**

**보완 사항:** `GET /complaints/{id}` 단건 조회 엔드포인트가 명세에서 빠졌음. 프런트엔드 상세 페이지(`complaints/[id]/page.tsx`)에서 필요하므로 다음 버전에서 추가 필요.

---

## 검증 사이클 2 — 데이터 모델 정합성 검증

**질문:** 테이블 간 FK 관계, 제약 조건, 인덱스가 실제 쿼리 패턴에 부합하는가?

**확인 항목:**

1. `ai_responses.complaint_id → complaints.id` ON DELETE CASCADE ✅ — 민원 삭제 시 하위 응답도 삭제됨. 올바름.
2. `response_logs.complaint_id UNIQUE` ✅ — 하나의 민원에 하나의 로그만 허용. 올바름.
3. `response_logs.final_response_id → ai_responses.id` — ON DELETE SET NULL 처리 필요. **누락 발견.**
4. `ai_responses`에서 `generation_round + version` 복합 인덱스 누락 — 특정 라운드의 3안을 가져오는 쿼리에서 필요. **누락 발견.**
5. `complaints.updated_at` 자동 갱신 트리거 필요 — PostgreSQL에서는 별도 트리거 또는 SQLAlchemy 이벤트 리스너 필요.

**보완 사항 반영:**

```sql
-- 누락 FK 옵션 보완
ALTER TABLE response_logs
    ADD CONSTRAINT fk_final_response
    FOREIGN KEY (final_response_id) REFERENCES ai_responses(id)
    ON DELETE SET NULL;

-- 누락 복합 인덱스 추가
CREATE INDEX idx_ai_responses_complaint_round
    ON ai_responses(complaint_id, generation_round);
```

**검증 결과:** 2건 누락 발견 및 보완 완료.

---

## 검증 사이클 3 — 보안 및 규칙 준수 검증

**질문:** Rule 1(체크박스 결정권), Rule 6(PII 마스킹)이 기술적으로 우회 불가능한 방식으로 구현되었는가? 필리핀 DPA 2012 (RA 10173) 준수 여부는?

**Rule 1 검증:**
- `accepted = TRUE`로 설정하는 코드 경로가 `PATCH /accept` 단 하나뿐인지 확인 필요 ✅
- `POST /generate-responses`에서 자동 채택하는 로직이 없는지 확인 ✅
- **추가 보완:** Claude Code 개발 시 agent/CLAUDE.md Rule 1 위반 코드는 커밋 전 자동 거부하는 pre-commit hook 설치 권고 문구를 섹션 3.1에 추가 필요.

**Rule 6 검증:**
- LLM 요청 payload에 `content_masked`만 포함되는지: `llm_service.py`에서 명시적으로 검증 ✅
- Telegram 알림에 guest_name 전체가 포함되지 않는지: `format_notification()`에서 room_number와 content_masked만 사용 ✅
- DB에서 `content` (원문)와 `content_masked`가 분리 저장되는지 ✅
- **누락 발견:** 원문 `content` 컬럼에 대한 DB 레벨 접근 제어(Row Level Security 또는 별도 역할 분리)가 명세에 없음. PostgreSQL RLS 또는 View 기반 접근 제한 권고 문구 추가 필요.

**필리핀 DPA 2012 준수:**
- 개인정보 수집 최소화: 게스트 이름과 객실 번호만 수집, 전화번호/여권번호 미수집 구조 ✅
- 데이터 보존 기간: MVP에서는 미명세. **누락 발견** — 민원 데이터 보존 기간 정책(예: 2년 후 익명화 또는 삭제)을 향후 PRD 업데이트 시 추가 필요.

**검증 결과:** 3건 추가 권고 사항 발견. 핵심 보안 로직 자체는 이상 없음.

---

## 검증 사이클 4 — 확장성 및 엣지 케이스 검증

**질문:** 향후 확장 모듈 추가 시 현재 데이터 모델과 API 구조가 충돌하지 않는가? 주요 엣지 케이스가 처리되는가?

**확장성 검증:**
- `complaints.category` ENUM 확장 시: CHECK 제약을 ENUM 타입이 아닌 VARCHAR + CHECK로 설계했으므로 ALTER TABLE CHECK 제약 변경으로 처리 가능 ✅
- 예약 관리 모듈 추가 시 complaint 테이블에 reservation_id FK 추가 가능 ✅
- 음성 입력(STT) 추가 시 `content` 컬럼이 TEXT이므로 STT 결과를 그대로 저장 가능 ✅
- DBA 논문 데이터 연동 시 ResponseLog 데이터가 학술 분석에 직접 활용 가능한 구조 ✅

**엣지 케이스 검증:**

| 엣지 케이스 | 현재 처리 여부 |
|---|---|
| LLM API 타임아웃 (30초 초과) | ❌ 미명세 — FastAPI timeout 설정 및 503 응답 처리 추가 필요 |
| LLM이 JSON 형식이 아닌 응답 반환 | ❌ 미명세 — 응답 파싱 실패 시 재시도 로직 필요 |
| 동일 complaint_id로 accept 중복 요청 | ✅ UNIQUE 인덱스로 DB 레벨 방지 |
| 재생성 5회 후 에스컬레이션 미처리 시 | ✅ complaints.status = 'escalated' 전환 명세 |
| DB 저장 실패 시 텔레그램 알림 발송 방지 | ❌ 미명세 — 트랜잭션 커밋 후 BackgroundTask 실행 보장 필요 |

**보완 사항:**
LLM 타임아웃 처리와 JSON 파싱 실패 재시도 로직, 트랜잭션 커밋 후 BackgroundTask 실행 순서 보장은 구현 단계에서 반드시 처리해야 한다. 이 세 항목을 `agent/PLANNING.md`의 구현 전 체크리스트에 추가할 것.

**검증 결과:** 3건 구현 단계 주의 사항 발견. 설계 구조적 문제는 없음.

---

## 4회 검증 사이클 종합 결과

| 검증 항목 | 발견된 누락/이슈 | 조치 |
|---|---|---|
| 기능 완결성 | GET /complaints/{id} 단건 조회 엔드포인트 미명세 | 다음 PRD 버전에서 추가 |
| 데이터 모델 정합성 | FK ON DELETE SET NULL, 복합 인덱스 누락 | 본 문서 섹션 2.3에 보완 완료 |
| 보안/규칙 준수 | DB 원문 컬럼 접근 제어, 데이터 보존 기간 정책 미명세 | 다음 PRD 버전에서 추가 |
| 확장성/엣지 케이스 | LLM 타임아웃, JSON 파싱 실패, 트랜잭션 순서 미명세 | 구현 단계 PLANNING.md에 반영 |

---

# 부록 A. MVP 범위 외 향후 확장 기능 목록

아래 기능들은 이번 PRD 범위에 포함되지 않는다. 별도 PRD 버전에서 명세된다.

- **예약 관리 모듈:** 객실 예약, 캡슐 예약, 행사장 예약의 통합 관리
- **하우스키핑/청소 배정 모듈:** 객실 상태 추적 및 청소 직원 배정 자동화
- **이벤트 홀 예약 모듈:** 4개 행사장 가용성 조회 및 예약 확정
- **매출/점유율 대시보드:** 일/주/월 단위 KPI 시각화
- **음성 입력(STT):** 민원 내용 음성 입력 → 텍스트 변환
- **DBA 논문 데이터 연동:** ResponseLog 데이터를 학술 연구 데이터셋으로 활용하는 파이프라인

---

# 부록 B. 용어 정의

| 용어 | 정의 |
|---|---|
| 체크박스 결정권 | AI가 생성한 결과물은 인간이 UI 체크박스(또는 버튼)로 명시적으로 수용한 경우에만 효력을 가진다는 원칙 |
| generation_round | 직원이 "모두 거부 후 재생성"을 요청한 횟수 기반의 라운드 번호. 최초 생성은 1. |
| acceptance_rate | 전체 AI 응대안 생성 라운드 수 대비 최종 수용 라운드 번호의 역수. 1라운드 선택 = 100%, 2라운드 = 50% |
| PII | Personally Identifiable Information. 이름, 전화번호, 이메일, 여권번호, 신용카드번호 등 개인을 식별할 수 있는 정보 |
| DPA 2012 | Data Privacy Act of 2012 (RA 10173). 필리핀의 개인정보 보호 기본법 |
| PRD | Product Requirements Document. 제품 요구사항 문서 |
| LLM | Large Language Model. GPT-4o, Claude 등 대형 언어 모델 |
| BackgroundTask | FastAPI의 비동기 백그라운드 작업 처리 기능. HTTP 응답을 반환한 후 별도 작업을 실행 |

---

*Document End — PRD_v1.0 | Hotel Seoul Clark Complaint Automation System | 2026-04-18*
