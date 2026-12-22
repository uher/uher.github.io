# 📸 My Photo Booth — 나만의 포토부스

인스타그램 릴스 `been a year` 크리스마스 포토부스에서 출발한 **커스터마이징 가능한 1페이지 포토부스 웹앱**입니다.
네 컷을 찍거나 사진을 올리고, 테마·컬러·필터·문구·스티커를 내 마음대로 꾸민 뒤 **인스타 스토리(9:16) · 인스타 피드(4:5) · 클래식 네컷 스트립 · 카톡 정사각(1:1)** 크기의 고해상도 PNG로 저장하거나 공유 링크를 보낼 수 있습니다.

설치, 빌드, 외부 CDN, 유료 API, 서버 업로드가 전혀 없습니다. (하단 방문자 수 배지를 위한 무료 Abacus 카운터 API 호출만 예외) **사진과 카메라 영상은 100% 브라우저 안(Canvas)에서만 처리**되고 서버로 전송되지 않습니다.

---

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 전체. HTML·CSS·JS·SVG 아이콘·파비콘이 한 파일에 들어 있어 오프라인에서도 동작합니다. |
| `og-image.png` | 카카오톡·인스타 DM 등 링크 공유 시 보이는 오픈그래프 썸네일 (`1200×630`) |
| `README.md` | 이 설명서 |
| `.nojekyll` | GitHub Pages가 Jekyll 빌드를 건너뛰게 하는 빈 파일 |
| `../my-photobooth-web.zip` | 위 파일들을 루트에 담은 배포용 압축 패키지 |

---

## GitHub Pages 배포 — 주소 `https://uher.github.io/my-photobooth/`

- 부스 주소(배포 후): <https://uher.github.io/my-photobooth/>
- 저장소(예정): <https://github.com/uher/my-photobooth> (branch `main`, 루트 `/`)
- 링크 미리보기 이미지: <https://uher.github.io/my-photobooth/og-image.png>

`index.html`의 OG·트위터 메타 주소는 이 GitHub Pages 주소를 기준으로 들어가 있습니다.
새 공개 저장소 `uher/my-photobooth`에 이 폴더(`index.html`, `og-image.png`, `README.md`, `.nojekyll`)를 push하고
저장소 **Settings → Pages → Build and deployment: Deploy from a branch / `main` / `(root)`** 를 켜면
1~2분 안에 `https://uher.github.io/my-photobooth/` 에서 열립니다.

---

## 다른 호스팅에 올리기 (선택)

### Cloudflare Pages (무료 정적 호스팅)

1. <https://dash.cloudflare.com> 로그인 → **Workers & Pages** → **Create** → **Pages** → **Upload assets** (Direct Upload)를 엽니다.
2. 프로젝트 이름을 **`my-photobooth`** 로 정합니다.
3. `my-photobooth` 폴더를 통째로 드래그하거나, `my-photobooth-web.zip` 파일을 업로드한 뒤 **Deploy**를 누릅니다.
   - 프레임워크 프리셋: **None**, 빌드 명령: **비움**, 출력 디렉터리: **루트(`/`)** — 별도 설정이 필요 없습니다.
4. `https://my-photobooth.pages.dev` 로 접속하면 바로 사용할 수 있습니다.

> **Netlify Drop**(폴더 드래그), **Vercel**(Static), **Cloudflare Workers Static Assets** 등도 동일합니다.

### 배포 주소 바꾼 뒤 OG 주소 맞추기

링크 미리보기는 배포된 실제 주소가 필요합니다. 다른 주소로 배포했다면 `index.html`의 `<head>`에서 아래 세 곳을 실제 주소로 바꿔 다시 배포하세요. (현재는 GitHub Pages 목표 주소가 들어가 있습니다.)

```html
<meta property="og:url" content="https://uher.github.io/my-photobooth/">
<meta property="og:image" content="https://uher.github.io/my-photobooth/og-image.png">
<meta name="twitter:image" content="https://uher.github.io/my-photobooth/og-image.png">
```

- 예: `https://내-주소/og-image.png`
- 카카오톡이 예전 썸네일을 캐시하고 있으면 [Kakao Developers – Open Graph 디버거](https://developers.kakao.com/tool/debugger/sharing)에서 새 URL로 다시 조회하거나 주소 뒤에 `?v=2`를 붙여 확인해 보세요.
- `og-image.png` 파일명과 경로는 그대로 두면 됩니다. 다른 이미지로 바꾸고 싶다면 같은 파일명의 `1200×630` PNG로 교체하세요.

---

## 방문자 카운터 · 유입 분석

### 1) 누적 방문 · 저장 수 배지 (기본 내장)

부스 하단에 **"👀 누적 방문 N명 · ↓ 저장 M장"** 배지가 작게 표시됩니다.

- **API**: [Abacus](https://abacus.jasoncameron.dev) — 무료, API 키 없음, CORS(`Access-Control-Allow-Origin: *`) 허용.
  - 방문: `https://abacus.jasoncameron.dev/hit/uher-my-photobooth/visits` (증가) / `…/get/…` (조회)
  - 저장: `https://abacus.jasoncameron.dev/hit/uher-my-photobooth/downloads` / `…/get/…`
  - 제한: IP당 10초에 30회. 카운터는 이름을 알아야 접근되는 비공개 목록(unlisted)입니다.
- **방문 집계 방식**: 페이지를 열었을 때 `sessionStorage`(`my-photobooth-visit-counted-v1`)에 기록이 없으면 `hit`으로 +1, 이미 기록이 있으면(새로고침·같은 세션에서 재방문) `get`으로 현재 값만 읽습니다. → 한 브라우저 세션당 1회만 증가.
- **저장 집계 방식**: PNG 저장 버튼 또는 OS 공유 시트로 공유할 때마다 `downloads`가 +1.
- **실패 시**: API가 막히거나 오류가 나면 배지는 표시되지 않고, 포토부스 기능에는 아무 영향이 없습니다. (조용히 숨김)
- **초기화/이름 변경**: 다른 카운터를 쓰려면 `index.html`의 `COUNTER_NS`(현재 `uher-my-photobooth`)를 바꾸면 됩니다. 0부터 다시 시작하려면 새 namespace를 만들면 됩니다.
- **현재 값 확인**: 브라우저에서 `https://abacus.jasoncameron.dev/get/uher-my-photobooth/visits` / `…/downloads` 를 열어 보면 `{"value": N}`이 보입니다.

### 2) 유입경로(인스타·카톡) · 기기 분석 — GoatCounter (원할 때 1줄)

방문자가 어디서 왔는지(인스타그램·카카오톡·검색)와 모바일/데스크톱 비중을 보고 싶어지면:

1. <https://www.goatcounter.com> 에서 무료 계정을 만들고 사이트 코드(예: `myphotobooth`)를 받습니다. (쿠키 없음, 개인정보 친화적)
2. `index.html`의 `<head>` 끝부분에 주석으로 넣어 둔 한 줄의 주석을 풀고 `YOURCODE`를 내 코드로 바꿉니다.

```html
<script data-goatcounter="https://YOURCODE.goatcounter.com/count" async src="https://gc.zgo.at/count.js"></script>
```

3. 다시 배포하면 GoatCounter 대시보드에서 유입경로·국가·기기·페이지별 방문을 볼 수 있습니다. (사진·개인정보는 전송되지 않습니다.)

---

## 로컬에서 확인하기

```bash
cd exports/my-photobooth
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

- **카메라는 HTTPS 또는 `localhost`에서만 열립니다.** `index.html`을 파일 탐색기에서 더블클릭(`file://`)해도 업로드·꾸미기·저장은 되지만, 카메라 권한이 막힐 수 있으니 위처럼 로컬 서버로 확인하는 것을 권장합니다.
- 바로 예시 사진으로 둘러보기: `http://localhost:8000/?demo=1`
- 모바일 실기기 테스트: Cloudflare Pages에 배포한 **HTTPS 주소**를 아이폰/안드로이드 브라우저(Safari/Chrome)로 열어 카메라 권한을 허용합니다. 카카오톡·인스타 인앱 브라우저는 카메라 권한을 제한하는 경우가 있어, 촬영은 외부 브라우저로 여는 것을 추천합니다.

---

## 핵심 기능

### 1. 촬영 & 사진
- **실시간 카메라**: `getUserMedia({ facingMode: 'user' })`, **전·후면 전환**, **거울 모드**, **소리 ON/OFF**.
- **3·2·1 카운트다운 → 셔터 플래시 → Web Audio 찰칵 효과음** 뒤 컷 저장.
- **네 컷 한 번에 촬영**, 또는 빈 컷만 채우기. 촬영 중 버튼을 누르면 **중지**.
- 카메라 권한 거부·카메라 없음·미지원 브라우저에서도 안내 메시지와 함께 **사진 업로드 폴백**이 그대로 남습니다.
- **사진 업로드**(여러 장 선택, JPG/PNG/WebP 등) — 큰 이미지는 자동으로 최대 1400px로 축소.
- **개별 컷 관리**: 컷을 탭해 선택 → `다시 찍기` / `사진 교체` / `비우기`.
- **순서 바꾸기**: 모바일·데스크톱 모두 **컷을 탭한 뒤 다른 컷을 탭**하면 서로 자리가 바뀝니다. 데스크톱에서는 **드래그 앤 드롭**도 지원합니다.
- `예시 채우기`: 예시 일러스트 4컷으로 먼저 분위기를 볼 수 있습니다. (빈 컷만 채우며, 내 사진으로 언제든 교체 가능)

### 2. 나만의 포토부스 꾸미기 (실시간 반영 · 자동 저장)
- **부스 타이틀 / 부제목 / 날짜 / 서명 / 태그** 자유 입력. 날짜는 `오늘로` 버튼으로 오늘 날짜(`YYYY.MM.DD`)를 바로 넣을 수 있습니다.
- **테마 프리셋 8종 (2026 XMAS 한정 3종 포함)**
  1. 🎄 **홀리데이 레드 니트** *(2026 XMAS 한정)* — 버건디·레드 니트 패턴 배경 + 크림 프레임 + 골드 포인트
  2. ✨ **스노우 화이트 골드** *(2026 XMAS 한정)* — 화이트·샴페인 골드 눈송이 감성 + 깔끔한 미니멀 프레임
  3. 🌲 **윈터 포레스트** *(2026 XMAS 한정)* — 딥 그린 + 레드 리본 포인트 + `2026 XMAS` 타이포 티커
  4. 🎄 **홀리데이 니트** — 빨간 니트 패턴 + 크림 폴라로이드 (기본값)
  5. 🖤 **모노 필름** — 다크 그라파이트 + 클래식 흑백 네컷
  6. 🤍 **미니멀 크림** — 아이보리 페이퍼 + 따뜻한 감성
  7. 🎀 **핑크 스튜디오** — 파스텔 블러시 + 하트/리본
  8. 🌙 **미드나잇 블루** — 겨울 밤하늘 + 달/스타 포인트
- **XMAS 원클릭 문구·스티커 프리셋 (칩 3종)**: `Merry Christmas 2026` · `Been a year with you` · `12.24~25` — 칩 하나로 테마·타이틀·부제목·날짜·서명·태그·포즈·스티커가 한 번에 바뀝니다. 주소도 `?theme=xmas-red` · `?theme=xmas-gold` · `?theme=xmas-green` 로 자동으로 맞춰집니다.
- **커스텀 컬러 피커**: 배경색 · 프레임색 · 포인트 글자색을 직접 조절.
- **필터 5종**: 오리지널 / 클래식 흑백 / 빈티지 필름 / 쿨 윈터 / 소프트 글로우 + **필름 그레인** ON/OFF.
- **포즈 가이드 & 컷별 캡션**: 기본 문구(`been a year`, `not surprised`, `cheek to cheek`, `make a wish`)를 자유롭게 수정하고 각각 표시/숨김.
- **스티커 · 스탬프**: `🎄 ✨ 🎀 ❄️ ❤️ 2026`을 골라 네 컷 위에 데코로 배치. 다시 누르면 빠집니다.
- 모든 설정은 `localStorage`(`my-photobooth-config-v1`)에 자동 저장되어 다음 방문에도 유지됩니다. (사진은 저장하지 않음)
- `기본값으로` 버튼으로 설정만 초기화하고, 사진 네 컷은 유지합니다.

### 3. SNS · 카톡 최적화 출력 사이즈

| 포맷 | 비율 | 해상도 | 레이아웃 |
|---|---|---|---|
| 인스타 스토리 ⭐추천 | 9:16 | **1080×1920** | 풀스토리 카드 · 2×2 폴라로이드 · 타이틀/서명/태그 |
| 인스타 피드 | 4:5 | **1080×1350** | 포스트카드 · 2×2 그리드 엽서형 |
| 클래식 네컷 스트립 | 1:3 | **600×1800** | 세로 4컷 포토부스 인화 스트립 |
| 카톡 정사각 | 1:1 | **1080×1080** | 2×2 스퀘어 · 프사/공유용 |

- **출력 사이즈 카드**: 비율 아이콘·배지·`추천` 표시가 있는 2×2 카드로 더 크고 눈에 띄게 정리했고, 고른 포맷의 용도를 카드 아래 안내 문구(`#formatHint`)로 바로 알려 줍니다. 인스타 스토리(9:16)가 기본값·추천입니다.
- **PNG 저장**: 현재 선택한 포맷의 해상도 그대로 저장합니다.
- **공유하기**: `navigator.share({ files })`를 지원하는 기기(아이폰 Safari, 모바일 Chrome, 안드로이드)에서는 OS 공유 시트로 사진을 바로 공유합니다. 지원하지 않는 데스크톱 브라우저에서는 PNG 저장으로 자동 폴백합니다.
- **내 부스 링크 복사**: 내가 꾸민 타이틀·테마·컬러·필터·포즈 문구·스티커·출력 포맷 중 **기본값과 다른 항목만** 읽기 쉬운 쿼리 파라미터로 담습니다(예: `?title=…&theme=mono&filter=bw`). 받는 사람이 열면 **내 부스 스타일 그대로** 열리고, 주소를 직접 고쳐도 됩니다. (**사진은 링크에 포함되지 않습니다.** 예전 `?config=` 압축 링크도 계속 열립니다.)
- **주소창 자동 연동**: 설정이 바뀌면 주소창의 쿼리도 지금 설정과 같은 읽기 쉬운 파라미터로 자동으로 맞춰집니다. 주소를 그대로 복사해 보내도 같은 부스가 열립니다.
- **카톡·인스타 DM 공유 썸네일 안내**: 저장 & 공유 섹션에 `og-image.png`(1200×630) 미리보기 카드를 넣어, 링크를 보냈을 때 **어떤 썸네일과 제목**(`been a year · 나만의 포토부스`)으로 미리보기가 뜨고, 링크를 누르면 **내가 꾸민 테마·문구 주소 그대로** 열린다는 점을 안내합니다. (링크 미리보기 제목·썸네일은 정적 메타라 테마와 무관하게 같고, 테마는 링크를 연 화면에서 적용됩니다.) 카톡이 옛 썸네일을 캐시하면 조금 늦게 바뀔 수 있습니다.

### 4. 모바일 · 데스크톱 반응형
- **데스크톱**: 좌측 카메라 + 결과 미리보기 / 우측 커스터마이징 패널 2컬럼.
- **모바일(≤1120px)**: 하단 고정 독(`촬영 · 꾸미기 · 저장`)과 **바텀 시트**로 꾸미기/저장에 한 손으로 접근. `env(safe-area-inset-bottom)` 대응으로 아이폰 홈 인디케이터를 피합니다.
- 하단 독의 `꾸미기`는 꾸미기 시트를 열고, `저장`은 저장·공유 섹션으로 바로 이동합니다.

---

## 커스터마이징 구조 (코드를 조금 만질 때)

`index.html` 안에서 아래 이름을 검색하면 됩니다.

| 찾을 이름 | 바꿀 수 있는 것 |
|---|---|
| `function getDefaultConfig()` | 첫 화면 기본 타이틀·부제목·서명·태그·포즈·스티커·테마·출력 포맷 |
| `const THEMES` | 테마 8종(XMAS 한정 3종 포함)의 배경/프레임/포인트 색, 배경 위 글자색, 타이틀 폰트·굵기·기울임 |
| `const XMAS_PRESETS` | XMAS 원클릭 칩 3종(테마 + 타이틀·부제목·날짜·서명·태그·포즈·스티커 묶음) |
| `const THEME_ALIASES` | 주소 테마 별칭(`xmas`, `gold`, `forest` …) → 정식 테마 키 |
| `const FILTERS` | 필터 5종의 Canvas·CSS 필터 문자열 |
| `const FORMATS` | 출력 포맷의 이름·해상도(`w`, `h`)·파일명 태그·안내 문구(`hint`) |
| `const STAMPS` | 고를 수 있는 이모지·텍스트 스탬프 목록 |
| `drawPatternRaw(...)` | 테마별 배경 패턴 분기(니트·필름·페이퍼·하트·별 공통 + XMAS 3종은 `drawXmasRedPattern` / `drawXmasGoldPattern` / `drawXmasGreenPattern`) |
| `drawSnowflake / drawRibbonBow / drawPineTree / drawRibbonTicker` | XMAS 테마용 눈송이·리본 매듭·소나무 실루엣·`2026 XMAS` 타이포 리본 밴드 |
| `renderStory / renderFeed / renderStrip / renderSquare` | 각 출력 포맷의 레이아웃, 카드 위치, 글자 크기, 스티커 앵커 |
| `encodeShareConfig / decodeShareConfig` | 예전 공유 링크 `?config=` 압축 형식 (읽기 호환 유지) |
| `applyReadableParams / buildShareUrl` | 읽기 쉬운 개별 쿼리 파라미터(`?title=…&theme=mono`) 해석·생성 |

- **기본 부스 이름 바꾸기**: `getDefaultConfig()`의 `boothTitle`, `boothSubtitle`, `signature`, `tags`를 수정하면 새 방문자/초기화 시 그 값이 기본이 됩니다.
- **영구 테마 색 바꾸기**: `THEMES`의 색을 바꾸면 테마 선택 시 그 색으로 시작합니다.
- **이미 배포한 뒤 OG 썸네일 교체**: `og-image.png`를 같은 이름의 `1200×630` PNG로 바꿔 다시 배포합니다.
- **추가 폰트**: 외부 CDN을 쓰지 않는 구조를 유지하려면 폰트 파일을 함께 배포하고 `@font-face`로 등록해야 합니다. (기본은 시스템 한글 폰트 스택 사용)
- **설정 초기화**: 브라우저 개발자 도구에서 `localStorage.removeItem('my-photobooth-config-v1')` 하거나 화면의 `기본값으로` 버튼을 누릅니다.

### URL 파라미터

`내 부스 링크 복사` 버튼은 지금 설정 중 **기본값과 다른 항목만** 담아 사람이 읽고 고칠 수 있는 주소를 복사합니다. 주소를 직접 고쳐 새로고침해도 그대로 반영됩니다.

예: `?title=크리스마스%20부스&sub=2026.12.25%20우리%20둘&theme=mono&filter=bw&c1=메리%20크리스마스`

| 파라미터 | 별칭 | 값 | 설명 |
|---|---|---|---|
| `title` | `name` | 텍스트(최대 40자) | 부스 타이틀 |
| `sub` | `subtitle` | 텍스트(최대 72자) | 부제목 |
| `date` | | 텍스트 또는 `today` | 날짜 문구 (`today`면 오늘 날짜 `YYYY.MM.DD`) |
| `sig` | `signature` | 텍스트 | 하단 서명 |
| `tag` | `tags` | 텍스트 | 태그 |
| `theme` | | `xmas-red` · `xmas-gold` · `xmas-green` · `holiday` · `mono` · `cream` · `pink` · `midnight` (별칭 `xmas`, `gold`, `forest` …) | 테마 (해당 테마 색으로 시작). **XMAS 테마만 지정하면 짝 프리셋(문구·스티커)까지 자동 적용!** |
| `preset` | | `merry` · `beenayear` · `eve` (또는 `xmas-red` 같은 테마 키), `none` | XMAS 프리셋 적용. `none`은 테마 색만 바꾸고 문구는 그대로 |
| `filter` | | `original` · `bw` · `vintage` · `cool` · `glow` (`mono`/`soft`도 허용) | 필터 (`bw`=클래식 흑백, `glow`=소프트 글로우) |
| `format` | | `story` · `feed` · `strip` · `square` | 출력 포맷 |
| `bg`, `frame`, `accent` | | 3자리 또는 6자리 hex (`8f1d21` 또는 `%238f1d21`) | 테마 색 덮어쓰기 |
| `c1`~`c4` | | 텍스트(최대 24자) | 컷별 캡션/포즈 문구 |
| `grain` | | `1`/`0`/`true`/`false` | 필름 그레인 |
| `pose` | | `1`/`0`/`true`/`false` | 포즈 가이드 표시 |
| `cap` | | `1`/`0`/`true`/`false` | 컷별 캡션 표시 |
| `stickers` | | 쉼표 구분 키 또는 이모지 (`tree,sparkle` / `🎄,✨` / `2026`) | 꽂을 스티커 목록 (빈 값이면 없음) |
| `config` | | Base64URL | 예전 방식의 압축 공유 설정. 계속 지원 (둘 다 있으면 개별 파라미터가 덮어씀) |
| `demo` | | `1` | 예시 사진 4컷 자동 채움 |

- 개별 파라미터가 하나라도 있으면 **기본값(+`?config=`가 있으면 그 값)을 바탕으로** 덮어씁니다. 즉 주소만 보면 결과가 결정됩니다. (이때 그 사람의 기존 `localStorage` 설정은 쓰지 않음)
- **XMAS 자동 연동**: `?theme=xmas-red` · `?theme=xmas-gold` · `?theme=xmas-green` 만 지정하면(문구·스티커 파라미터가 없을 때) 그 테마의 짝 프리셋이 통째로 들어옵니다 — 예: `?theme=xmas-red` = `Merry Christmas 2026` 프리셋 + 테마. 문구를 직접 지정하면(`?theme=xmas-gold&title=…`) 직접 지정한 값이 이깁니다. 테마 버튼만 눌러 색만 바꾼 상태를 링크로 담을 때는 `preset=none`이 함께 붙습니다.
- **프리셋 그대로면 짧은 링크**: XMAS 프리셋과 똑같은 설정일 때는 `?theme=xmas-red` 하나만 있는 짧은 주소가 만들어지고·주소창에도 그대로 들어갑니다.
- `?config=` 링크를 열면 예전처럼 `config` 파라미터만 주소창에서 정리되고, 개별 파라미터는 주소창에 그대로 남아 편집할 수 있습니다.
- 모르는 값(없는 테마·잘못된 색)은 조용히 무시되고 해당 항목은 기본값을 유지합니다.

**예시**
- `?theme=xmas-red&demo=1` — 홀리데이 레드 니트 + `Merry Christmas 2026` 프리셋 + 예시 사진
- `?theme=xmas-gold&format=square` — 화이트 골드 + `Been a year with you` + 카톡 정사각
- `?theme=xmas-green&filter=cool` — 윈터 포레스트 + `12.24~25` + 쿨 윈터 필터
- `?theme=xmas-red&preset=none` — 레드 니트 색만, 문구는 기본값 유지

---

## 개인정보 · 보안

- **사진과 카메라 영상은 서버로 전송되지 않습니다.** 외부 CDN·폰트 요청·분석 스크립트는 없습니다.
- 유일한 외부 요청은 하단 방문자 배지를 위한 **Abacus 카운터 API 호출**(방문 1회 + 현재값 조회, 저장 시 +1)입니다. 어떤 사진·개인정보도 보내지 않으며, 실패하면 배지만 조용히 사라집니다.
- 결과 PNG는 `Canvas.toBlob()`으로 브라우저 안에서만 만들고, 사용자의 기기 다운로드 폴더 또는 OS 공유 시트로만 나갑니다.
- 공유 링크에는 **디자인 설정(텍스트·색·테마·필터·포즈·스티커·포맷)만** 담깁니다(읽기 쉬운 쿼리 파라미터, 예전 `?config=`는 Base64URL). 사진 데이터는 절대 들어가지 않습니다.
- `localStorage`에는 디자인 설정만 저장하며, 업로드/촬영한 사진은 저장하지 않습니다. 새로고침하면 사진은 비워집니다.
- 카메라는 **HTTPS 또는 localhost**에서만 열립니다. Cloudflare Pages는 기본 HTTPS를 제공합니다.
- 카메라 권한을 거부하거나 기기에 카메라가 없어도 사진 업로드·꾸미기·저장은 모두 정상 동작합니다.

---

## 브라우저 지원 및 알려진 제한

- **지원**: 최신 Chrome, Edge, Firefox, iOS Safari 16+, Android Chrome.
- **실제 카메라 동작**은 기기의 카메라 권한 설정과 인앱 브라우저 정책에 따라 달라집니다. 카카오톡/인스타 앱 안에서 열면 카메라가 제한될 수 있어, Safari/Chrome 등 외부 브라우저로 여는 것을 권장합니다.
- **Web Share 파일 공유**는 주로 모바일(iOS Safari, Android Chrome)에서 동작합니다. 데스크톱은 PNG 저장으로 폴백합니다.
- **업로드 이미지**: 브라우저가 디코딩할 수 있는 이미지(JPG/PNG/WebP 등)를 권장합니다. HEIC 등은 브라우저 지원 여부에 따라 불러오지 못할 수 있습니다.
- **고해상도 저장**: 최대 `1080×1920` PNG 생성 시 기기에 따라 1~2초 정도 걸릴 수 있습니다.
- **구형 브라우저**에서는 Canvas `ctx.filter`가 지원되지 않아 필터가 일부 사진에만 적용되지 않을 수 있습니다. 레이아웃과 저장은 계속 동작합니다.
- **OG 썸네일 갱신**: 카카오톡/인스타 등은 링크 미리보기를 캐시하므로 도메인·이미지 변경 후 반영까지 시간이 걸릴 수 있습니다. 디버거로 재조회해 보세요.

---

## 이 패키지 제작 시 검증한 것

- JavaScript 구문 검사(esprima) 통과.
- 로컬 정적 서버 + Playwright 헤드리스 Chromium 자동 검사 **146개 항목 모두 통과**, 콘솔/페이지 에러 0:
  - 기본 로드, 메타 태그, 8개 테마(5개 기존 + XMAS 3종)·필터 5종·출력 포맷 4종 전환 및 캔버스 리사이즈
  - XMAS 테마 3종 × 출력 포맷 4종 전부 렌더 오류 없음, 세 테마 배경 픽셀이 서로 다른지 확인
  - XMAS 칩 3종 클릭 → 테마·타이틀·부제목·날짜·서명·태그·포즈·스티커 일괄 적용, 칩·테마 버튼 활성 표시
  - `?theme=xmas-red` / `xmas-gold` / `xmas-green` 자동 프리셋 연동, 문구 파라미터가 있으면 그 값이 우선, `preset=none` 테마만 적용, 별칭(`gold`, `forest`), `?preset=eve&format=square`
  - 주소창 자동 연동(칩 → `?theme=xmas-…`, 편집 후 재로드 시 편집값 유지), 예전 `?config=` 링크 복원, 읽기 쉬운 공유 링크 복원
  - 출력 사이즈 카드 4종·`추천` 배지·`#formatHint`/`#exportHint` 안내, 카톡 공유 썸네일 안내 카드(`og-image.png` 1200×630 로드)
  - 타이틀·부제목·날짜·서명·태그·포즈·컬러 피커·토글·스티커 실시간 반영, `localStorage` 재방문 유지, 링크 복사 클립보드
  - 가짜 웹캠(fake device)으로 카메라 연결 → 4컷 카운트다운 촬영 → 개별 삭제/다시 찍기 → 전·후면 전환 → 끄기
  - 카메라 권한 거부 시 안내·업로드 폴백, 다중 파일 업로드·선택 컷 교체·탭-탭 순서 변경
  - PNG 다운로드(1080×1350, 100KB+), Web Share 미지원 시 저장 폴백, Abacus 카운터 호출(방문 hit/get·저장 hit)
  - 모바일 390×844: 가로 오버플로 없음, 하단 독·바텀 시트·4열 테마 그리드(8종)·XMAS 칩 3종 표시
- **Abacus 같은 외부 카운터는 QA에서 고정 응답으로 가로채** 결정적으로 검증합니다(실서비스 호출을 줄이고 429 같은 외부 상태에 테스트가 흔들리지 않게).
- **실제 아이폰/안드로이드 카메라, OS 공유 시트, 카카오톡 인앱 브라우저 동작은 배포 후 실기기에서 한 번 확인**해 주세요. (헤드리스 테스트는 가짜 웹캠으로 `getUserMedia` 경로만 검증했습니다.)
