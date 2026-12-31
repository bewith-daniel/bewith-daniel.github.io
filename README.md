# 서강 소설집 — 공개 웹사이트 패키지

작가 **서강 · Daniel N. Park**의 소설과 산문을 한 곳에 모은 무료 정적 웹사이트입니다.
서버·데이터베이스·빌드 과정 없이 폴더를 그대로 올리면 바로 동작합니다.

## 폴더 구성

```
index.html              서재·표지·본문 리더 (CSS·첫 화면 데이터 포함)
jesus-toc.js            『예수에 관하여』 차례·상하권 메타
jesus-p01.js ~ p10.js   『예수에 관하여』 1~10부 본문 (열 때만 불러옴)
jesus-app.js            『예수에 관하여』 부록·판권면
munteok1-ref.js         『문턱을 넘기 전에』 레퍼런스(미주·해설)
munteok2-ref.js         『문턱을 넘어서』 레퍼런스(미주·해설)
chodanpyeon50-meta.js   『여러 결의 이야기들』 카드·차례 메타
chodanpyeon50.js        『여러 결의 이야기들』 본문 50편
uisim-meta.js           『의심의 도시』 카드·차례 메타
uisim.js                『의심의 도시』 본문 6화 28장
cheondeung-meta.js      『천등을 날리다』 카드·차례 메타
cheondeung.js           『천등을 날리다』 본문 14장
namestamp-meta.js       『이름을 찍다』 카드·차례 메타
namestamp.js            『이름을 찍다』 본문 4부 16장 + 권말 등장인물 54명 부록
geuraeseo-meta.js      『그래서 정말 그런가』 3부작 카드·차례 메타
geuraeseo.js           『그래서 정말 그런가』 3부작 본문 세 부 40편
baram-meta.js           『바람은 아무것도 몰랐다』 카드·차례 메타
baram.js                『바람은 아무것도 몰랐다』 본문 7부 23장+프롤로그·삽화·에필로그
covers/                 작품별 표지 이미지 (680×1020 WebP·JPEG, 이미지 안에 글자 없음)
sori-en.js              『소리』 영문판 The Sound 본문 3장 83문단 (KO | EN에서 EN을 누를 때만 불러옴)
favicon.svg             파비콘 (index.html에는 인라인 SVG도 함께 들어 있음)
apple-touch-icon.png    홈 화면 아이콘
og-cover.png            공유 미리보기 이미지 (1200×630)
robots.txt              검색 로봇 안내
sitemap.xml             사이트맵
404.html                없는 주소로 들어왔을 때 보여 줄 안내 페이지
.nojekyll               GitHub Pages에서 파일을 그대로 서비스하기 위한 빈 파일
```

## 수록 작품 (14권)

| 구분 | 작품 |
|---|---|
| 산문 | 『예수에 관하여』 상권(프롤로그·1~5부 47편) · 하권(6~10부 48편·부록) |
| 장편 | 『문턱을 넘기 전에』(레퍼런스 포함) · 『문턱을 넘어서』(레퍼런스 포함) · 『의심의 도시』(6화 27장+프롤로그) · 『천등을 날리다』(4부 12장+프롤로그·에필로그) · 『이름을 찍다』(1~4부 16장 + 등장인물 54명 부록) · 『그래서 정말 그런가』 3부작(세 부 40편 · 특별장 4편 · 에피소드 5편) · 『바람은 아무것도 몰랐다』(2027 개정 초판 · 프롤로그·1~7부 23장·삽화·에필로그 ①②) |
| 중편 | 『고요한 만남』(31장) |
| 단편 | 『소리』(3장 · 영문판 The Sound 3장 83문단) · 『바닥을 닦는 사람』(3장) |
| 에세이 | 〈예수가 쓰지 않은 것 — 모래 위에 쓴 한 줄만 남긴 사람〉(5장·주석 6개) |
| 초단편집 | 『여러 결의 이야기들 — 초단편 50선』(8부 50편) |

## 독자 기능

- 종이·세피아·밤 세 가지 테마, 글자 크기 3단계 (브라우저에 저장)
- 작품별 읽던 자리 자동 저장과 서재의 ‘이어 읽기’
- 차례 시트, 이전·다음 장, 읽기 진행률
- 작품 분류 필터: 전체 · 장편 · 중편·단편 · 산문·에세이 · 초단편
- 본문 각주·미주(『예수에 관하여』), 레퍼런스 탭(『문턱을 넘기 전에』·『문턱을 넘어서』)
- 『소리』 KO | EN 전환: 표지·리더 상단에서 한국어 원문과 영문판 The Sound(Daniel N. Park)를 오가며 읽기. 읽던 자리는 언어별로 따로 저장
- 『이름을 찍다』: 1~4부 부 간지 4장과 16장, 권말 등장인물 54명 부록. 차례에서 부 간지와 장으로 바로 이동
- 『그래서 정말 그런가』 3부작: 세 부 40편(등장인물·프롤로그·특별장 4편·에피소드 5편·에필로그 대신·작가의 말). 부별 차례와 이어 읽기
- 『바람은 아무것도 몰랐다』: 2027년 1월 개정 초판. 프롤로그·1~7부 23장(삽화 포함)·에필로그 ①②, 모두 26차례 항목과 이어 읽기
- 모바일·데스크톱 반응형, 키보드 이동(건너뛰기 링크·포커스 표시), 색 대비 보정

저장 기능은 독자 각자의 브라우저(`localStorage`)에만 들어가며 서버로 전송되지 않습니다.

## 배포 방법

### GitHub Pages

1. GitHub에 새 저장소를 만듭니다. (예: 저장소 이름 `seogang`)
2. 이 폴더 안의 파일을 저장소의 **루트**에 그대로 올립니다. (`.nojekyll` 포함)
3. 저장소 **Settings → Pages → Build and deployment → Source**에서 `Deploy from a branch`, 가지 `main`, 폴더 `/(root)`를 고릅니다.
4. 잠시 뒤 `https://bewith-daniel.github.io/`에서 열립니다.
   - 저장소 이름을 `내아이디.github.io`로 만들면 주소는 `https://내아이디.github.io/`가 됩니다.

### Cloudflare Pages

1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages → Upload assets**에서 이 폴더를 통째로 올리거나,
2. Git 저장소와 연결해 **Framework preset: None**, **Build command: (비움)**, **Build output directory: `/`**로 설정합니다.

### 공개 주소

이 패키지는 GitHub Pages 주소 `https://bewith-daniel.github.io/`에 맞춰 설정되어 있습니다.
- `robots.txt`·`sitemap.xml`의 사이트 주소: `https://bewith-daniel.github.io/`
- `index.html` `<head>`의 `og:url`·`og:image`·`twitter:image`·`link rel="canonical"`: 같은 주소 기준

다른 주소로 옮기면 위 세 파일의 주소만 바꾸면 됩니다.

## 참고

- 외부 글꼴은 Google Fonts(Hahmlet, Noto Serif KR, Noto Sans KR)와 jsDelivr의 Pretendard를 씁니다. 연결되지 않아도 시스템 글꼴로 같은 내용이 읽힙니다.
- 모든 글의 저작권은 작가 서강 · Daniel N. Park에게 있습니다.
