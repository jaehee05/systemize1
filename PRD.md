# 수능 국어 독해 사고 과정 교정 시스템 — PRD

> 한 줄 정의: 학생의 **독해 사고 과정**을 구조화된 데이터로 받아, **선생님이 직접 입력한 해설**을 기준으로 AI가 비교·평가하여, 학생이 어디서 오독했는지·무엇을 놓쳤는지를 자동 피드백하는 학습 시스템.

---

## 0. 핵심 설계 원칙 (절대 흔들리지 말 것)

1. **AI는 선생님이 아니다.** AI는 선생님 해설 DB를 기준으로 학생 답안을 비교하는 "채점 조교"다. AI가 새로운 해석을 만들지 않는다.
2. **OCR에 의존하지 않는다.** 학생의 사고 과정은 항상 구조화된 입력(밑줄·형광펜·짧은 타이핑)으로 받는다. 종이 풀이는 "사진 보관 + 답 직접 입력" 방식.
3. **학생 타이핑 부담 최소화.** 핵심어는 밑줄로 자동 추출되고, 학생은 관계 기호만 얹는다.
4. **시험지 환경 고정.** PDF는 자유 확대/스크롤 불가. A4 세로 고정. 실제 시험 환경 재현.
5. **유사도 = 점수.** 채점은 학생 답안과 선생님 해설의 의미 유사도 %로 환산. 낮은 부분은 빨강으로 강조 + 다시 보기.
6. **점수는 학생에게 즉시 공개하지 않는다.** 1차 채점 후 정답 비공개 → retry → 힌트 → 정답/해설 공개.

---

## 1. 사용자 & 역할

| 역할 | 권한 |
|---|---|
| **선생님 (admin)** | 지문 업로드, 해설 DB 작성, 학생 관리, 학생 제출물 열람, AI 피드백 검토/수정 |
| **학생 (student)** | 과제 풀이, 정리/요약/회상 제출, 오답·구문장 게시판 관리, 자신의 AI 피드백 열람 |

- 최초 가입자 = admin (선생님). 이후 가입자 = student. (ENG 프로젝트 패턴 재사용)
- 학생-선생님 1:N 관계. 단일 선생님 모델로 MVP 시작 → 추후 다선생님 확장.

---

## 2. 전체 학습 플로우 (학생 시점)

```
[1] 교재·지문 선택
        │
        ▼
[2] 풀이 방식 선택
   ├─ 패드 풀이 ────► [3a] 시험지 화면 (PDF + 밑줄/형광펜/메모) ──► 답 체크
   └─ 종이 풀이 ────► [3b] 사진 업로드 + 답 직접 입력 + 시간/난이도 입력
        │
        ▼
[4] 채점 (학생에게 정/오만 표시, 정답 비공개)
        │
   ┌────┴────┐
   │         │
틀린문제O   틀린문제X
   │         │
   ▼         ▼
[5] 문장 정리 + 문단 요약 (한 문단씩, 1문단 끝 → 내부 채점 + 해설 공개)
   │         │
   │    "고민한 문제 있나요?" 팝업 ─Yes─► 해당 문제 → 오답 노트로
   │
   ▼
[6] 모든 문단 정리 끝 → 문제 재풀이 (힌트 있으면 표시)
   │
   ▼
[7] 전체 회상 과제 (지문 안 보고 흐름 타이핑)
   │
   ▼
[8] 1차에서 틀린 문제 → 원인·해결책 작성 (6하원칙)
   │  → 오답 게시판 저장 옵션
   ▼
[9] 최종 AI 피드백 리포트
```

---

## 3. 화면 흐름 & UI 명세

### 3.1 화면 목록

| # | 화면 | 핵심 컴포넌트 |
|---|---|---|
| S0 | 로그인 / 가입 | Firebase Auth |
| S1 | 학생 대시보드 | 오늘의 과제, 진행 중인 지문, 최근 피드백 |
| S2 | 교재·지문 선택 | 교재 트리, 지문 카드 |
| S3 | 풀이 방식 선택 모달 | "패드 풀이" / "사진 제출" |
| S4 | **시험지 풀이 화면** (패드) | 잠긴 PDF + 밑줄/형광펜/메모 도구 + 답 입력 + 채점 버튼 |
| S5 | 사진 제출 화면 | 사진 업로드 + 시간/난이도 + 답 입력 |
| S6 | 채점 결과 (정/오만) | 오답 표시 + Retry / 힌트 / 정리로 이동 |
| S7 | **문장 정리 화면** (문단별) | 어절 단위 밑줄 → 자동 추출 → 학생 수정 + 기호 버튼 + 형광펜 그룹 |
| S8 | 문단 요약 입력 | 자유 텍스트 + 선생님 해설 공개 (1문단 끝났을 때) |
| S9 | 어려운 문장 처리 | "문장이 어렵나요?" → 구문장 저장 + 해설 보기 |
| S10 | 전체 회상 화면 | 문단별 입력 + 전체 한 문장 입력 |
| S11 | 오답 원인·해결책 작성 | 6하원칙 가이드 + 입력 |
| S12 | **AI 피드백 리포트** | 문장별 점수·누락·재작성안 / 그룹 / 문단 / 회상 / 오답 |
| S13 | 오답 게시판 | 내 오답 목록, 추가/삭제, 지문+문제 단위 저장 |
| S14 | 구문장 게시판 | 내 구문장 목록, 추가/삭제 |
| S15 | (선생님) 지문 입력 화면 | 지문/문단/문장 + 해설 필드 일괄 입력 |
| S16 | (선생님) 학생 진척도 대시보드 | 학생별 제출 현황, AI 피드백 검토 |

### 3.2 핵심 화면 상세

#### S4 — 시험지 풀이 화면

- **레이아웃 강제**: 디바이스 가로 모드 감지 시 "세로로 돌려주세요" 안내. 강제 portrait lock(웹은 `screen.orientation.lock('portrait')` 시도, 실패 시 안내).
- **PDF 렌더**: `react-pdf` (pdfjs-dist). 캔버스에 A4 비율 고정 렌더. 컨테이너에 `touch-action: none` + `pinch-zoom` 차단.
- **도구 레이어**: PDF 위 SVG/Canvas 오버레이. Apple Pencil(Pointer Event `pointerType === 'pen'`)만 인식하도록 옵션 제공(손가락 스크롤 방지).
- **도구**: 밑줄 / 형광펜(색 4종) / 메모(스티커) / 지우개.
- **답 입력**: 우측 또는 하단에 1번~N번 객관식 답 입력 칸.
- **채점 버튼**: 누르면 S6로.

#### S7 — 문장 정리 화면 (가장 핵심)

```
┌──────────────────────────────────────────────┐
│  [전체 지문 보기]   1문단 (3/5문장 정리됨)    │
├──────────────────────────────────────────────┤
│                                              │
│  S1. 노이즈가 추가된 이미지에서 시작한다.    │
│  S2. 이를 점진적으로 복원하면 원본이 된다.   │
│  ──────────────────────────────────────────  │
│  S3. 불필요한 값인 노이즈가 포함된 확산      │
│      이미지가 된다.                          │
│                                              │
│  [기태가] [가방을] [가지고] [집에] [왔다.]   │ ← 어절 토큰
│  ▔▔▔▔     ▔▔▔▔                     ▔▔▔▔     │ ← 밑줄
│                                              │
│  ↓ 자동 추출 (어절 단위 보존)                │
│  ┌──────────────────────────────────────┐    │
│  │ 기태가 가방을 왔다.                  │ 수정│
│  └──────────────────────────────────────┘    │
│                                              │
│  [→] [=] [≠] [↔] [(] [)] [+] [-]             │ ← 기호 빠른 입력
│                                              │
│  [형광펜🟡 그룹] [형광펜🔴 대조]             │
│  [문장이 어렵나요? → 저장+해설보기]          │
└──────────────────────────────────────────────┘
```

핵심 동작:

- **어절 토큰화**: 문장은 화면에 띄울 때 공백 기준으로 토큰화되어 `<span data-eojeol-idx>` 배열로 렌더.
- **밑줄 드래그**: Pencil drag로 토큰 범위를 선택. 토큰 단위로 클램프(부분 밑줄 불가).
- **자동 추출**: 선택된 토큰들이 순서대로 정리칸에 push. 학생이 자유 수정 가능.
- **기호 버튼**: 자주 쓰는 순서 — `→ = ≠ ↔ ( ) + -`. 클릭 시 정리칸 커서 위치에 삽입.
- **형광펜 그룹**: 색별로 묶임. MVP에서는 버튼 기반(같은 색 = 같은 그룹). 제스처 인식은 v2.
- **Skip**: "문장이 어렵나요?" → 점수 감점 + 자동으로 구문장 저장 + 해설 즉시 표시.

#### S8 — 문단 요약 + 1문단 채점 공개

- 자유 입력 textarea.
- 제출 시 내부적으로 AI 채점 → **유사도 낮은 문장은 빨강 강조** + 선생님 해설과 좌우 비교 표시.
- "이 문장 구문장에 저장" 버튼 노출.

#### S12 — AI 피드백 리포트

섹션:
1. **총점 + 그래프** (문장/그룹/문단/회상/오답 영역별)
2. **문장별 피드백 카드** — 빨강(<60%) / 노랑(60-85%) / 초록(>85%)
3. **그룹 피드백** — 누락/과잉/오분류
4. **문단 요약 피드백**
5. **회상 피드백** — 어떤 문장층이 사라졌는지
6. **오답 원인 피드백** — 학생 작성한 원인·해결책이 충분히 구체적인지

---

## 4. 데이터 모델 (Firestore)

### 4.1 컬렉션 구조

```
users/{userId}
  - role: "admin" | "student"
  - name, email, createdAt
  - teacherId: string (학생인 경우 자기 선생님 ID)

textbooks/{textbookId}
  - title, grade, year, ownerId

passages/{passageId}
  - textbookId
  - title
  - pdfUrl (Firebase Storage)
  - pdfPageRange: { start, end }
  - subject: "비문학" | "문학"
  - difficulty: 1-10
  - paragraphCount: number
  - createdBy, createdAt

passages/{passageId}/paragraphs/{paragraphId}
  - order: number
  - paragraph_summary: string         (선생님 요약)
  - paragraph_function: string        (예: "도입", "개념 설명", "사례", "반론", "결론")
  - common_errors: string[]
  - max_score: number

passages/{passageId}/paragraphs/{paragraphId}/sentences/{sentenceId}
  - order: number
  - original_sentence: string
  - teacher_sentence_summary: string
  - core_keywords: string[]
  - sentence_function: string
  - relation_to_previous_sentence: string
  - relation_to_next_sentence: string
  - groups: [{ name, items: string[], type: "일반"|"대조" }]
  - max_score: number

passages/{passageId}/questions/{questionId}
  - order: number
  - question_text: string
  - choices: string[]
  - answer: number
  - explanation: string
  - wrong_answer_patterns: { "1": "...", "2": "..." }
  - hints: { h1: string, h2: string, h3: string }   (없으면 null)
  - max_score: number
```

### 4.2 학생 제출 데이터

```
submissions/{submissionId}
  - studentId, passageId
  - mode: "pad" | "photo"
  - photoUrl?: string                 (photo 모드)
  - elapsedSeconds?: number
  - selfDifficulty?: number           (1-10)
  - status: "in_progress" | "graded"
  - startedAt, submittedAt
  - finalReport: { ... }              (AI 최종 리포트 캐시)

submissions/{submissionId}/questionAttempts/{questionId}
  - first_answer, retry_answer, final_answer
  - is_correct_first, is_correct_final
  - hint_used: 0..3
  - was_struggle: boolean             ("고민한 문제" 표시)
  - root_cause: string                (6하원칙)
  - solution: string                  (행동 강령)

submissions/{submissionId}/sentenceAnswers/{paragraphId_sentenceId}
  - underlined_eojeols: string[]
  - auto_extracted_summary: string
  - student_edited_summary: string
  - selected_function?: string
  - groups: [{ color, name, items: string[] }]
  - skipped: boolean
  - ai_similarity: number             (0-100)
  - ai_feedback: { good_points, missing_points, rewrite_suggestion, status }

submissions/{submissionId}/paragraphAnswers/{paragraphId}
  - paragraph_summary: string
  - paragraph_function?: string
  - ai_similarity, ai_feedback

submissions/{submissionId}/recall
  - paragraph_recalls: { [paragraphId]: string }
  - whole_text_one_sentence: string
  - ai_feedback
```

### 4.3 게시판

```
errorNotebook/{userId}/entries/{entryId}
  - passageId, questionIds: string[]
  - root_cause, solution
  - savedAt, fromSubmissionId

myExpressions/{userId}/entries/{entryId}
  - source: "auto_skipped" | "auto_low_similarity" | "manual"
  - sentence_text
  - teacher_summary, core_keywords    (있으면)
  - my_note: string
  - savedAt, fromPassageId?
```

---

## 5. API 설계

> Cloud Functions (HTTPS Callable) — Firebase Auth 토큰 자동 검증.
> 클라이언트가 직접 Firestore 접근하는 경우는 보안 규칙으로 제어. AI 호출은 반드시 Functions 경유(API 키 보호).

### 5.1 일반 데이터 API (Firestore 직접 + Security Rules)

- 학생: 자기 `submissions`, 자기 `errorNotebook`, 자기 `myExpressions` 읽기/쓰기. `passages` 읽기만.
- 선생님: 자기 학생들 데이터 읽기 / `passages` CRUD.

### 5.2 AI 평가 Callable Functions

| 함수 | 입력 | 출력 | 모델 |
|---|---|---|---|
| `evaluateSentence` | submissionId, paragraphId, sentenceId | sentence_feedback 객체 | claude-sonnet-4-6 |
| `evaluateParagraph` | submissionId, paragraphId | paragraph_feedback | claude-sonnet-4-6 |
| `evaluateRecall` | submissionId | recall_feedback | claude-sonnet-4-6 |
| `evaluateRootCause` | submissionId, questionId | root_cause_feedback (구체성 평가) | claude-haiku-4-5 |
| `finalizeReport` | submissionId | finalReport 종합 + Firestore 저장 | claude-sonnet-4-6 |

> 모델 선택 근거:
> - 문장/문단/회상 평가는 정성 평가가 핵심 → Sonnet 4.6 (가성비)
> - 단순 구체성 판별은 Haiku 4.5로 충분
> - 비용 부담 시 문장 평가는 1차로 키워드 매칭 → 통과한 문장은 LLM 스킵 가능

### 5.3 채점 흐름 API

| 함수 | 동작 |
|---|---|
| `gradeQuestions(submissionId)` | 객관식 정/오 계산. 정답은 비공개로 반환(`is_correct`만). |
| `getHint(questionId, level)` | 힌트 단계별 반환. 없으면 null. |
| `revealAnswer(questionId)` | 마지막 단계: 정답+해설 공개. |

---

## 6. AI 평가 프롬프트 구조

> 모든 프롬프트는 **시스템 프롬프트(선생님 해설 = ground truth) + 사용자 프롬프트(학생 답안)** 구조. 출력은 JSON 강제.

### 6.1 문장 평가 프롬프트 템플릿

```text
[SYSTEM]
당신은 국어 비문학 독해 채점 조교입니다.
당신의 유일한 기준은 "선생님 해설"입니다. 새로운 해석을 만들지 마세요.
학생의 표현이 달라도 의미가 같으면 인정하세요.
핵심어 누락·관계 오해는 감점하세요.
출력은 반드시 지정된 JSON 스키마를 따르세요.

[USER]
<선생님 해설>
원문장: {original_sentence}
요약: {teacher_sentence_summary}
핵심어: {core_keywords}
문장 기능: {sentence_function}
앞문장 관계: {relation_to_previous_sentence}
그룹: {groups}
자주 나오는 오류: {common_errors}

<학생 답안>
밑줄 어절: {underlined_eojeols}
자동 추출: {auto_extracted_summary}
학생 수정: {student_edited_summary}
학생이 선택한 기능: {selected_function}
학생 그룹: {student_groups}

다음 JSON으로만 응답하세요:
{
  "similarity_score": <0-100 정수>,
  "matched_keywords": [string],
  "missing_keywords": [string],
  "extra_keywords": [string],
  "relation_correct": boolean,
  "group_status": "good" | "partial" | "poor",
  "good_points": [string],   // 최대 2개, 각 1문장
  "missing_points": [string],// 최대 3개, 각 1문장
  "rewrite_suggestion": string, // 선생님 요약 스타일로 1줄
  "status": "good" | "partial" | "poor"  // 85+/60-84/<60
}
```

### 6.2 문단 요약 평가 프롬프트

핵심어 대신 **문단 기능**과 **요약 핵심**을 비교. 동일한 JSON 스키마 변형.

### 6.3 회상 평가 프롬프트

- 입력: 전체 문단 요약(선생님) + 학생 회상 텍스트.
- 출력: 문단별 회상 일치도 + 사라진 문장층(예: "예외 조건", "대조 사례") 식별.

### 6.4 오답 원인·해결책 평가 (구체성 판별)

```text
[SYSTEM]
당신은 학생의 오답 원인·해결책 작성이 충분히 구체적인지 판별합니다.

좋은 기준:
- 원인: 6하원칙(어디서/왜/어떻게/언제 처리 실패)이 드러남
- 해결책: 다음에 어떤 "행동"을 할지 구체적으로 적힘

[USER]
원인: {root_cause}
해결책: {solution}

{
  "cause_specificity": 0-100,
  "solution_actionability": 0-100,
  "missing_dimensions": [string],   // 예: "어디서 막혔는지가 빠짐"
  "rewrite_hint": string            // 학생이 보강할 방향 1줄
}
```

---

## 7. 채점(유사도) 알고리즘

### 7.1 문장 단위 점수

```
score = 0.4 * keyword_recall + 0.3 * keyword_precision + 0.3 * llm_semantic_score
```

- `keyword_recall = |matched ∩ teacher_keywords| / |teacher_keywords|`
- `keyword_precision = |matched ∩ teacher_keywords| / |student_keywords|`
- `llm_semantic_score` = LLM이 부여한 0-100 의미 일치도

> MVP에서는 단순화: **LLM이 부여한 `similarity_score` 단일 값**을 점수로 사용. v2에서 키워드 정밀도 가중치 추가.

### 7.2 강조 임계값

| 점수 | 표시 | UX |
|---|---|---|
| ≥ 85 | 🟢 초록 | "잘 정리됨" |
| 60-84 | 🟡 노랑 | "조금 더 정확히" |
| < 60 | 🔴 빨강 | "다시 보기 강조 + 선생님 해설 비교 + 구문장 저장 버튼" |

### 7.3 총점

```
total = Σ(sentence_scores * weights) + paragraph_scores + recall_score + struggle_handling_score
```

Skip한 문장은 0점 + 자동 구문장 저장.

---

## 8. 기술 스택

| 영역 | 선택 | 이유 |
|---|---|---|
| 프론트 프레임워크 | **React + TypeScript + Vite** | 기존 프로젝트(ENG/deck) 패턴 일관 |
| UI | **Tailwind CSS v3** | 빠른 프로토타입 |
| 라우팅 | **React Router v6** | 표준 |
| 상태 | **Zustand** | Redux 대비 가벼움, 학습/제출 상태 관리 |
| PDF 렌더 | **react-pdf (pdfjs-dist)** | 안정적, 캔버스 기반 |
| 드로잉 레이어 | **react-konva** | 캔버스 위 밑줄/형광펜 객체 관리 용이 |
| 제스처 인식(v2) | **$1 Unistroke Recognizer (JS port)** | 가벼움, 원/세모 인식 가능 |
| 인증 | **Firebase Auth (Email + Google)** | ENG 패턴 |
| DB | **Firestore** | 실시간 동기화, Security Rules |
| 파일 | **Firebase Storage** | PDF, 사진 |
| 서버리스 | **Cloud Functions (Node 20)** | AI API 키 보호, 채점 로직 |
| AI | **Claude Sonnet 4.6** (평가) + **Haiku 4.5** (보조) | 한국어 강함, JSON 신뢰성 |
| 호스팅 | **Vercel** 또는 **Firebase Hosting** | 결정 보류 — 아래 11.1 참조 |

---

## 9. MVP 단계별 개발 순서

### Phase 0 — 셋업 (1주)
- Vite + TS + Tailwind 스캐폴드
- Firebase 프로젝트 생성, Auth/Firestore/Storage/Functions 활성화
- 최초 가입자 = admin 로직 (ENG 패턴 재사용)
- 기본 라우팅, 보호 라우트
- Security Rules 초안

### Phase 1 — 선생님 콘텐츠 입력 (1.5주)
- S15 선생님 지문 입력 화면
- 지문/문단/문장/문제 + 해설 필드 일괄 입력 UI
- PDF 업로드 → Storage
- 입력 데이터 검증 (필수 필드 빠짐 방지)

### Phase 2 — 학생 풀이 + 답 체크 (2주)
- S2 지문 선택, S3 풀이 방식 선택
- **S4 시험지 화면 (잠긴 PDF + 도구 레이어)** ← 난이도 높음
- S5 사진 제출 + 답 입력
- S6 채점 결과 (정/오만, 정답 비공개)
- Retry / 힌트 / 정답 공개 흐름

### Phase 3 — 문장 정리 + 문단 요약 (3주, 최대 난이도)
- **S7 어절 토큰화 + 밑줄 → 자동 추출** ← 핵심 난이도
- 기호 빠른 입력 버튼
- 형광펜 그룹 (색 기반, 제스처 없이)
- S8 문단 요약 + 1문단 단위 내부 채점
- 빨강 강조 + 선생님 해설 좌우 비교
- S9 어려운 문장 처리

### Phase 4 — 회상 + 오답 + AI 리포트 (2주)
- S10 전체 회상
- S11 오답 원인·해결책 입력
- S12 AI 피드백 리포트
- AI 함수 4개 구현 (evaluateSentence/Paragraph/Recall/RootCause)
- finalizeReport 종합

### Phase 5 — 게시판 (1주)
- S13 오답 게시판 (자동 적재 + 수동 추가)
- S14 구문장 게시판 (자동 + 수동)

### Phase 6 — 선생님 대시보드 (1주)
- S16 학생 진척도 + AI 피드백 검토/수정

### Phase 7 — 다듬기 (1주)
- 제스처 인식 (선택)
- 강제 portrait lock 안정화
- 비용 모니터링 (AI 호출 캐싱)

**MVP 최소 범위: Phase 0–4.** (게시판·대시보드는 사용자가 진짜 필요하다고 느낄 때 추가)

---

## 10. 개발 난이도가 높은 기능과 대체 구현

| 기능 | 난이도 | 핵심 어려움 | 대체/단순화 |
|---|---|---|---|
| PDF 확대·스크롤 완전 차단 (iPad Safari) | ★★★★ | iOS 핀치줌은 CSS만으로 막기 어려움 | `viewport` meta `maximum-scale=1, user-scalable=no` + `touch-action: none` + 다중 터치 무시. 완벽 차단 안 되면 "전용 PWA 모드" 안내 |
| Apple Pencil만 인식 (손바닥 인식 방지) | ★★★ | Pointer Events `pointerType==='pen'` 필터 가능, 단 모든 디바이스 호환 보장 어려움 | "Pencil 모드 / 손가락 모드" 토글 제공 |
| 어절 단위 밑줄 + 토큰 자동 추출 | ★★★ | 한국어 어절 분리 자체는 공백 split로 충분. 밑줄 hit-test가 까다로움 | 각 어절을 `<span>`으로 렌더, drag 시 좌표 → 어절 인덱스 매핑. 부분 어절 선택은 어절 전체로 클램프 |
| 원/세모 제스처 인식 | ★★★★ | 학생마다 그리는 모양 다름 | **MVP는 버튼만.** 제스처는 v2에서 $1 Recognizer로 |
| AI 의미 유사도 정확성 | ★★★ | Claude가 짧은 핵심어 요약 비교 시 과대평가/과소평가 가능 | 키워드 매칭 + LLM 점수 가중 합. 선생님이 AI 피드백 후처리(수정) 가능 |
| AI 호출 비용 | ★★ | 문단마다 호출하면 비쌈 | 캐싱(동일 student_edited_summary면 재사용) + 1차 키워드 필터로 LLM 스킵 |
| PDF 위 그림 좌표를 데이터로 저장 | ★★ | PDF 페이지 좌표계 vs 캔버스 좌표계 변환 | 정규화 좌표(0-1) 저장 + 렌더 시 페이지 크기로 환산 |

---

## 11. 결정 보류 (다음 라운드에서 정할 것)

### 11.1 호스팅: Firebase Hosting vs Vercel
- 기존 ENG 프로젝트는 Firebase, 최근 OCR/cardcollection은 Vercel.
- Functions 통합·Auth/Storage 일체형 → **Firebase Hosting 권장**.
- Vercel 선호 시 Functions는 Firebase에 두고 프론트만 Vercel.

### 11.2 결제·과금
- MVP 무료. v2에서 구독·학원 단위 결제 검토.

### 11.3 다선생님 / 학원 단위
- MVP는 단일 선생님(jaehee05). 추후 `tenants/{tenantId}` 추가.

### 11.4 학생 디바이스 가정
- iPad + Apple Pencil 우선 최적화. 데스크탑은 선생님 입력 화면 위주.

---

## 12. 보안 & 권한 (Firestore Security Rules 핵심)

```
match /users/{uid} {
  allow read: if request.auth.uid == uid || isAdmin();
  allow write: if request.auth.uid == uid && !changingRole();
}

match /passages/{pid}/{document=**} {
  allow read: if signedIn();
  allow write: if isAdmin();
}

match /submissions/{sid}/{document=**} {
  allow read, write: if isOwner(sid) || isAdmin();
}

match /errorNotebook/{uid}/{document=**} {
  allow read, write: if request.auth.uid == uid || isAdmin();
}
```

- 모든 AI 호출은 Functions 경유. API 키는 Functions 환경변수.
- PDF/사진 Storage 규칙: 학생은 자기 업로드만 읽기 가능, 선생님은 자기 학생 것 전체 읽기.

---

## 13. 비용·성능 메모

- **AI 호출 빈도**: 지문 1개당 약 (문장 수 × 1) + (문단 수 × 1) + 1(회상) + (틀린 문제 수 × 1) 회.
  - 비문학 지문 평균 5문단 × 4문장 = 20문장 → 호출 ≈ 26회. Sonnet 4.6 기준 지문당 약 $0.05~0.10 예상.
- **캐싱**: `student_edited_summary` 해시로 동일 답안 재호출 방지.
- **프롬프트 캐싱**: 선생님 해설 블록을 prompt cache로 묶어 호출당 토큰 감소(반복 호출 시 90% 절감).

---

## 14. 다음 액션 (구현 시작 전 결정 필요)

1. 호스팅 결정 (Firebase Hosting vs Vercel)
2. Phase 0 셋업 즉시 시작 여부
3. PDF 샘플 1개 + 해설 1세트 준비(설계 검증용 더미 데이터)
4. iPad 실기기 테스트 환경 확보(시험지 화면 검증에 필수)
