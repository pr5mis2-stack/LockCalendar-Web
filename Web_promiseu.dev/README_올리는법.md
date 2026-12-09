# promiseu.dev (GitHub Pages) 에 올릴 파일 — PetCompanion 친구 방

promiseu.dev 를 만든 GitHub 저장소의 맨 위(privacy.html 이 있는 곳)에 아래 파일들을 같은 경로로 올리면 돼요.

| 파일 | 올라갈 주소 | 하는 일 |
|---|---|---|
| `.nojekyll` (빈 파일) | — | 이게 있어야 점(.)으로 시작하는 `.well-known` 폴더가 올라가요 |
| `.well-known/apple-app-site-association` | https://promiseu.dev/.well-known/apple-app-site-association | 앱이 깔린 아이폰에서 초대 링크를 누르면 바로 앱으로 열리게 함 |
| `room/index.html` | https://promiseu.dev/room/?c=코드 | 앱이 없는 사람에게 보이는 초대 안내 |
| `404.html` | (없는 주소일 때) | 예전 형식 링크(/room/코드)도 초대 안내로 보여 줌. 다른 없는 주소는 "페이지를 찾을 수 없어요" |
| `room/og.jpg` (1200×630) | https://promiseu.dev/room/og.jpg | 카톡 미리보기 이미지 (1200×630) |
| `petcompanion/privacy.html` | https://promiseu.dev/petcompanion/privacy.html | PetCompanion 개인정보처리방침 (앱 상점 · 설정 화면과 App Store Connect '개인정보 처리방침 URL'에 넣는 주소) |

이미 `404.html` 이 저장소에 있다면 이 파일로 바꿔도 돼요. (/room/ 이 아닌 주소는 일반 안내를 보여 줘요)

## 올리는 법 (웹에서)
1. GitHub 저장소 › Add file › Upload files
2. 이 폴더 안의 파일 · 폴더를 끌어다 놓기 (`.nojekyll`, `.well-known` 은 숨김 파일이라 Finder 에서 ⌘⇧. 을 눌러야 보여요)
3. Commit changes → 1~2분 뒤 반영

## 확인
1. https://promiseu.dev/.well-known/apple-app-site-association → 글자(JSON)가 보이면 OK
2. https://promiseu.dev/room/?c=ABCDEFGH&n=테스트 → "테스트님의 방에 초대받았어요!" 가 보이면 OK
3. 아이폰에 앱을 지웠다 다시 깔면 링크를 눌렀을 때 앱으로 바로 열려요. (iOS 는 앱을 설치할 때 이 파일을 받아 가요)
