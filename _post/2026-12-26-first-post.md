---
layout: post
title: 개인 블로그를 만들었습니다
---

만든 것과 배운 것을 모아 둘 공간이 필요해서 블로그를 만들었습니다. 첫 글로 이 블로그가 어떻게 돌아가는지 남깁니다.

## GitHub Pages와 Jekyll

GitHub Pages는 저장소에 있는 파일을 웹사이트로 공개해 주는 기능입니다. Markdown을 웹페이지로 바꿔 주는 Jekyll이 내장되어 있어서, 따로 설치할 프로그램이 없습니다. 디자인은 기본 테마인 minima를 사용했습니다.

## 글을 올리는 방법

`_posts` 폴더에 `2026-12-26-first-post.md`처럼 날짜로 시작하는 Markdown 파일을 추가합니다. 파일 맨 위에는 레이아웃과 제목을 적습니다.

```yaml
---
layout: post
title: 글 제목
---
```

저장소에 반영되면 GitHub가 사이트를 다시 만들어 공개합니다.
