# Linkshelf 기획 요약과 진행 상황

> 원본 기획 문서(그림·표 포함): https://claude.ai/artifact/DVniFmu84mUDa7aUa6tB1b
> 이 파일은 Claude Code가 프로젝트 맥락을 파악하기 위한 요약본이다. 진행 상황이 바뀌면 이 파일을 갱신한다.

## 1. 목적과 배경

- SI·에이전시 10년차 퍼블리셔의 **개발자 직무전환 포트폴리오** 프로젝트.
- 강점: HTML·CSS·JS·jQuery 능숙, Vue·React 퍼블리싱 수준, 모바일·PC·반응형 UI 구현, 웹접근성.
- 약점(학습 목표): 프론트 로직(상태관리·API 연동), 백엔드 전반(DB 설계, API, 인증, 배포).
- 포트폴리오의 중심은 **2·3단계(프론트 로직, 백엔드)**. 디자인 시스템은 퍼블리싱 강점을 보여주는 수단이며 기간을 제한한다.

## 2. 서비스

링크 아카이브 서비스. URL을 저장하면 서버가 OG 메타(제목·썸네일·설명)를 가져와 카드로 보여주고, 태그로 정리·검색한다.

## 3. 1차 버전 범위 (약 8주, 주 10시간 기준)

**화면 4개** (모바일 우선, PC는 레이아웃만 확장)

| 화면 | 기능 | 모바일 | PC |
| --- | --- | --- | --- |
| 로그인/회원가입 | 이메일 가입·로그인, 로그아웃 | 단일 컬럼 폼 | 가운데 카드 폼 |
| 홈(링크 목록) | 카드 목록, 최신순, 키워드 검색, 태그 필터 | 1열 카드 + 하단 탭바 | 사이드바 + 2~4열 그리드 |
| 링크 저장 | URL 입력 → 미리보기 → 태그 지정 → 저장 | 바텀시트 | 모달 |
| 링크 상세 | 메타 정보, 메모, 태그 수정, 원문 열기, 삭제 | 전체 화면 | 우측 패널 |

**공통 컴포넌트 12개**: Button/IconButton, Text/Heading, Icon, AppShell(Header·BottomTabBar·Sidebar·Stack/Grid), TextField/Textarea, SearchBar, Tag/Chip, LinkCard(Thumbnail 포함), Modal/BottomSheet, Toast, Skeleton, EmptyState/ErrorState

**백엔드**: 인증(JWT), 링크 CRUD, OG 메타 수집(타임아웃·실패 처리), 검색·태그 필터, 페이지네이션. ERD: users, links, tags, link_tags

## 4. 2차 이후 (기간 미정, 기능 단위로 하나씩)

1. 컬렉션 관리 + 공개 공유 링크 (권한 처리)
2. 검색 고도화, 설정, 다크 테마, 무한 스크롤
3. AI 요약·태그 추천 → pgvector 의미 검색 → 사용자별 AI 호출 제한

## 5. 디자인 토큰

- 3계층: 원시(primitive) → 의미(semantic) → 컴포넌트. 컴포넌트는 의미 토큰만 참조.
- 컬러(회색 10단계 + 브랜드 1 + 상태 4), 타이포(12~32px), 간격(4px 단위), 모서리(sm 4/md 8/lg 12/full), 그림자 2단계, 브레이크포인트(mobile ~767 / tablet 768~1023 / desktop 1024~ / wide 1440~), 모션, 터치 영역 44px.
- JSON 한 곳에서 관리 → CSS 변수 + TS 상수 생성. 피그마 Variables와 이름을 맞춘다.

## 6. 피그마 MCP → 코드 자동화 흐름

피그마 시안 → 피그마 MCP로 읽기 → **매핑 Skill**(값→토큰, 요소→내 컴포넌트, `docs/patterns.md` 기준) → 코드 생성 → Hooks 자동 검증(린트·타입·토큰 외 값 차단·접근성) → 실패 시 재생성 / 통과 시 직접 리뷰 후 PR

예정 파일:
- `skills/figma-to-component/SKILL.md`: 매핑 표, 토큰 변환 규칙, 매핑 안 되는 값은 새로 만들지 말고 보고
- `skills/component-scaffold/SKILL.md`: 새 컴포넌트 4파일 구성과 상태별 스토리
- Hooks: 수정 후 Prettier·ESLint·Stylelint·타입 체크
- `docs/decisions.md`: 피그마와 다르게 구현한 판단 기록

## 7. 단계별 완료 기준

**0. 준비 (1주)**
- [ ] `docs/patterns.md`에 과거 프로젝트 공통 패턴 정리 (고객사 코드·디자인 미포함)
- [ ] 피그마 시안: 1차 화면 4개 모바일·PC, Variables로 토큰 정의
- [x] 저장소 생성, `CLAUDE.md` 초안

**1. 디자인 시스템 (2주)**
- [ ] 토큰 JSON → CSS 변수·TS 상수 자동 생성
- [ ] 1차 컴포넌트 12개 + 상태별 스토리
- [ ] `figma-to-component` Skill로 화면 1개 자동 생성해 검증 통과

**2. 프론트 (1주)**
- [ ] 화면 4개 반응형 구현
- [ ] MSW 목 API로 CRUD·검색·태그 필터 동작
- [ ] API 명세(OpenAPI) 초안

**3. 백엔드 (3주)**
- [ ] ERD 설계
- [ ] 인증: 가입, 로그인, 토큰 재발급, 로그아웃
- [ ] 링크 CRUD + 메타 수집
- [ ] 검색·태그 필터 API, 페이지네이션
- [ ] 목 API → 실서버 교체, 통합 테스트

**4. 배포·정리 (1주)**
- [ ] 프론트 Vercel, 백엔드·DB 배포, Storybook 배포, GitHub Actions CI
- [ ] README: 아키텍처 그림, 트러블슈팅, AI 협업 방식(CLAUDE.md·Skill·Hooks), decisions.md 요약

## 8. 진행 기록

- 2026-12-08: GitHub 저장소 `linkshelf` 생성·클론. `CLAUDE.md`, `docs/patterns.md`(템플릿), `docs/plan.md`, `.gitignore` 추가. 전역 gitignore가 `docs`·`README.md`를 무시하고 있어 프로젝트 `.gitignore`에 예외(`!docs/`, `!README.md`) 추가. 첫 커밋·푸시 완료.

## 9. 다음 할 일

1. `docs/patterns.md` 채우기 (사용자 직접 작성)
2. 피그마 시안 작업
3. patterns.md를 바탕으로 토큰 JSON과 `figma-to-component` Skill 초안 작성
