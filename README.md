# ssoejil-legal

「모두의 쇠질」 앱의 **소개·이용약관·개인정보 처리방침·가입 동의 안내·위치기반서비스 이용약관·지원 페이지**를 GitHub Pages 로 호스팅하는 저장소입니다.

주소: https://eomkicheol.github.io/ssoejil-legal/

App Store·Google Play 가 처리방침·지원 페이지의 **공개 URL** 을 요구하고, 가입 화면의 「보기」가 약관·동의 안내를 엽니다. GitHub Pages 는 무료 플랜에서 공개 저장소만 지원하므로, 앱 코드(비공개)와 분리해 이 저장소만 공개로 둡니다.

| 페이지 | 파일 | 쓰는 곳 |
|---|---|---|
| 소개 | `index.html` | Supabase Site URL |
| 지원·계정 삭제 안내 | `support.html` | App Store 지원 URL · Google Play 연락처·계정 삭제 URL |
| 이용약관 | `terms.html` | 가입 화면 「이용약관」 보기 |
| 개인정보 처리방침 | `privacy.html` | 스토어 처리방침 URL · 앱 설정 |
| 가입 동의 안내 | `consent.html#privacy` · `#health` · `#marketing` | 가입 화면 각 동의 줄의 「보기」 |
| 위치기반서비스 이용약관 | `location.html` | 위치 동의 시트 · 앱 설정 「위치정보 이용」 |

## 고치는 법

**원본은 앱 저장소 `docs/legal/`** 입니다. 처리방침은 앱의 실제 동작을 반영해야 하므로 코드·개인정보 대장(`docs/privacy.md`)과 함께 고칩니다. 원본을 고친 뒤 이 저장소로 그대로 복사해 올립니다:

```sh
cp docs/legal/*.html docs/legal/README.md <ssoejil-legal 클론>/
```

- 수집 항목·위탁·국외 이전이 바뀌면 처리방침 시행일을 바꾸고, 변경 전 공지 기간을 지킵니다.
- 페이지에는 스크립트·외부 글꼴·분석 도구를 넣지 않습니다(방문자 정보를 모으지 않게).
