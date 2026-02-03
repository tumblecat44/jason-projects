# Phillow

> 자정의 철학 토론 커뮤니티

## 한줄 요약
매일 오전 12시~2시만 열리는 익명 철학 토론 사이트

## 컨셉
- **시간 제약**: 매일 00:00~02:00(KST)만 운영
- **익명**: 100만 조합의 자동 생성 닉네임 (형용사 + 명사)
- **철학 토론**: 깊은 주제에 대한 토론
- **동조 시스템**: 하나의 주장에만 동조 가능 (팀처럼)

## 문제 정의
- 자정~새벽은 철학적 사고가 깊어지는 시간
- 익명으로 자기 생각을 솔직하게 나누고 싶음
- 기존 커뮤니티는 너무 산만하거나 진지하지 않음

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | Next.js 15 (App Router) |
| **UI** | React 18, Tailwind CSS |
| **Database** | Supabase (PostgreSQL) |
| **Auth** | Supabase Auth (Google OAuth) |
| **Realtime** | Supabase Realtime |
| **Data Fetching** | SWR |
| **Date** | date-fns |

## 주요 기능

### 시간 제약 시스템
- RLS(Row Level Security)로 00:00~02:00만 접근 가능
- Admin은 24시간 접근 가능

### 익명 시스템
- 100만 조합의 자동 생성 닉네임
- 형용사 + 명사 조합 (예: "용감한 고양이")
- 매일 새로운 닉네임 할당

### 동조 시스템
- 한 번에 하나의 주장에만 동조 가능
- 팀 변경 가능 (확인 모달)
- 트랜잭션으로 원자성 보장

### Admin 대시보드
- 캘린더 UI로 Topic 관리
- 통계 대시보드
- Topic 생성/수정/삭제

## DB 스키마
- `users` - 사용자 프로필 (익명 닉네임)
- `topics` - 매일의 철학 주제
- `claims` - 사용자 주장 (1~500자)
- `comments` - 댓글 (무제한 깊이)
- `agreements` - 동조 시스템
- `wordlists` - 익명 닉네임 생성용 단어 목록

## 보안 정책

### RLS (Row Level Security)
- 운영시간 00:00~02:00만 접근
- Admin은 시간 제약 우회
- 본인 데이터만 수정/삭제

## 링크
- **GitHub**: https://github.com/tumblecat44/phillow (private)
- **상태**: 개발 중
