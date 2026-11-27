# 다영 님 건강노트 (health-planner)

검진 수치 · 8체질 · 생활 습관을 한 곳에 모아 기록하고, **핵심 목표 트래커(공복혈당·허리둘레·건망증)** 와 단기(오늘~이번 주)·장기(1~3개월) 플랜을 자동으로 짜 주는 **단일 HTML 건강관리 앱**입니다.

## 2026-11-28 개편 (v3)
- **플랜 탭 맨 위 '핵심 목표 트래커'**: 공복혈당 104 → 95 미만 / 허리 72 → 67cm대 / 건망증·머리 맑게를 눈금·진행 바로 보여 주고, 혈당 습관 4가지는 카드에서 바로 체크.
- **허리둘레 기록**: 아침에 잰 값을 저장하면 2024년 65cm → 2026년 72cm 흐름과 목표까지 남은 cm를 보여 줍니다.
- **이번 주 근력 X/2회**: `+1회 완료(15분)` 버튼 한 번으로 오늘 근력(스쿼트·플랭크·버드독·데드버그)을 기록.
- **오늘 탭 '깜빡 방지 데일리 체크'**: 약·영양제, 물 1.5L(자동), 어젯밤 잠, 깜빡 횟수, 오늘 꼭 기억할 1줄 메모 → 7일 요약.
- 플랜 문구는 교과서식 기본값을 걷어 내고 2024→2026 검진 변화·토양체질·건망증에 맞춘 항목만 남겼습니다. 기존 localStorage 데이터는 `migrate()`가 그대로 이어받습니다.

## 파일

- `index.html` — 앱 본체 (단일 파일, 외부 요청 없음). `downloads/health-planner.html`과 같은 파일입니다.
- `src/` — 빌드 원본 (head·body·js 조각)
- `build.py` — `src/*` → `index.html` + `downloads/health-planner.html` 빌드
- `test1.py` ~ `test5.py`, `shots_final.py` — headless Chromium(Playwright) 검증 스크립트

```bash
python3 build.py        # 빌드
python3 test5.py        # 동작 검증 (chromium/headless-shell 필요)
python3 test_v3.py       # v3 목표 트래커·깜빡 체크 검증
python3 test_sync.py     # 탭 간 체크 동기화·요약 검증
python3 shots_final.py  # 예시 데이터로 스크린샷 생성
```

## 쓰는 법

1. 폰에서 `index.html`(또는 `downloads/health-planner.html`)을 연다.
   - 안드로이드: 파일을 길게 눌러 "Chrome으로 열기", 이후 Chrome `⋮ → 홈 화면에 추가`.
2. 검진·프로필 탭에는 2026-08-27 일반건강검진 결과(키·체중·혈압·공복혈당 104·신장·간 수치)와 토양체질·수피부과의원 이력이 기본값으로 들어 있어요. 검진을 다시 받으면 새 수치로 고치면 됩니다.
3. 오늘 탭에서 물·식단·배변·생리·운동을 버튼으로 기록한다.
4. 플랜 탭 맨 위 핵심 목표 트래커에서 혈당 습관을 체크하고, 단기·장기 플랜을 확인하고, 필요하면 "나리에게 요약 복사"로 붙여넣어 정밀 분석을 받는다.

## 저장

- `localStorage` 키 `health-planner-v1` 에 기기 브라우저 안에서만 저장됩니다. 서버로 나가지 않습니다.
- 기기를 바꿀 때는 기록·설정 → **데이터 내보내기(JSON)** → 새 기기에서 **가져오기**.
- 사진은 720px·JPEG(0.72)로 줄여 저장합니다. 많이 쌓이면 브라우저 저장 공간(약 5MB)이 부족할 수 있어요.

## 배포 (완료)

- 주소: **https://darameee2.github.io/health-planner/** (GitHub Pages, `gh-pages` 브랜치)
- 저장소: https://github.com/darameee2/health-planner (Public)
- `index.html`을 고친 뒤에는 `sh deploy.sh` 한 번이면 `main`·`gh-pages` 두 브랜치에 함께 올라가고 HTTP 200까지 확인합니다.

```bash
cd tmp/health-planner
python3 build.py   # src/* → index.html 로 다시 빌드한 경우
sh deploy.sh       # 커밋·푸시·배포 확인
```

- GitHub Pages API 설정 변경(POST /pages)은 이 GitHub 연결(GitHub App) 권한 밖이라 403입니다. `gh-pages` 브랜치가 Pages 소스로 이미 잡혀 있으므로 브랜치에 푸시하면 자동 배포됩니다.

## 주의

- 배지(정상/주의/관리필요)와 플랜은 참고용 규칙 계산이며 진단이 아닙니다.
- 8체질 정보는 권도원 8체질의학 섭생표 계열 자료를 요약한 참고 내용입니다. 정확한 체질은 한의사 진단이 필요합니다.
