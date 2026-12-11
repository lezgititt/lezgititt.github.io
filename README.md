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

GitHub Pages는 `gh-pages` 브랜치의 루트를 제공합니다.
