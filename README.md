# pickshowdrop-ads

픽쇼드롭 앱이 읽어 가는 광고·업데이트 정보입니다.

- `config.json`: 광고 목록(`ads`)과 최신 버전(`update`)
- `ads/`: 광고 이미지 (권장 1200×400, 3:1)

앱이 읽는 주소: `https://raw.githubusercontent.com/kangreungkim/pickshowdrop-ads/main/config.json`

바꾸고 푸시하면 몇 분 안에 앱에 반영됩니다 (앱을 켜거나 설정을 열 때 다시 읽음).
형식 설명은 앱 저장소의 `server/README.md`를 참고하세요.

## 홍보페이지 (GitHub Pages)

`docs/` 폴더가 픽쇼드롭 홍보페이지입니다 (한국어 · 日本語 · English).

- 켜는 법: 저장소 Settings → Pages → Source를 **Deploy from a branch**, Branch를 **main / docs**로 저장
- 주소: https://kangreungkim.github.io/pickshowdrop-ads/
- 언어 바로가기: `#ko`, `#ja`, `#en` (예: `.../pickshowdrop-ads/#ja`)
- 실제 앱 캡처를 넣으려면 `docs/shots/README.md`의 파일 이름대로 PNG를 넣으세요 (언어별로 바뀜)
- App Store 버튼은 지금 "출시 준비 중"입니다. 출시되면 `docs/index.html`에서 `aria-disabled="true"`인 App Store 링크 두 곳의 `href`를 실제 주소로 바꾸고 `aria-disabled`를 지우세요
- 나중에 도메인을 사면 Settings → Pages → Custom domain에 넣으면 됩니다
