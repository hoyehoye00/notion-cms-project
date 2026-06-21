# 개인 블로그 — Notion CMS

Notion을 CMS로 활용한 개인 블로그입니다. Notion 데이터베이스에서 글을 관리하고, Next.js로 웹에 게시합니다.

## 기술 스택

| 분류 | 기술 |
|------|------|
| 프레임워크 | Next.js 15 (App Router, Turbopack) |
| 언어 | TypeScript 5 |
| CMS | Notion API (`@notionhq/client`) |
| 스타일링 | TailwindCSS v4, shadcn/ui |
| 아이콘 | Lucide React |
| 배포 | Vercel |

## 주요 기능

- **글 목록** — Notion DB에서 발행 상태인 글을 카드 형태로 표시
- **글 상세** — Notion 페이지 블록을 HTML로 렌더링
- **카테고리 필터링** — Category 필드 기준으로 글 목록 필터링
- **검색** — 제목·태그 기준 실시간 검색
- **반응형 디자인** — 모바일 1열 / 태블릿 2열 / 데스크톱 3열 그리드

## Notion 데이터베이스 구조

| 필드명 | Notion 타입 | 설명 |
|--------|-------------|------|
| Title | title | 글 제목 |
| Category | select | 카테고리 |
| Tags | multi_select | 태그 |
| Published | date | 발행일 |
| Status | select | 초안 / 발행됨 |
| Content | page content | 본문 |

## 시작하기

### 1. 환경 변수 설정

`.env.local` 파일을 생성하고 아래 값을 입력합니다.

```env
NOTION_API_KEY=          # Notion Integration Secret
NOTION_DATABASE_ID=      # 블로그 글 Notion 데이터베이스 ID
```

Notion Integration 생성: [notion.so/my-integrations](https://www.notion.so/my-integrations)

### 2. 패키지 설치

```bash
npm install
```

### 3. 개발 서버 실행

```bash
npm run dev
```

[http://localhost:3000](http://localhost:3000) 에서 확인합니다.

## 명령어

```bash
npm run dev      # Turbopack 개발 서버 실행
npm run build    # 프로덕션 빌드
npm run start    # 프로덕션 서버 실행
npm run lint     # ESLint 실행
```

## 문서

- [PRD (제품 요구사항 명세)](./docs/PRD.md)
