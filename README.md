# 여우 신당 · 소원을 거는 밤 🦊

마음에 담아둔 소원을 소원패에 적어 밤하늘의 여우 신목에 거는 모바일 웹 프로토타입입니다.
밤이 깊을수록 소원이 가까워진다는 설정으로, 소원 목록 · 응원(❤️) · 여우구슬 선물 · 여우 한마디를 담았습니다.

- **사이트**: https://supremegxx-byte.github.io/fox-shrine/
- **형태**: 외부 라이브러리 없이 `index.html` 단일 파일 (이미지도 base64로 내장, 인터넷 없이도 동작)

## 고칠 때

`index.html`을 수정한 뒤 **`main`과 `gh-pages` 두 브랜치에 함께 푸시**하면 사이트에 반영됩니다.

```bash
git add index.html
git commit -m "수정 내용"
git push origin main
git push origin main:gh-pages
```

> 게시(GitHub Pages) 설정이 `gh-pages` 브랜치를 바라보고 있어서 두 브랜치를 함께 올립니다.
> Settings → Pages 에서 Source를 `main` / `(root)`로 바꾸면 `main`에만 푸시해도 됩니다.
