# AI 끝장 토론 (bkamp-ai-debate)

> GPT, Gemini, Claude가 하나의 주제로 치열하게 토론 후 합의안을 도출하는 웹 애플리케이션

## 한줄 요약
세 개의 AI(GPT, Gemini, Claude)가 주제에 대해 토론하고 합의안을 도출하는 서비스

## 컨셉
- 사용자가 토론 주제를 입력
- GPT, Gemini, Claude 세 AI가 각자 입장을 밝히고 토론
- 치열한 토론 끝에 합의안 도출
- 마치 토론 프로그램을 보는 것 같은 경험

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | Next.js 16 (App Router) |
| **UI** | React 19, Tailwind CSS 4, Radix UI |
| **State** | Zustand |
| **AI - OpenAI** | openai SDK (gpt-4o-mini) |
| **AI - Anthropic** | @anthropic-ai/sdk (claude-haiku-4-5) |
| **AI - Google** | @google/generative-ai (gemini-3-flash-preview) |
| **Markdown** | react-markdown, remark-gfm |
| **Theme** | next-themes |
| **Icons** | Lucide React |

## 토론 프로세스
1. **Position** - 입장 표명
2. **Cross-exam** - 교차 검증
3. **Common-ground** - 공통점 찾기
4. **Consensus** - 합의 도출

## API
- `/api/chat` - 스트리밍 API (Server-Sent Events)
- `/api/summarize` - 요약 API

## 주요 기능
- **토론 주제 입력**: 사용자가 원하는 주제 설정
- **3-way 토론**: GPT vs Gemini vs Claude
- **실시간 스트리밍**: SSE로 응답 스트리밍
- **합의안 도출**: 토론 끝에 세 AI가 합의한 결론
- **토큰 카운팅**: 각 모델별 토큰 사용량 추적

## 링크
- **GitHub**: https://github.com/tumblecat44/bkamp-ai-debate
- **Showcase**: https://bkamp.ai/ko/showcases/447b8e8a-957d-4a10-a3e2-f6ccd3992069
- **상태**: 완료
