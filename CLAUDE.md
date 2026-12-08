# Linkshelf — 프로젝트 규칙

URL을 저장하면 서버가 제목·썸네일·설명을 가져와 카드로 보여주고, 태그로 정리·검색하는 링크 아카이브 서비스.
기획 요약, 현재 진행 상황, 다음 할 일은 **`docs/plan.md`** 에 있다. 세션을 시작하면 먼저 읽고, 단계가 끝나면 진행 기록을 갱신한다.
개발자 직무전환 포트폴리오 겸 학습 프로젝트다. **완성 속도보다 내가 이해하고 설명할 수 있는 코드**가 우선이다.

## 현재 범위: 1차 버전

- 화면 4개: 로그인/회원가입, 홈(링크 목록·검색·태그 필터), 링크 저장, 링크 상세
- 백엔드: 인증, 링크 CRUD, OG 메타 수집, 검색·태그 필터, 페이지네이션
- 컬렉션, 설정, 다크 테마, AI 기능은 **2차 이후**. 요청받지 않았다면 만들지 않는다.

## 기술 스택

- 모노레포: pnpm workspace
- 프론트: React + TypeScript + Vite, React Router, TanStack Query, Zustand, React Hook Form + Zod
- 스타일: CSS Modules + CSS 변수(디자인 토큰). Tailwind·CSS-in-JS 사용하지 않음
- 컴포넌트 문서: Storybook
- 백엔드: Node.js + Express + TypeScript, PostgreSQL + Prisma
- 인증: JWT (access 토큰 + refresh 토큰을 httpOnly 쿠키로)
- 테스트: Vitest + Testing Library, Playwright(E2E), 목 API는 MSW

## 폴더 구조

```
apps/
  web/            프론트엔드 (화면, 라우팅, API 연동)
  api/            백엔드 (Express, Prisma)
packages/
  tokens/         디자인 토큰 JSON → CSS 변수·TS 상수 생성
  ui/             공통 컴포넌트 + Storybook
  schemas/        프론트·백엔드가 공유하는 Zod 스키마
docs/
  patterns.md     공통 UI 규칙 (과거 프로젝트 패턴 정리)
  decisions.md    설계 판단 기록 (피그마와 다르게 구현한 이유 등)
```

## 디자인 토큰 규칙

- 색상, 간격, 글자 크기, 모서리, 그림자, 브레이크포인트는 **반드시 토큰만** 사용한다. `#3A6BF5`, `15px` 같은 하드코딩 금지.
- 컴포넌트는 의미(semantic) 토큰만 참조한다. 원시(primitive) 토큰을 직접 쓰지 않는다.
- 맞는 토큰이 없으면 새로 만들지 말고, 가장 가까운 토큰을 쓴 뒤 **어떤 값을 대체했는지 보고**한다.

## 컴포넌트 규칙

- 화면(apps/web)에서는 `packages/ui`의 컴포넌트를 조합한다. 화면 안에서 버튼·입력창 등을 새로 만들지 않는다.
- 새 컴포넌트는 `.tsx`, `.module.css`, `.stories.tsx`, `.test.tsx` 4개 파일을 함께 만든다.
- 스토리에는 기본, hover, focus, disabled, error, loading 상태 중 해당하는 것을 모두 넣는다.
- 공통 UI 판단 기준은 `docs/patterns.md`를 따른다.

## 마크업·반응형·접근성

- 시맨틱 태그 우선. 클릭되는 요소는 `button` 또는 `a`를 쓰고, `div`에 onClick을 달지 않는다.
- 모바일 우선. 미디어쿼리는 `min-width` 기준(토큰의 브레이크포인트 사용).
- 터치 영역 최소 44×44px.
- 모든 입력 요소는 label과 연결하고, 에러 메시지는 `aria-describedby`로 연결한다.
- 아이콘만 있는 버튼은 접근 가능한 이름을 넣는다. 장식용 아이콘은 `aria-hidden`.
- 모달·바텀시트는 포커스 트랩, ESC 닫기, 닫은 뒤 포커스 복귀를 지킨다.
- 텍스트 명도 대비 4.5:1 이상.

## 코드 규칙

- TypeScript strict 모드. `any` 사용 금지(불가피하면 이유를 주석으로).
- API 요청·응답 형태는 `packages/schemas`의 Zod 스키마로 정의하고 프론트·백엔드가 같이 쓴다.
- 커밋 메시지: Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`)

## 학습을 위한 작업 방식 (중요)

- **백엔드 작업은 코드를 바로 쓰지 않는다.** 먼저 개념과 설계(무엇을, 왜)를 짧게 설명하고, 내가 직접 작성할지 물어본다.
- 코드를 작성했다면 핵심 부분이 **왜 그렇게 동작하는지** 설명을 덧붙인다.
- 에러를 고칠 때는 고친 코드보다 **원인**을 먼저 설명한다.
- 피그마와 다르게 구현한 판단, 기술 선택의 이유는 `docs/decisions.md`에 한 줄씩 남긴다.
