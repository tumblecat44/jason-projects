# 시험 친구 피티형 (exam-friend-pt-bro)

> PDF 기반으로 자동으로 시험 대비 문제를 생성하는 학습 도우미

## 한줄 요약
PDF 업로드하면 LangChain이 자동으로 시험 문제 생성해주는 웹 애플리케이션 ⭐1

## 문제 정의
- 시험 공부할 때 문제 만들기 귀찮음
- PDF 교재는 많은데 문제는 직접 만들어야 함
- AI로 자동화할 수 있는 부분

## 해결 방법
- PDF 파일 업로드
- LangChain으로 내용 분석
- 자동으로 객관식 문제 생성
- 실시간 채점

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | JavaScript (ES6+) |
| **Framework** | Next.js 15 (App Router, Turbopack) |
| **UI** | React 19, Tailwind CSS 4 |
| **AI** | LangChain 0.3, @langchain/openai |
| **PDF** | pdf-parse, pdfjs-dist |
| **File Upload** | multer |
| **Icons** | Lucide React |
| **Webhook** | Discord Webhook (알림) |
| **Analytics** | Google Analytics |

## 주요 기능
- **PDF 업로드**: 교재 PDF 업로드
- **자동 문제 생성**: LangChain으로 객관식 문제 생성
- **실시간 채점**: 답 제출 시 즉시 채점
- **Discord 알림**: 사용자 활동 Discord로 알림
- **피드백 수집**: 사용자 의견 Discord로 수집

## 링크
- **GitHub**: https://github.com/tumblecat44/exam-friend-pt-bro
- **Stars**: ⭐1
- **상태**: 완료
