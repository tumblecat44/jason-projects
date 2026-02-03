# Briefly

> Slack/Notion 연동 회의 브리핑 자동화 서비스

## 한줄 요약
Slack/Notion 연동으로 회의 내용을 자동으로 브리핑해주는 AI 서비스

## 배경
- **제로백 AI 빌더톤** 출품작 (2025년 11-12월)
- 제로백: AI Native 빌더들을 위한 6주간 빌더톤 프로그램

## 문제 정의
- 회의 후 정리/브리핑 작성이 번거로움
- Slack/Notion에 흩어진 회의 내용 통합 필요
- AI로 자동화할 수 있는 부분

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Runtime** | Node.js 18.x |
| **Language** | TypeScript |
| **Framework** | Express.js, Slack Bolt |
| **AI** | Anthropic Claude SDK, OpenAI SDK |
| **Database** | AWS DynamoDB |
| **Infra** | AWS Lambda (Serverless Framework) |
| **External API** | Notion API, Slack Web API |
| **Security** | AWS KMS (암호화) |
| **Monitoring** | AWS CloudWatch |
| **IaC** | Terraform |

## 아키텍처
- **Clean Architecture** 구조
- AWS Lambda + API Gateway (서버리스)
- DynamoDB (토큰, 워크스페이스, 메트릭 저장)
- SQS/SNS (비동기 작업)

## 주요 기능
- **Slack 연동**: Slack 메시지 자동 수집
- **Notion 연동**: Notion 페이지 자동 생성
- **AI 브리핑**: 회의 내용 요약 및 브리핑 생성
- **자동화**: 설정한 시간에 자동 브리핑

## 배포
- **Website**: https://brieflybot.app
- **Infra**: AWS Lambda (ap-northeast-2)

## 링크
- **Website**: https://brieflybot.app
- **GitHub**: https://github.com/tumblecat44/builder-slack-bot
- **상태**: 완료
