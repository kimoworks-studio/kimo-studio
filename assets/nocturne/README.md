# assets/nocturne — 〈녹턴〉 가이드라인 화보 이미지

티팟 가이드라인 HTML(`whif-studio/teapot-only/nocturne-taeju/01-intro-tab1~4*.html`, `whif-studio/teapot-only/nocturne-seongmin/01-intro-tab1~4*.html`, `whif-studio/teapot-only/nocturne-hawon/01-intro-tab1~4*.html`, `whif-studio/teapot-only/nocturne-sehyeok/01-intro-tab1~4*.html`)에서 쓰는 이미지 호스팅 폴더다.
GitHub Pages: `https://kimoworks-studio.github.io/kimo-studio/assets/nocturne/`

| 파일 | 용도 | 규격 | 크기 |
|---|---|---|---:|
| `nocturne-taeju-magazine.webp` | 정태주 1탭 상단 움직이는 화보 포스터 (매거진 표지) | 720×720 애니메이션 WebP · 36프레임 × 100ms = 3.6초 무한 루프 | 2,379,972 B (2.38MB) |
| `nocturne-taeju.jpg` | 정태주 1탭 스와이프 카드 · 2탭 풀블리드 CG | 1087×1447 JPEG (progressive, q84) | 193,459 B (189KB) |
| `nocturne-hawon.jpg` | 1탭 스와이프 카드 — 유하원 | 1086×1448 JPEG (progressive, q84) | 190,708 B (186KB) |
| `nocturne-seongmin.jpg` | 1탭 스와이프 카드 — 곽성민 (정태주·곽성민 가이드 공용) | 1086×1448 JPEG (progressive, q84) | 201,771 B (197KB) |
| `nocturne-seongmin-magazine.webp` | 곽성민 1탭 상단 움직이는 화보 포스터 (매거진 표지) | 720×720 애니메이션 WebP · 36프레임 × 100ms = 3.6초 무한 루프 | 2,035,470 B (2.04MB) |
| `nocturne-seongmin-hero.jpg` | 곽성민 2탭 풀블리드 CG (복도 끝의 검은 코트) | 1086×1448 JPEG (progressive, q84) | 166,889 B (163KB) |
| `nocturne-hawon-magazine.webp` | 유하원 1탭 상단 움직이는 화보 포스터 (`Nocturne — ACE OF SPADES` 매거진 표지 모션, 에메랄드/골드 — 로컬 합성, AI 이미지 생성 아님) | 800×800 애니메이션 WebP · 36프레임 × 100ms = 3.6초 무한 루프 | 3,734,964 B (3.73MB) |
| `nocturne-hawon-hero.jpg` | 유하원 2탭 풀블리드 CG (B3 복도의 검은 코트) | 1086×1448 JPEG (progressive, q84) | 190,782 B (186KB) |
| `nocturne-sehyeok-magazine.webp` | 권세혁 1탭 상단 움직이는 화보 포스터 (`Nocturne VOL. 04` 매거진 표지 모션, 아이스 블루 — 로컬 합성, AI 이미지 생성 아님) | 800×800 애니메이션 WebP · 36프레임 × 100ms = 3.6초 무한 루프 | 3,586,960 B (3.59MB) |
| `nocturne-sehyeok.jpg` | 권세혁 1탭 스와이프 TARGET 카드 · 2탭 풀블리드 히어로 · 프로필 이미지 | 1024×1024 JPEG (1:1 크롭, progressive, q90) | 224,758 B (219KB) |

## 원본

- 매거진 모션(정태주): `whif-studio/teapot-only/nocturne-taeju/assets/nocturne-taeju-magazine-motion.webp` (800×800, 3.77MB)
  — 모바일 로딩을 위해 720×720 · q84로 재인코딩(모션·프레임 수·3.6초 루프 유지).
- 매거진 모션(곽성민): `whif-studio/teapot-only/nocturne-seongmin/assets/nocturne-seongmin-magazine-motion.webp` (800×800, 3,085,434 B · 36프레임 × 100ms)
  — 720×720 · q84로 재인코딩(모션·프레임 수·3.6초 루프 유지).
- 정태주: `whif-studio/teapot-only/nocturne-taeju/assets/06-taeju-rain-alley.jpg`
- 유하원 카드: `whif-studio/teapot-only/nocturne-hawon/assets/06-hawon-spade-ace.jpg`
- 유하원 매거진 표지 모션: `whif-studio/teapot-only/nocturne-hawon/assets/18-hawon-magazine-ace.jpg` → `assets/nocturne-hawon-magazine-motion.webp` (800×800, 3,734,964 B · 36프레임 × 100ms · loop 0, 얼굴 왜곡 0px · 등방 줌 1.000→1.005) — `make_magazine_motion.py`로 로컬 합성(표지 + 에메랄드/골드 빛·카드·칩 모션만, 이미지 생성 0). deploy `nocturne-hawon-magazine.webp`는 이 파일과 동일본.
- 유하원 히어로: `whif-studio/teapot-only/nocturne-hawon/assets/04-hawon-b3-corridor.jpg` → `nocturne-hawon-hero.jpg`
- 곽성민 카드: `whif-studio/teapot-only/nocturne-seongmin/assets/01-seongmin-closeup.jpg`
- 곽성민 히어로: `whif-studio/teapot-only/nocturne-seongmin/assets/04-seongmin-corridor-coat.jpg`
- 권세혁 카드(프로필 1:1): `whif-studio/teapot-only/nocturne-sehyeok/assets/01-sehyeok-main.jpg` → 1:1 크롭 1024×1024 `nocturne-sehyeok.jpg` (progressive q90)
- 권세혁 매거진 표지 모션: `whif-studio/teapot-only/nocturne-sehyeok/assets/19-sehyeok-magazine-cover.jpg` (VOL. 01 → **VOL. 04** 교체본) → `assets/nocturne-sehyeok-magazine-motion.webp` (800×800, 3,586,960 B · 36프레임 × 100ms · loop 0, 얼굴 왜곡 0px · 등방 줌 1.000→1.005) — `make_magazine_motion.py`로 로컬 합성(표지 + 아이스 블루 빛·입자·스파클 모션만, 이미지 생성 0). deploy `nocturne-sehyeok-magazine.webp`는 이 파일과 동일본(HTML 참조 파일명 일치).

`TEAPOT ONLY` — 위프·크랙·버블챗 등 타 플랫폼 공개용 아님. `kimo-studio` 호스팅은 티팟 가이드라인 HTML 전용.
