# 말씀극장 — GitHub Pages 업로드용

성경 말씀을 그림·낭독으로 보는 웹앱 두 개를 한 저장소에 올릴 수 있게 묶은 폴더입니다.
인터넷 주소만 있으면 휴대폰·PC 어디서나 열립니다. (설치 필요 없음)

## 폴더 구성

```
holyletter-web/
├── index.html      ← 첫 화면 (어른용 / 어린이용 고르기)
├── adult/          ← 어른용 말씀극장 (index.html + 창세기 1~50장·시편 23편 그림 1,539장 + 낭독 1,540개(배경음 포함) · 출애굽기 1~40장은 bible-theater-exodus, 레위기 1~27장과 민수기 1~25장은 bible-theater-leviticus, 민수기 26~36장과 신명기 1~34장과 여호수아 1~5장은 bible-theater-numbers, 여호수아 6장부터와 사사기 1~21장·룻기 1~2장은 bible-theater-joshua 에서 불러옴)
├── kids/           ← 어린이용 말씀극장 (index.html + 창세기 1~50장·시편 23편 그림 1,539장 + 낭독 1,540개(배경음 포함) · 출애굽기 1~40장은 bible-theater-exodus, 레위기 1~27장과 민수기 1~25장은 bible-theater-leviticus, 민수기 26~36장과 신명기 1~34장과 여호수아 1~5장은 bible-theater-numbers, 여호수아 6장부터와 사사기 1~21장·룻기 1~2장은 bible-theater-joshua 에서 불러옴)
├── .nojekyll       ← GitHub Pages가 파일을 그대로 내보내도록 하는 빈 파일 (지우지 마세요)
└── README.md       ← 이 안내문 (없어도 됩니다)
```

## 올리는 방법 (GitHub 웹 화면에서)

1. github.com 에 로그인 → 오른쪽 위 **+** → **New repository**
2. Repository name 에 `holyletter-web` 처럼 이름을 넣고 **Public** → **Create repository**
3. 새 저장소 화면의 **uploading an existing file** 링크를 누릅니다
   (또는 주소 끝에 `/upload/main` 을 붙여 들어갑니다)
4. 이 zip을 풀고, **`holyletter-web` 폴더 안의 내용물**(index.html, adult, kids, .nojekyll)을
   통째로 끌어다 놓습니다. → 아래 **Commit changes**
   - 폴더째 끌어다 놓으면 주소가 `.../holyletter-web/holyletter-web/` 처럼 한 단계 더 들어가니,
     폴더 **안으로** 들어가서 내용물을 끌어다 놓는 것이 좋습니다.
   - `.nojekyll` 은 숨김 파일이라 파일 탐색기에 안 보일 수 있습니다. 빠져도 동작하지만,
     있으면 GitHub가 파일을 손대지 않고 그대로 내보냅니다.
5. 저장소의 **Settings → Pages** 로 갑니다
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → **Save**
6. 1~2분 뒤 같은 화면 위쪽에 주소가 나옵니다.
   `https://<내아이디>.github.io/<저장소이름>/`
   예: `https://bmhee6005-oss.github.io/bible-theater/`

## 확인할 것

- 첫 화면에서 **어른용으로 열기** / **어린이용으로 열기** 를 눌러 두 앱이 열리는지
- 소리가 나는지 (휴대폰 음량), 그림이 보이는지
- 🔍 **말씀 찾기** 에서 `요 3:16`, `사랑` 을 넣어 결과가 나오는지
- 상단 `[📖 룻기 ▾] [🎬 2장 ▾ 23절]` 에서 장을 고르고, `이어듣기`로 다음 장(룻기 2장 → 시편 23편)이 자동으로 넘어가는지

## 알아두실 점

- 그림·낭독 용량은 이 저장소(창세기 1~50장 + 시편 23편)가 약 666MB, `bible-theater-exodus`
  저장소(출애굽기 1~40장)가 약 627MB, `bible-theater-leviticus` 저장소(레위기 1~27장과 민수기 1~25장)가 약 960MB, `bible-theater-numbers` 저장소(민수기 26~36장·신명기 1~34장·여호수아 1~5장)가 약 872MB, `bible-theater-joshua` 저장소(여호수아 6장부터와 사사기 1~21장·룻기 1~2장)가 약 755MB입니다. GitHub Pages는 저장소마다 1GB까지, 파일 하나는
  100MB까지 괜찮습니다. 그래서 출애굽기는 `bible-theater-exodus` 에, 레위기와 민수기 1~25장은 `bible-theater-leviticus` 에, 민수기 26~36장과 신명기 1~34장과 여호수아 1~5장은 `bible-theater-numbers` 에, 여호수아 6장부터와 사사기 1~21장·룻기 1~2장은 `bible-theater-joshua` 에 따로 담고 있습니다.
- 이제 창세기 1~50장 · 출애굽기 1~40장 · 레위기 1~27장 · 민수기 1~36장 · 신명기 1~34장이 **전권 완결** — 모세오경(창·출·레·민·신) 187장이 모두 완결되었고, 이어서 **여호수아 1~24장**이 모두 완결되었고, **사사기 1~21장**이 모두 완결되었으며, 이제 **룻기 2장**이 이어지고 있습니다.
- 성경 본문(개역한글판 66권 31,101절)이 `index.html` 안에 들어 있어서, 검색은 인터넷 없이도
  되지만 그림·소리는 인터넷에서 받아옵니다.
- `adult/` 와 `kids/` 의 `index.html` 은 미니앱 원본에 저장소 분리용 미디어 경로(`EXODUS_MEDIA`·`LEVITICUS_MEDIA`·`NUMBERS_MEDIA`·`NUMBERS2_MEDIA`·`DEUT_MEDIA`·`JOSH_MEDIA`·`JOSH2_MEDIA`)만 더한 파일입니다.
  앱 모양·동작을 고칠 때는 `holyletter-proto/`, `holyletter-kids/` 원본을 고친 뒤 다시 복사하면 됩니다.
- 성경전서 개역한글판 · 재단법인 대한성서공회 (저작권 만료, 퍼블릭 도메인)
