# Peer Connect — Agent Instructions

## Product Context

Peer Connect는 **아는 사람에게 감사 편지·칭찬·추천서를 써 주는 서비스**로 방향을 바꾸는 중입니다 (2026-12-06 결정).
사람을 연결하는 네트워크 기능(모임, 멤버 디렉토리, 초대 성장 루프)은 더 이상 우선순위가 아닙니다.
프로덕트 방향과 이력은 `.planning/PRODUCT.md`를 참조하세요. 작업 전에 반드시 읽을 것.

## Tech Stack

- **구조**: 단일 SvelteKit 앱. pnpm 모노레포 전환은 중단하고 되돌렸다 (어드민 앱 코드는 `feat/monorepo` 브랜치에 남아 있음).
- **백엔드 (예정)**: NestJS. 레포 소유자가 NestJS를 익히려고 별도 레포에서 직접 개발한다.
  - DB와 로그인은 기존 Supabase(Postgres, Google OAuth)를 그대로 쓴다. NestJS는 Supabase Auth 토큰을 검증한다.
  - 에이전트는 기본적으로 설명·리뷰·힌트로 돕고, 소유자가 요청한 부분만 구현한다.
- **프레임워크**: SvelteKit (SSR, Svelte 5 runes 문법 사용)
- **DB/Auth/Storage**: Supabase
- **스타일링**: Tailwind CSS (커스텀 `peer-*` 디자인 토큰)
- **이메일**: Resend
- **배포**: Vercel
- **패키지 매니저**: pnpm

## Conventions

- **언어**: UI 텍스트는 한국어. 코드(변수명, 주석, 커밋)는 영어.
- **날짜/시간**: `Date` 객체 직접 사용 가능 (dayjs 의존성 없음).
- **LSP 우선**: 코드 탐색 시 Grep/Glob 전에 LSP 도구를 먼저 사용할 것.
- **DB 변경**: 스키마 변경 시 `supabase/migrations/` 에 마이그레이션 파일 생성 필수.
- **브랜치**: `master` (prod), `develop` (staging). Feature 브랜치는 `feat/` 접두사.
- **커밋**: conventional commits (`feat:`, `fix:`, `chore:`, `refactor:`).

## Key Files

```
src/lib/config.ts              — 기능 플래그 (초대 활성화 등)
src/lib/server/invite.ts       — 초대 시스템 로직
src/lib/server/externalEndorsement.ts — 외부 추천서 클레임
src/lib/server/notifications.ts — 이메일 알림
src/routes/api/badge/           — GitHub 배지 SVG 생성
src/routes/members/             — 멤버 디렉토리 & 프로필
src/routes/invite/              — 초대 관리
src/routes/gatherings/          — 모임 게시판
.planning/PRODUCT.md            — 프로덕트 비전 & 로드맵
```

## Autonomous Work Guidelines

에이전트가 자율적으로 프로덕트를 개선할 때의 기준:

1. `.planning/PRODUCT.md`의 현재 방향(감사·칭찬·추천서 쓰기)을 따를 것. 피벗 이전 로드맵(Phase 1~3)은 참고용
2. 작은 단위로 구현하고 독립 배포 가능하게
3. 기존 기능(인증, 초대, 추천서)을 깨뜨리지 않도록 보수적으로
4. 보안(인증, 권한)은 절대 타협하지 않음
5. 의사결정 우선순위: `사용자 가치 > 성장 > 기술적 완성도 > 코드 품질`
6. 작업 완료 후 `.planning/PRODUCT.md`의 변경 이력에 기록
