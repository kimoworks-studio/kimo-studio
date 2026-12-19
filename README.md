# KIMO Studio — AI Character Prompt & Status Box Counter / Live Previewer

> **AI 캐릭터챗 제작자를 위한 무료 단일 페이지 웹툴** — 위프(WHIF) · 크랙(Crack) · 버블챗(BubbleChat) 프롬프트 UTF-16 글자수 카운터 + 자동 상태창(📅📍👔👗 ⚡🤍 💭 🔞) · 💬 인챗 메신저 · `{{img::ID}}` · 대사 말풍선 라이브 미리보기.
> 만든 곳: **KIMO STUDIO (@kimoworks)** · Micro Web Tool Pipeline #1 · 2026-12-19

- 실행 파일: [`index.html`](./index.html) (단일 HTML, 외부 CDN·라이브러리·서버 0개)
- 검증 스크린샷: [`preview.png`](./preview.png) (데스크톱 1440×1120) · [`preview-mobile.png`](./preview-mobile.png) (모바일 390×844 첫 화면) · [`preview-mobile-chat.png`](./preview-mobile-chat.png) (모바일 미리보기 섹션)
- 라이선스: 개인·상업적 캐릭터 제작에 무료 사용 가능 (재배포 판매는 금지)

---

## ✨ 핵심 기능

### 1. Real-time UTF-16 & Character Counter
- **UTF-16 코드 유닛 기준 카운터** — 위프·크랙·버블챗 화면 카운터와 같은 기준(이모지 🤍 = 2 units, 한글 1 unit, `{{user}}` 그대로 카운트).
- 실시간 **그린/앰버/레드** 진행 바: 0–79% 그린 · 80–99% 앰버(한도 임박) · 100% 이상 레드(한도 초과 −N자).
- 보조 통계: **문자(코드포인트)** · **이모지 개수** · **줄 수** · **공백 제외**.
- 플랫폼 프리셋 + 필드 탭별 상태 점(그린/앰버/레드).

| 플랫폼 | 필드 | 한도 (UTF-16) | 비고 |
|---|---|---:|---|
| **WHIF** | 프롬프트 (합산) | 3,000 | 캐릭터 프롬프트 + 예시 말투(상황/답변) + 시스템창 명령 + 시스템창 예시 합산 |
| | 캐릭터 소개 | 5,000 | 유저 공개 소개문 |
| | 챕터 (도입부) | 1,000 | 챕터 제목은 별도 10자 |
| | 작가 코멘트 | 1,000 | 캐릭터 페이지 하단 |
| **Crack** | 프롬프트 (합산) | 2,400 | 기본 프롬프트 + 등장인물 설명 합산 |
| | 캐릭터 설명 | 1,000 | |
| | 인트로 | 1,500 | |
| | 예시 대화 | 2,000 | |
| | 플레이 가이드 | 500 | |
| | 배경 | 500 | |
| **BubbleChat** | 조합형 프롬프트 (합산) | 5,800 | 직업/성격/말투/관심사/추가 설명 합산 — 2026.01 개편 공지 기준 |
| | 키워드북 항목 | 500 | 항목당 키워드 최대 5개 |
| | 통합형 프롬프트 | 50,000 | 공식 가이드 기준 |
| | 통합형 설정집 | 10,000 | 공식 가이드 기준 |
| **직접 설정** | 내 프롬프트 | 사용자 입력 | 한도 숫자를 직접 변경 (플랫폼 개편 대비) |

> 한도는 2026-12-19 시점의 각 플랫폼 화면·공지·공식 가이드 기준이며, 플랫폼 개편으로 바뀔 수 있습니다. 바뀐 경우 `직접 설정`에서 한도를 직접 입력하거나 `index.html`의 `PLATFORMS` 상수만 수정하면 됩니다.

### 2. Live Chat & Auto Status Box Previewer
오른쪽 모바일 폰 UI가 현재 필드의 텍스트를 실시간 파싱해 렌더링합니다.

| 원문 패턴 | 미리보기 렌더 |
|---|---|
| `📅 날짜 \| 📍 장소` | 상태창 상단 날짜·장소 칩 |
| `👔 …` `👗 …` `👕 …` | 착장 행 (그의 착장 / `{{user}}` 착장) |
| `⚡ 침식도 68% \| 🤍 집착 71% · 계약 전` | **퍼센트 미터 바** (50%+ 앰버 · 85%+ 레드) + 상태 노트 |
| `💭 …` | 이탤릭 속마음 인용 |
| `🔞 0회` | 성인 장면 횟수 배지 |
| `{{img::ID}}` | 상황별 이미지 슬롯 카드 (`{{img::ID}}` 코드 표시) |
| `"대사"` (또는 `(지문) "대사"`) | **짧은 말풍선 4~5개** — 연속 대사는 아바타를 묶어서 표시 |
| `💬 [관리국 내부망 — 한서율]` + `👤 이름: …` + `📎 …` | 시안 톤 **인챗 메신저 카드** (`[통화 연결]`은 통화 배너) |
| 일반 문단 | 내레이션 (감각 지문) |
| 폰 하단 입력창 | `{{user}}` 말풍선을 임시로 보내 미리보기 (로컬 전용) |

- 상태창 6줄(`📅📍👔👗 ⚡🤍 💭 🔞`)의 이전 5줄 포맷(`📅📍👕 ⚡🤍 🔎💭 🔞`)도 같은 파서로 렌더됩니다.
- `{{user}}` 토큰은 미리보기에서 보라색 강조 칩으로 표시.

### 3. One-Click Clean Copy & Export
- **깔끔 복사**: CRLF 정규화 · 제로폭 문자(`U+200B~200D`, `U+FEFF`, `U+2060`) 제거 · 줄 끝 공백 제거 · 3줄 이상 빈 줄을 2줄로 정리 후 클립보드 복사.
- **`.md` 내보내기**: 플랫폼명·내보낸 시각·필드별 UTF-16/한도/상태 표 + 각 필드 원고(현재 필드 우선).
- **`.json` 내보내기**: 플랫폼·필드·컴포넌트별 텍스트와 `utf16 / codePoints / emoji / lines / noSpace / ratio / status` 메타데이터. **다시 `가져오기`로 복원 가능**.
- **예시 채우기**(챕터 데모/상태창 예시) · **상태창 틀 삽입**(6줄 템플릿) · **지우기**.
- 입력 내용·선택 필드·캐릭터명은 브라우저 `localStorage`(`kimo-prompt-studio-v1`)에 자동 저장됩니다.

### 4. Built-in Funnel CTA
- 상단·푸터·하단 퍼널 카드 3종·채널 배너·JSON 링크에서 **@kimoworks** 리소스로 연결:
  - **Free Starter Pack ($0+)** — https://kimoworks.gumroad.com/l/free-starter-pack
  - **AI Character Creator Pro Kit ($9)** — https://kimoworks.gumroad.com/l/ai-character-creator-pro-kit
  - **2.5D CG Prompt Bible ($15)** — https://kimoworks.gumroad.com/l/cg-prompt-bible
  - **X @kimoworks** — https://x.com/kimoworks
  - **WHIF 플레이룸 《블랙 아카이브: 4인 전담 가이드》** — https://www.whif.io/playroom/fc8d375e-7652-4e0c-9c88-c284bbb04e32
  - **WHIF 작품 《블랙 아카이브: 제0관리국》** — https://www.whif.io/universes/80d4e0df-60df-4302-9856-d6de93565f3b
- 외부 스크립트·트래커 없음. 링크는 새 탭(`rel="noopener noreferrer"`).

---

## 🚀 실행 · 무료 배포 (자본금 0원)

### 로컬
```bash
# 방법 A: 파일을 브라우저로 바로 열기
open micro-tools/kimo-prompt-studio/index.html

# 방법 B: 로컬 서버 (검증용)
python3 -m http.server 8765 --directory micro-tools/kimo-prompt-studio
# → http://127.0.0.1:8765/
```

### 무료 호스팅 (택 1)
1. **Cloudflare Pages** (권장 · 무료 · 커스텀 도메인 가능): Cloudflare 대시보드 → Workers & Pages → Create → Pages → **Direct Upload** → 이 폴더(`micro-tools/kimo-prompt-studio`)를 그대로 드래그 업로드. 빌드 명령 없음, 출력 디렉터리 `/`.
2. **GitHub Pages** (예정 · 대상 저장소 `kimoworks-studio/kimo-studio`): 루트에 `index.html`·`.nojekyll`을 둔 공개 저장소 `main` 브랜치 → Settings → Pages → Deploy from a branch `main` / `/`. 목표 URL `https://kimoworks-studio.github.io/kimo-studio/`. (2026-12-20 연결된 GitHub App 권한에 `administration`/`pages`가 없어 저장소 생성·Pages 활성화 미완 — 소유자 확인 필요)
3. **Netlify Drop**: https://app.netlify.com/drop 에 폴더를 드래그 업로드.

> 호스팅 업로드는 외부 공개 행위이므로 메인 에이전트/다정님 확인 후 진행. 이 파일 자체는 업로드 없이도 로컬에서 100% 동작합니다.

### 권장 공개 URL (호스팅 후)
- `https://kimo-studio.pages.dev/` 등 → X(@kimoworks) 프로필/고정 트윗·위프 작가 코멘트·Gumroad 상품 설명에 링크.
- 이 도구는 **Creator Pro Kit($9)** 와 **WHIF 플레이룸**으로 보내는 무료 퍼널(리드 마그넷)입니다.

---

## 🔒 개인정보
- 모든 텍스트 처리·파싱·카운트·내보내기는 **브라우저 로컬**에서만 실행됩니다. 서버·외부 API 호출 없음.
- 입력 내용은 `localStorage`에만 저장되며, `지우기` 또는 브라우저 데이터 삭제로 완전히 제거됩니다.

## 🧪 검증 (2026-12-19)
- 로컬 HTTP 서버 + headless Chromium(Playwright)에서 데스크톱(1440×1120)·모바일(390×844) 렌더 스크린샷 확인: `preview.png`, `preview-mobile.png`, `preview-mobile-chat.png` (가로 넘침 없음: scrollWidth == innerWidth).
- 인터랙션 자동 검증 통과: 입력 실시간 반영 · 80% 앰버 · 100% 초과 레드(−N자) · 정확히 한도 도달 시 앰버 · WHIF 합산 컴포넌트(2,000+1,500=3,500/3,000) · 상태창 틀 삽입 · 플랫폼/필드 전환 · 직접 설정 한도 변경 · 깔끔 복사(제로폭 제거) · `.md`/`.json` 다운로드 후 `가져오기`로 복원 · 미리보기 사용자 말풍선.
- 콘솔 에러 0건 (`window.__kimoErrors.length === 0`).
- 실시간 카운터: 첫 화면 데모 챕터 **431 / 1,000 UTF-16** (문자 421 · 이모지 10 · 줄 22) — 상태창 1 · 이미지 슬롯 1 · 말풍선 4 · 💬 메신저 1 · 퍼센트 미터 2 렌더 확인.

## 📁 파일
```
micro-tools/kimo-prompt-studio/
├── index.html          # 단일 페이지 앱 (HTML+CSS+JS 인라인)
├── README.md           # 이 문서
├── preview.png            # 데스크톱 검증 스크린샷 (1440×1120)
├── preview-mobile.png     # 모바일 390×844 첫 화면 (에디터·카운터)
└── preview-mobile-chat.png # 모바일 390×844 미리보기 섹션 (상태창·이미지 슬롯·말풍선)
```

## 🗺️ 다음 로드맵 (Pipeline #2 후보)
- 챗플(Chatple) 프리셋 추가, 예시 말투 5쌍 전용 카운터(답변 ≤150자), 키워드북 항목별 카운터.
- 상태창 커스텀 테마(라이트/다크/픽셀) 및 PNG 카드 내보내기.
- 프롬프트 템플릿 라이브러리(무료 3종 → Creator Pro Kit 유료 6종 연결).
