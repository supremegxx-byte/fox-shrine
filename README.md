# 여우 신당 · 소원을 거는 밤 🦊

마음에 담아둔 소원을 소원패에 적어 밤하늘의 여우 신목에 거는 모바일 웹앱입니다.
밤이 깊을수록 소원이 가까워진다는 설정으로, 소원 목록 · 응원(❤️) · 여우구슬 선물 · 여우 한마디를 담았습니다.

- **사이트**: https://supremegxx-byte.github.io/fox-shrine/
- **형태**: 외부 라이브러리 없이 `index.html` 단일 파일 (이미지도 base64로 내장)
- **데이터**: Supabase (프로젝트 `fox-shrine`, 리전 Northeast Asia (Seoul) `ap-northeast-2`)

## 데이터 구조

소원은 Supabase `public.wishes` 테이블에 저장되어 모든 방문자가 같은 목록을 봅니다.

| 열 | 설명 |
| --- | --- |
| `id` | uuid, 기본키 |
| `nickname` | 닉네임 (기본값 '익명의 여우친구') |
| `category` | 재물 / 연애 / 건강 / 새출발 / 기타 |
| `content` | 소원 내용 (1~120자, 화면은 80자) |
| `likes` | 응원 수 |
| `beads` | 받은 여우구슬 수 |
| `created_at` | 작성 시각 |

- RLS가 켜져 있고 `anon`은 **읽기(SELECT)** 와 **쓰기(INSERT)** 만 할 수 있습니다. (UPDATE/DELETE 정책 없음)
- 응원·여우구슬은 직접 UPDATE 대신 `increment_wish_likes(wish_id)` / `increment_wish_beads(wish_id)` RPC(`security definer`)로만 1씩 올라갑니다.
- 내 기기에만 남는 값(여우구슬 잔여 5개, 이미 응원한 소원)은 `localStorage` 키 `fox-shrine-v2`에 저장합니다.
- 프론트엔드에는 `publishable`(anon) 키만 들어 있습니다. `service_role` 키는 절대 넣지 마세요.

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
