# 잔소리 AI (bkamp-jansori)

> AI가 주기적으로 잔소리를 보내줍니다

## 한줄 요약
설정한 시간에 AI가 푸시 알림으로 잔소리를 보내주는 서비스

## 문제 정의
- 일어나야 할 때, 해야 할 일이 있을 때 리마인더가 필요함
- 단순한 알람보다 "잔소리"처럼 느껴지는 메시지가 더 효과적
- AI가 상황에 맞는 잔소리를 생성하면 더 재밌음

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | Next.js 16 (App Router) |
| **UI** | React 19, Tailwind CSS 4, Radix UI |
| **Database** | PostgreSQL |
| **ORM** | Prisma 7 |
| **Auth** | NextAuth v5, @auth/prisma-adapter |
| **AI** | Groq SDK |
| **Push** | Web Push API (web-push) |
| **Theme** | next-themes (다크모드) |
| **Toast** | Sonner |
| **Icons** | Lucide React |

## DB 스키마 (Prisma)
- `User` - 사용자
- `Account` - OAuth 계정
- `Goal` - 목표
- `PushSubscription` - 푸시 구독
- `NaggingLog` - 잔소리 로그

## 주요 기능
- **시간 설정**: 잔소리 받을 시간 설정
- **AI 잔소리 생성**: Groq(LLM)으로 상황에 맞는 잔소리 생성
- **푸시 알림**: Web Push로 브라우저 알림
- **다크 모드**: next-themes

## 링크
- **GitHub**: https://github.com/tumblecat44/bkamp-jansori
- **Showcase**: https://bkamp.ai/ko/showcases/d9274767-418b-4060-9ecf-abf7e5c9933e
- **상태**: 완료, 실사용 중
