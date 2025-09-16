# 📋 AI 메모장 MVP Epic 개요

## 프로젝트 개요

**AI 메모장**은 음성과 텍스트 입력을 통한 편리한 기록과 AI 기반 자동 요약/태깅을 제공하는 웹 애플리케이션입니다.

## MVP Epic 구성

총 6개의 Epic으로 구성된 MVP 개발 계획입니다:

### 1. [사용자 인증 시스템](./epic-1-user-authentication.md)
- 이메일 기반 회원가입/로그인
- Supabase Auth 통합
- 사용자 세션 관리

### 2. [기본 노트 관리](./epic-2-basic-note-management.md)  
- 노트 CRUD 기본 기능
- 사용자별 데이터 스코프 보안
- 기본 UI 컴포넌트

### 3. [음성인식 메모](./epic-3-voice-memo.md)
- 실시간 음성-텍스트 변환 (STT)
- 음성 입력 UI/UX
- 브라우저 Web Speech API 통합

### 4. [AI 요약 및 태깅](./epic-4-ai-summarization.md)
- Google Gemini API 통합
- 자동 요약 (3-6 불릿)
- 자동 태깅 (최대 6개)

### 5. [검색 및 필터링](./epic-5-search-filtering.md)
- Postgres Full Text Search
- 태그 기반 필터링
- 고급 검색 인터페이스

### 6. [데이터 내보내기](./epic-6-data-export.md)
- JSON/Markdown 형식 내보내기
- 사용자 데이터 포터빌리티
- 백업 기능

## 기술 스택

- **프레임워크:** Next.js (App Router, Server Actions)
- **UI:** shadcn/ui + Tailwind CSS
- **데이터베이스:** Supabase Postgres + Drizzle ORM
- **인증:** Supabase Auth
- **AI:** Google Gemini API
- **호스팅:** Vercel

## Epic 순서 및 의존성

```mermaid
graph TD
    A[Epic 1: 사용자 인증] --> B[Epic 2: 기본 노트 관리]
    B --> C[Epic 3: 음성인식 메모]
    B --> D[Epic 4: AI 요약/태깅]
    B --> E[Epic 5: 검색/필터링]
    C --> F[Epic 6: 데이터 내보내기]
    D --> F
    E --> F
```

## 성공 지표

- **기술적 목표:**
  - 음성인식 정확도 95% 이상
  - 메모 검색 정확도 90% 이상
  - 페이지 로딩 시간 2초 이하

- **사용자 경험 목표:**
  - 음성 메모 사용률 40% 이상
  - 사용자 만족도 (NPS) 50 이상

## 개발 가이드라인

1. **보안 우선:** 모든 데이터는 사용자 스코프로 제한
2. **모바일 친화적:** 반응형 디자인 필수
3. **성능 최적화:** Server Actions 활용으로 빠른 응답
4. **확장 가능:** Post-MVP 기능 확장을 고려한 아키텍처

