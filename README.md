# 배승준의 개발 블로그

개발하면서 배운 내용을 글과 노트로 정리하는 개인 블로그입니다. Hexo와 Stellar 테마로 만들고 GitHub Pages로 제공합니다.

**[블로그 열기](https://lezgititt.github.io/)**

## 로컬 미리보기

Node.js 22와 pnpm을 준비합니다.

```sh
pnpm install --frozen-lockfile
pnpm server
```

[localhost:4000](http://localhost:4000)에서 확인할 수 있습니다. 정적 파일은 `pnpm build`로 `public/`에 생성합니다.

| 경로 | 내용 |
| --- | --- |
| [`source/_posts/`](source/_posts) | 블로그 글 |
| [`source/notebooks/`](source/notebooks) | 주제별 노트 |
| [`_config.yml`](_config.yml) | 사이트 설정 |

## 글과 노트 추가

블로그 글은 `source/_posts/`에 추가하고, 노트는 `source/notebooks/` 아래 주제별 폴더에 둡니다. 새 노트를 사이트 목차에 표시하려면 [노트 데이터](source/_data/notebooks)의 해당 목록에도 항목을 추가합니다.

```sh
pnpm exec hexo new post "새 글 제목"
pnpm build
```

GitHub Pages는 `gh-pages` 브랜치의 루트를 제공합니다.
