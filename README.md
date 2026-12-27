# 찰칵비서 — 개인정보처리방침

Android 앱 **찰칵비서**(구 찰칵 연락처)의 개인정보처리방침을 GitHub Pages로 공개하기 위한 저장소입니다.

- 공개 URL: <https://callistar755.github.io/chalcak-privacy/>
- 이 URL은 Google Play Console → 앱 콘텐츠 → 개인정보처리방침 항목에 등록됩니다.

## 이 저장소에 대해

호스팅 목적의 저장소이며, 앱 소스는 포함하지 않습니다.

`index.html` 의 **원본은 앱 소스 저장소의 `store/privacy-policy.html`** 입니다.
방침 내용을 고칠 때는 원본을 먼저 수정한 뒤 이곳으로 복사해 커밋하세요.
반대 방향으로 고치면 두 파일이 어긋납니다.

```powershell
Copy-Item ..\Chalcak_Card\store\privacy-policy.html .\index.html -Force
git commit -am "개인정보처리방침 갱신"
git push
```
