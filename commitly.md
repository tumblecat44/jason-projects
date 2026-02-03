# Commitly

> 매일 커밋만 해도 GPT가 회고록을 써준다

## 한줄 요약
GitHub 커밋 기록 기반 GPT 자동 회고록 서비스

## 배경
- **2025년 1월** 개발
- 1-2주 만에 풀스택 개발 후 배포

## 문제 정의
- 개발자는 회고록 작성을 미룸
- MEMOA 프로젝트 중 한 달치 회고록을 하루 만에 작성한 경험
- 커밋은 하는데 회고록은 안 쓰는 문제

## 해결 방법
- GitHub GraphQL API로 커밋 메시지 수집
- 간결한 커밋 메시지만 GPT에 전달 (토큰 절약)
- GPT가 자동으로 회고록 생성
- 노션 캘린더 형식 UI

## 기술 스택

### Frontend (commitly-web)
| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | React 19, Create React App |
| **상태관리** | Redux Toolkit, React Redux |
| **데이터 페칭** | TanStack React Query, Axios |
| **UI** | Material-UI (MUI) 6, Emotion |
| **라우팅** | React Router DOM 7 |

### Backend (commitly-server)
| 영역 | 기술 |
|------|------|
| **Language** | Kotlin |
| **Framework** | Spring Boot 3.4, Spring WebFlux |
| **Database** | MySQL, Spring Data JPA |
| **Auth** | Spring Security, JWT, OAuth2 (GitHub) |
| **AI** | Spring AI, OpenAI GPT-4o-mini |
| **API Docs** | SpringDoc OpenAPI |
| **Rate Limit** | Bucket4j |

### 배포
| 영역 | 기술 |
|------|------|
| **Frontend** | Netlify |
| **Backend** | AWS EC2 |
| **CI/CD** | GitHub Actions |

## 주요 기능
- **GitHub 연동**: OAuth2.0으로 GitHub 로그인
- **커밋 수집**: GraphQL API로 커밋 메시지 수집
- **자동 회고록**: GPT가 커밋 기반 회고록 생성
- **캘린더 UI**: 노션 스타일 캘린더
- **저장소 선택**: 특정 저장소만 선택 가능

## 링크
- **Website**: https://commitly-web.netlify.app
- **GitHub Org**: https://github.com/Commitly
- **Velog**: https://velog.io/@tumblecat/매일-커밋만-해도-GPT가-회고록을-써준다-Commitly
- **상태**: 완료, 실사용
