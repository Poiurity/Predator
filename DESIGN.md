# DESIGN.md — Living Stage

> **무엇:** Living Stage(말하는 속도에 맞춰 자라나는 생성형 UI 무대)의 디자인 시스템.
> **레퍼런스 기반:** VoltAgent `awesome-design-md`의 **Bugatti** DESIGN.md(`design-md/bugatti/DESIGN.md`)의 *시각 어휘*(pure-black · 모뉴멘탈 디스플레이 · 3-패밀리 폰트 · 무-악센트 규율)를 채택. 대안 어휘는 **xAI**(`design-md/x.ai/DESIGN.md`).
> **단, 철학은 다르다:** Bugatti는 *정적·느림·사진 중심*. Living Stage는 *동적*(자라나고 떠다님). 토큰은 빌리되 모션 모델은 훨씬 키네틱하다. Bugatti의 희귀 ice-blue 링크색(`#c3d9f3`)을 **단일 phosphor 악센트**로 승격(버블/커서 글로우 가독성).
> **빌드 연계:** `living_stage_spec_v2_3_merged.md`. 정점 = hero `Sim` 위젯(중앙·결정론·60fps). 보조 위젯 = 뒤로 축소되어 떠다니는 honeycomb 버블.
> **불변 제약:** 슬라이더 ~10Hz 재계산 중에도 60fps. 버블/배경 모션은 **CSS transform/opacity만**(React 재렌더 0). 정점(Sim 차트)은 hand-rolled canvas/svg.

---

## 0. 인터랙션 모델 (이 프로젝트의 심장 — 다른 어떤 절보다 우선)

세 가지 사용자 선호를 시스템의 1급 규칙으로 못박는다.

### 0.1 중앙 포커스 (말할 때마다 주가 되는 UI는 가운데에)
- 현재 생성 중인 / 방금 호명된 위젯 = **hero**. 화면 **정중앙**에 가장 크게(`stage-hero` 슬롯, 뷰포트의 ~48–60%).
- hero는 **단 하나.** 새 발화로 새 hero가 뜨면 이전 hero는 0.2절대로 강등(버블화).
- hero 주변은 **순수 검정 void** + 넉넉한 여백(Bugatti whitespace 철학). 그 무엇도 hero와 시선 경쟁 안 함.
- hero가 `Sim`이면(권장 기본) 내부 슬라이더·미니차트가 살아 움직이는 유일한 표면.

### 0.2 honeycomb 버블 (이미 생성됐거나 주가 아닌 UI는 뒤에 작게 둥둥)
- 비-hero / 과거 위젯 = **bubble.** 원형(또는 squircle) 컨테이너로 **축소**(원본의 ~14–22%)되어 hero 뒤·주변에서 **느리게 드리프트.**
- Apple Watch 격자(honeycomb)의 *개념*만 차용: **클러스터 + 거리에 따른 크기 감쇠**(중앙에서 멀수록 작고 흐릿). 애플의 실제 UI를 복제하지 않음.
- 버블은 **요약 미리보기**(제목 + 한 줄 메트릭 또는 미니 스파크라인)만. 인터랙티브 0 — 탭하면 다시 hero로 승격(시간 있을 때 §16 확장).
- 드리프트는 **장식**이지 정보가 아니다. 끊겨도 데모 무손상.

### 0.3 폰트는 레퍼런스를 따른다
- §2의 3-패밀리(Saira Condensed / EB Garamond / JetBrains Mono)를 hero·버블·라벨 전역에 일관 적용. 위젯이 바뀌어도 폰트는 절대 안 바뀜 = 무대의 일관된 목소리.

### 0.4 상태 전이 (한눈 다이어그램)
```
[발화] → 키워드 프리스폰(스켈레톤, 중앙) 
        → fill 도착 → hero로 grow-in(중앙, 확대 + phosphor 글로우 1펄스)
[다음 발화] → 직전 hero가 demote: 중앙→궤도, 100%→18%, 선명→흐림, 정지→드리프트
            → 새 스켈레톤이 중앙 차지
[폴백] → 동일 전이를 리허설 캡처로 재생(§11 빌드스펙). 모션 문법 동일 = 티 안 남.
```

---

## 1. Overview

Living Stage는 **순수 검정 무대(`#000000`)** 위에서 발표자의 말에 반응해 UI가 자라나는 생성형 인터페이스다. 시각 어휘는 Bugatti의 *engineered restraint*에서 가져온다: 악센트 없는 흑백, 모뉴멘탈 디스플레이 타이포, 하어라인 디바이더, 투명 pill. 그러나 무대는 결코 정적이지 않다 — **단 하나의 hero가 중앙에서 살아 움직이고, 나머지는 honeycomb 버블이 되어 void를 떠다닌다.** 브랜드의 인상은 "준비된 슬라이드의 소멸": 화면은 만드는 것이 아니라 말하면 거기 자라난다.

**Key Characteristics**
- 순수 검정 `#000000` 캔버스, 라이트 모드 없음. void가 곧 무대.
- 동시에 시선을 끄는 표면은 **항상 정확히 하나(hero, 중앙).** 나머지는 작고 흐린 드리프트 버블.
- 3-패밀리 폰트 트리니티(condensed display / serif body / mono label). weight 400만, 강조는 크기·트래킹·대비로.
- 단일 phosphor 악센트(`#c3d9f3`)는 글로우·커서·활성 슬라이더에만. 그 외 전부 흑백.
- 모션은 고가치 순간에 집중: grow-in 1회, demote 전이 1회, 버블 드리프트(앰비언트). 산발적 마이크로 인터랙션 회피.
- 60fps 불변: 정점 Sim은 hand-rolled 차트, 버블은 transform-only.

---

## 2. Typography (레퍼런스 = Bugatti 트리니티)

### 2.1 Font Family (오픈소스 대체 — Bugatti 폰트는 독점)
1. **Display — `Saira Condensed`** (weight 400). 모든 hero 제목·위젯 타이틀·무대 타이틀. **UPPERCASE + wide tracking.** condensed라 큰 사이즈에서 "모뉴멘탈 + 정밀" 인상. `letter-spacing: 0.05em`.
2. **Body — `EB Garamond`** (regular). 본문·리드·설명·Annotate 텍스트. sentence-case, 트래킹 0. serif 본문이 올-산스 생성형 UI 군중에서 *차별화*(Creativity 35%).
3. **Mono — `JetBrains Mono`** (regular). 버튼·트랜스크립트·메트릭 리드아웃·축·캡션·HUD. UPPERCASE 라벨은 `letter-spacing: 0.15em`.

> 분할은 절대적: Display를 본문에, Mono를 문단에, Body를 버튼에 쓰지 않는다. 이 트리니티가 무대의 일관된 목소리다.

```css
:root{
  --font-display: "Saira Condensed", "Arial Narrow", sans-serif;
  --font-body:    "EB Garamond", Garamond, "Times New Roman", serif;
  --font-mono:    "JetBrains Mono", "SF Mono", ui-monospace, monospace;
}
```
로드: `@fontsource/saira-condensed`, `@fontsource/eb-garamond`, `@fontsource/jetbrains-mono` (또는 Google Fonts 1콜). ⚠️ 프리로드 — 폰트 FOUT가 grow-in과 겹치면 hero가 깜빡.

### 2.2 Hierarchy
| Token | Size | Weight | Tracking | Font | Use |
|---|---|---|---|---|---|
| `display-hero` | 56–72px(clamp) | 400 | 0.05em | Display | hero 위젯 타이틀(중앙) |
| `display-bubble` | 13px | 400 | 0.04em | Display | 버블 타이틀(축소·UPPERCASE) |
| `metric-xl` | 40px | 400 | 0 | Mono | Sim 리드아웃 핵심 숫자 |
| `eyebrow` | 11px | 400 | 0.15em | Mono | 섹션/위젯 종류 라벨(UPPERCASE) |
| `body` | 16px | 400 | 0 | Body | Annotate·설명 |
| `transcript` | 14px | 400 | 0.02em | Mono | 상시 트랜스크립트(하단) |
| `button` | 13px | 400 | 0.15em | Mono | pill 버튼(UPPERCASE) |

### 2.3 Principles
- **Bold 금지.** 전부 weight 400. 강조 = 크기 + 트래킹 + 대비 + 패밀리.
- **Display는 UPPERCASE wide-track.** tight tracking은 위반.
- **숫자는 Mono.** Sim 리드아웃·축·HUD가 "machined" 정밀감.

---

## 3. Colors

### 3.1 Surface (모두 검정 계단 — 대비 점프 없음)
| Token | Hex | Use |
|---|---|---|
| `--canvas` | `#000000` | 무대 바닥. 유일한 진짜 표면. |
| `--surface-soft` | `#0d0d0d` | 버블 내부 미세 채움(테두리 거의 없이). |
| `--surface-card` | `#141414` | hero 카드 채움(거의 검정). |
| `--surface-elevated` | `#1f1f1f` | 중첩(Sim 차트 패널). |
| `--hairline` | `#262626` | 1px 디바이더·카드 아웃라인. |
| `--hairline-strong` | `#3a3a3a` | 슬라이더 트랙·입력 언더라인. |

### 3.2 Text
| Token | Hex | Use |
|---|---|---|
| `--ink` | `#ffffff` | hero 제목·1급 텍스트. |
| `--body` | `#cccccc` | 본문(약간 쿨). |
| `--muted` | `#999999` | 캡션·날짜·버블 메트릭. |
| `--muted-soft` | `#666666` | 드리프트 버블의 흐린 라벨·범례. |

### 3.3 Accent (단 하나 — phosphor)
| Token | Hex | Use |
|---|---|---|
| `--phosphor` | `#c3d9f3` | **유일한 비-흑백.** grow-in 글로우 1펄스 · 슬라이더 활성 thumb · 차트 커서선 · hero 외곽 미세 글로우. |
| `--phosphor-dim` | `rgba(195,217,243,0.18)` | 버블 외곽 글로우(작게·은은히, 드리프트 가독성). |

> 규율: 악센트는 **움직이거나 살아있는 것**(글로우·커서·활성 슬라이더)에만. 정적 텍스트·테두리는 절대 phosphor 안 씀. → "지금 이게 살아있다"의 시각 신호로 phosphor를 예약.

### 3.4 Semantic
- `--warn #d4a017` (expr 검증 실패 위젯 라벨), `--ok #5fa657`(거의 안 씀). 마케팅 표면엔 미출현.

---

## 4. Layout — 무대 좌표계

```
            ┌─────────────── viewport (#000000) ───────────────┐
            │   ·bubble        ·bubble                          │
            │        ╲           ╱                              │
            │         ┌───────────────────┐                     │
            │  ·bubble│   STAGE-HERO       │·bubble              │
            │         │  (중앙, 48–60vw)   │                     │
            │         │  Sim: slider+chart │                     │
            │         └───────────────────┘                     │
            │      ·bubble          ·bubble                      │
            │                                                    │
            │  ░░░ transcript (mono, 상시, 하단 고정) ░░░         │
            └────────────────────────────────────────────────────┘
```
- **Stage** = `position: fixed; inset: 0;` 단일 레이어. fl/grid 아님 — hero는 absolute-center, 버블은 궤도 좌표.
- **Hero 슬롯:** `place-items: center;` 중앙. `clamp(320px, 56vw, 720px)`.
- **버블 궤도:** hero 중심 기준 극좌표(반경 R, 각 θ). R 클수록 size↓·blur↑·opacity↓ (honeycomb 거리 감쇠). 최대 동시 버블 ~6, 초과 시 가장 오래된 것 fade-out.
- **Spacing:** `--s: 8px` 베이스. 무대 패딩 `--s*10`(80px, Bugatti 넉넉한 리듬). 버블 간 최소 간격 `--s*4`.
- **Transcript:** 하단 고정, mono, `--muted`, 상시. 신뢰 앵커(§빌드 §8).

---

## 5. Motion — 키네틱 모델 (Bugatti가 절대 안 할 부분)

> CSS-first. React 재렌더 유발 금지. `motion`(Framer) `layout` prop = grow/demote FLIP. 버블 드리프트 = pure CSS keyframes.

| 모션 | 트리거 | 스펙 |
|---|---|---|
| **skeleton-in** | 프리스폰(≤150ms) | 중앙에 hairline 윤곽 페이드인 200ms. |
| **grow-in** | hero fill 도착 | scale 0.86→1 + opacity 0→1, 360ms `cubic-bezier(.2,.8,.2,1)`. 동시에 phosphor 외곽 글로우 1펄스(480ms 후 소멸). |
| **demote** | 새 hero 등장 | 직전 hero: 중앙→궤도, scale 1→0.18, blur 0→3px, opacity 1→0.55, 520ms. `motion layout`. |
| **drift** | 버블 상시 | `translate` + 미세 회전, 12–20s 무한 ease-in-out, 버블마다 위상 다름. transform-only(컴포지터). |
| **slider-live** | 드래그 | thumb phosphor, 차트 커서선 phosphor. ~10Hz rAF throttle. 차트 redraw는 canvas(React 밖). |
| **fallback-announce** | 라이브 끊김 | 하단 배너 슬라이드업 + 음성 고지(§11 빌드). demote/grow 문법 그대로 재생 → 티 안 남. |

**규율:** 고가치 순간(grow·demote)에 모션 집중. 버블 드리프트는 앰비언트(저비용). `prefers-reduced-motion` 시 드리프트·블러 끔(grow/demote는 즉시 컷).

---

## 6. Components

### 6.1 Hero Card (정점 — 중앙)
- 채움 `--surface-card`, 1px `--hairline`, radius `16px`. 외곽 미세 phosphor 글로우(`box-shadow: 0 0 0 1px rgba(195,217,243,.10), 0 8px 40px rgba(195,217,243,.06)`).
- 내부: `eyebrow`(mono, 위젯 종류) → `display-hero` 타이틀 → 콘텐츠(Sim: 차트 + 슬라이더 + mono 리드아웃).

### 6.2 Bubble (축소 위젯 — 궤도)
- 원형/squircle, `--surface-soft` 채움, `--phosphor-dim` 1px 외곽, radius `9999px`(원) 또는 `28px`(squircle).
- 내부: `display-bubble` 타이틀 1줄 + 미니 스파크라인 또는 핵심 메트릭 1개. 그 외 전부 생략(축소 가독성).
- blur·opacity는 궤도 반경 함수(§4). `pointer-events: none` 기본(확장 시 탭→승격).

### 6.3 Slider (Sim 내부 — 유일한 인터랙티브)
- 트랙 `--hairline-strong`, thumb `--phosphor`(글로우 동반), 라벨·값 mono.

### 6.4 Pill Button (텍스트 모드 입력 등)
- 투명 배경 + 1px 흰색 아웃라인(`rgba(255,255,255,.25)`), radius pill, 라벨 `button`(mono UPPERCASE). Bugatti 투명 CTA 차용.

### 6.5 Transcript Bar / HUD
- Transcript: 하단, mono, `--muted`, 상시. HUD(`cachedContentTokenCount` 등): 우상단 구석, `caption` mono `--muted-soft`, 데모 시 토글 off.

---

## 7. Signature (이 무대만의 인상)
- **하나의 살아있는 중심 + 떠다니는 기억들.** 무대엔 항상 정확히 하나의 살아있는 hero, 나머지는 phosphor로 은은히 빛나는 honeycomb 버블 기억. 이 단일성이 시선을 정점으로 강제.
- **phosphor = 생명 신호.** 검정·백색 정적 위에서 옅은 phosphor 글로우만이 "지금 이게 반응한다"를 말한다.
- **타이포가 곧 무대장치.** condensed 모뉴멘탈 제목이 중앙에서 막이 오르듯 grow-in.

---

## 8. Do's and Don'ts

**Do**
- 동시에 살아있는 hero는 **항상 하나.** 새 hero = 직전 hero 즉시 demote.
- 버블·hero·라벨 전역에 **동일 3-패밀리 폰트** 유지(위젯이 바뀌어도 목소리 불변).
- phosphor를 **움직이는/살아있는 것**에만(글로우·커서·활성 슬라이더).
- 버블 드리프트는 **transform/opacity만**(컴포지터, 60fps 보존).
- 정점 Sim 차트는 **hand-rolled canvas/svg**(recharts 금지 — 빌드 §6).

**Don't**
- hero를 둘 이상 동시에 살리지 마라(시선 분산 = 정점 약화).
- phosphor를 정적 텍스트·테두리에 칠하지 마라(생명 신호가 희석).
- 버블에 인터랙션·세부 데이터 넣지 마라(축소 가독성 붕괴, 재렌더 비용).
- Bold weight·gradient·드롭섀도(글로우 제외)·purple-on-white 제너릭 AI 미감 금지.
- 슬라이더 드래그가 store를 때려 버블을 재렌더하게 두지 마라(Sim 내부 로컬 state — 빌드 §6).

---

## 9. Iteration Guide / 적용 순서
1. **토큰 먼저:** §2·§3 CSS 변수를 `:root`에 박고 폰트 프리로드. (빌드 H1 시작 시)
2. **무대 좌표계:** §4 Stage fixed 레이어 + hero absolute-center + 버블 극좌표 헬퍼.
3. **모션:** §5 grow-in/demote는 `motion layout`, drift는 CSS keyframes. `prefers-reduced-motion` 분기.
4. **정점:** hero=Sim에 §6.1 + §6.3. 차트는 hand-rolled.
5. **버블:** demote된 위젯을 §6.2 버블로. 최대 6개, 거리 감쇠.
6. **검증:** 슬라이더 드래그 중 버블 재렌더 0(React DevTools Profiler) + 60fps(Performance).

## 10. Known Gaps / 레퍼런스와의 거리
- **honeycomb 인터랙션은 어떤 design.md에도 없음** — Bugatti/xAI는 시각 토큰 시스템. §0 인터랙션 모델은 이 프로젝트 고유 확장(Apple Watch 격자의 *개념*만 차용, 실제 UI 비복제).
- **Bugatti 철학과의 의도적 결별** — Bugatti는 정적·사진 중심. 여기선 토큰만 차용하고 모션은 키네틱. phosphor 악센트는 Bugatti의 희귀 링크색을 승격한 *확장*.
- **대안 어휘 xAI** — 더 테크/AI-native·약간 안전. 캔버스 `#0a0a0a`(near-black), 폰트 Inter `-0.04em`/Geist + Geist Mono. Bugatti가 너무 럭셔리하면 §2·§3을 xAI 토큰으로 스왑(인터랙션 §0은 그대로).

---

### 부록 — 레퍼런스 출처 (검증됨)
- **Bugatti (primary):** `https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/bugatti/DESIGN.md`
- **xAI (alternate):** `https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/x.ai/DESIGN.md`
- **컬렉션:** VoltAgent/awesome-design-md (DESIGN.md = 디자인 에이전트용 AGENTS.md, Google Stitch 포맷). 폰트 대체는 각 파일 "Note on Font Substitutes" 절 기준.
- ⚠️ 원 design.md는 브랜드 영감용 — 1:1 클론이 아닌 *영감*으로 사용(저장소 권고). 위 문서는 토큰을 차용하되 Living Stage 고유 시스템으로 재구성.
