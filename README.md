# 트리키 요트: 악마의 주사위 — 공식 사이트

Studio 10&6의 주사위 로그라이트 **트리키 요트(Tricky Yacht)** 소개 사이트입니다.

- 사이트: https://jungys24.github.io/playtrickyyacht/
- 무료 데모: https://store.onstove.com/ko/games/104888

## 페이지
- `index.html` — 홈(첫 화면 → 소개 → 특징 → 한 판의 흐름 → 로드맵 → FAQ → 데모 버튼)
- `howtoplay.html` — 조작 방법(4단계 조작, 화면 구성 14곳, 주사위 효과)
- `characters.html` — 플레이어블 캐릭터 5명
- `presskit.html` — 프레스 킷(게임 정보, 로고·아이콘·키아트·스크린샷 다운로드, 전체 ZIP)
- `en/` `ja/` `zh/` — 영어·일본어·중국어(간체)판 각 4페이지 (상단 KO | EN | 日本語 | 中文 전환)
- `style.css` — 공통 스타일 (펠트 그린 #1F3B24 · 촛불 골드 #F2C25B · 크림 #FCE9CF)

## 에셋
- `assets/` — 이미지, `assets/presskit/TrickyYacht_PressKit.zip` — 프레스 킷 전체
- `fonts/` — Galmuri 픽셀 폰트 (SIL OFL 1.1, https://github.com/quiple/galmuri)
- 배너 배경은 AI로 만든 콘셉트 이미지입니다(로고·캐릭터는 팀 원본 아트).

## GitHub Pages
Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save

## 검색 등록
- `sitemap.xml`(4개 언어 16개 주소), `robots.txt` 포함
- 공유 이미지: `assets/og_image.jpg`(한국어), `assets/og_image_en.jpg`(영어) — 1200×630
- Google Search Console·네이버 서치어드바이저 소유확인 태그는 `index.html` `<head>`의 주석을 풀고 코드를 넣으면 됩니다.

## 티저 영상
`assets/video/teaser.mp4`를 넣으면 로컬 파일을 먼저 재생합니다(없으면 STOVE 영상). YouTube를 쓰려면 `index.html`의 `<video>`를 iframe으로 바꾸세요.
