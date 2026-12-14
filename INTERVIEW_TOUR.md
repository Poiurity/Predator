# INTERVIEW_TOUR.md — Living Stage (Predator) 면접 대비 투어

> 2026-07-22 기준. 모든 주장은 파일:라인으로 검증함. 테스트 110개 전부 통과 확인 (`npx vitest run` → `Tests 110 passed (110)`).

---

## 1. 30초 설명 멘트

> "2026 Google I/O 해커톤에 솔로로 출품한 프로젝트입니다. 발표자가 말하는 동안
> Gemini 3.5 Flash가 실시간으로 슬라이드를 생성하는 음성 기반 프레젠테이션
> 도구예요. Web Speech API로 발화를 받아서 오케스트레이터 호출로 레이아웃을
> 정하고, 슬롯별 위젯을 병렬 스트리밍으로 채웁니다. 해커톤 시간 제약 안에서
> 데모 신뢰성에 집중했습니다 — 스키마 이중 검증, 503 지수 백오프, 4초 안에
> 유효한 씬이 안 오면 리허설 캡처로 정직하게 폴백하는 구조요. 출품해서
> 심사까지 받았습니다."

수상 관련 언급은 하지 않는다. "출품·심사받음"까지만.

---

## 2. 열어둘 파일 2~3개

| 파일 | 한 줄 설명 |
|---|---|
| `src/lib/gemini.ts` | 모델 호출 표면 전부 — 모델 상수(`gemini-3.5-flash`, 43행), 스트리밍 + partial-json, AJV 재검증, 폴백용 typed error |
| `src/lib/retry.ts` | 503/429 지수 백오프 (max 4회, base 400ms, 지터 0–200ms, abort-aware sleep) — 파일 전체가 69줄이라 통째로 설명 가능 |
| `server.js` | Cloud Run 단일 컨테이너: 정적 서빙 + `/v1beta/*` 프록시, `GEMINI_API_KEY`를 서버에서만 주입 (77행) |

---

## 3. 예상 질문 2개 + 답

**Q1. "API 키는 어떻게 보호했나요?"**

> "브라우저 번들에는 키가 아예 없습니다. SDK가 생성 시 apiKey 값을 요구해서
> `"proxied"`라는 논시크릿 센티널을 넣고(`src/lib/gemini.ts:57-60`), 모든 호출을
> same-origin `/v1beta/*`로 보냅니다. Cloud Run의 Node 프록시가 요청을 받아
> 업스트림 URL에 서비스 환경변수의 실제 키를 쿼리 파람으로 붙입니다
> (`server.js:72-77`). 추가로 push 전에 `npm run scan:keys`로 `AIza...` 패턴
> 유출 스캔을 돌렸습니다."

**Q2. "LLM이 깨진 JSON을 주면 어떻게 되나요?"**

> "3중 방어입니다. 첫째, 요청 자체에 `responseJsonSchema`를 실어 구조화 출력을
> 강제합니다(`src/lib/gemini.ts:139, 222`). 둘째, 응답을 파싱한 뒤 AJV로
> 재검증합니다 — 컴파일된 밸리데이터는 `src/lib/schemas.ts:76` 이하, 검증 실패
> 시 typed `GeminiValidationError`를 던집니다(`gemini.ts:161-167, 284-291`).
> 스트림이 중간에 끊기면 partial-json으로 복구를 시도하되 AJV를 통과해야만
> 위젯이 `ready`가 됩니다(`gemini.ts:266-283`). 셋째, 4초 내 유효한 씬이 없으면
> 리허설 캡처로 폴백하고, TTS와 배너로 폴백 상태임을 공개합니다. 위젯 단위
> ErrorBoundary라 하나가 깨져도 씬 전체는 살아있습니다."

---

## 4. 정직성 경계 (중요)

- **"Cloudflare Worker"라고 말하지 말 것.** Cloudflare Worker 프록시는 스펙
  문서의 계획이었고(`living_stage_spec_v2_3_merged.md:143`, `.gitignore:28-34`에
  흔적), **실제 구현은 Cloud Run 위의 Node `server.js`다** (`server.js:1-4`).
  "키를 클라이언트에서 분리한 서버사이드 프록시"는 사실이므로 그렇게 말한다.
  이력서에 Cloudflare Worker로 적혀 있다면 수정하거나, 질문받으면 "스펙 단계
  계획이었고 최종적으로 Cloud Run 단일 컨테이너로 단순화했다"고 답한다.
- **음성 편집(patch)은 미완성.** `callPatch`는 "Stub provided... gated on H5
  timeline"으로 명시된 스텁이다(`src/lib/gemini.ts:355-357`). 동작한다고
  주장하지 않는다.
- **캐시 히트 수치 주의.** README의 "~4,500-token byte-stable prefix ...
  cache-hitting at ~3,300–3,800 tokens" 주장은 코드로 재검증 불가(당시 콘솔
  HUD 관측치). "개발 중 usage 메타데이터로 관측했다" 수준으로만 말한다.
- **검증된 사실 (자신 있게 말해도 됨):** 모델 `gemini-3.5-flash`
  (`src/lib/gemini.ts:43`), AJV 이중 검증, 503 백오프(`src/lib/retry.ts:9-50`),
  테스트 110개 통과 (2026-07-22 로컬 실행 확인).
- 수상·순위 관련 주장 금지. "출품하고 심사받았다"까지만.

---

## 5. 화면공유 안전 점검

- [ ] 루트의 `error list` 파일(미추적, 원시 에러 덤프)과 `DESIGN.md`(미추적)를
      닫아두거나 화면에 띄우지 않는다 — 민감하진 않지만 정리 안 된 인상.
- [ ] 터미널에서 `history`, `echo $GEMINI_API_KEY` 금지. 로컬 실행 시
      `GEMINI_API_KEY=AIza... node server.js` 형태로 키가 셸 히스토리에 남아
      있을 수 있다 — 히스토리 검색(Ctrl-R) 화면 노출 주의.
- [ ] `.env` 파일은 없고 `.env.example`만 있음(확인됨). 새로 만든 적 있다면
      공유 전 `npm run scan:keys` 한 번 실행.
- [ ] Cloud Run 데모 URL은 README에 이미 공개된 것이므로 노출 무방.
- [ ] 브라우저 DevTools를 열 거면 Network 탭의 요청 URL에 키가 없음(`key=`는
      서버에서 붙음)을 오히려 셀링 포인트로 활용 가능.
