# Sync

> 실시간 협업 동기화 플랫폼

## 한줄 요약
실시간 협업을 위한 동기화 플랫폼 - 나르샤 출품 → FIX ICT 출품

## 배경
- **나르샤 프로젝트** (2025년 3월 아이디어)
- **FIX ICT** 출품

## 문제 정의
- 팀 협업 시 실시간 동기화 필요
- 기존 도구들은 복잡하거나 비쌈
- 학생/스타트업을 위한 간단한 협업 도구 필요

## 기술 스택

### Desktop (sync-desktop)
| 영역 | 기술 |
|------|------|
| **Framework** | Electron 37, React 19, Vite |
| **Language** | TypeScript |
| **상태관리** | Zustand |
| **라우팅** | TanStack Router, React Router DOM |
| **데이터 페칭** | TanStack Query, Axios |
| **UI** | Tailwind CSS, Styled Components, Lucide React |
| **에디터** | Slate (리치 텍스트) |
| **다이어그램** | ReactFlow, Mermaid |
| **실시간** | Socket.IO Client |
| **인증** | Firebase |

### API Server (sync-api-server)
| 영역 | 기술 |
|------|------|
| **Language** | Kotlin |
| **Framework** | Spring Boot 3.5, Spring WebFlux |
| **Architecture** | Hexagonal Architecture |
| **Database** | PostgreSQL, jOOQ |
| **Migration** | Flyway |
| **Auth** | JWT, OAuth2 |
| **Messaging** | RabbitMQ (Spring AMQP) |
| **Cache** | Redis |
| **Search** | Elasticsearch |
| **API Docs** | SpringDoc OpenAPI |

### Live Server (sync-live-server)
| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | Express 5 |
| **Realtime** | Socket.IO |
| **Database** | MongoDB (Mongoose) |
| **Auth** | JWT |
| **Messaging** | RabbitMQ (amqplib) |
| **API Docs** | Swagger |

### AI Server (sync-ai-server)
| 영역 | 기술 |
|------|------|
| **Language** | Python |
| **Framework** | FastAPI, Uvicorn |
| **AI** | LangChain, LangGraph, OpenAI, Anthropic |
| **Vector DB** | Pinecone |
| **Database** | MongoDB, Redis |
| **Task Queue** | Celery |
| **Cloud** | AWS (boto3) |

### Design System (sync-design-system)
| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | React 18/19 |
| **Build** | Rollup, Storybook |
| **Styling** | Styled Components |
| **배포** | NPM 패키지 |

## 아키텍처
```
Desktop (Electron) ─┬─► API Server (Spring) ◄─► PostgreSQL, Redis, Elasticsearch
                    │
                    └─► Live Server (Socket.IO) ◄─► MongoDB
                                │
                                ▼
                    AI Server (FastAPI) ◄─► Pinecone, LangChain
```

## 주요 기능
- 실시간 협업 동기화
- AI 기반 자동화
- 데스크탑 앱 지원

## 링크
- **GitHub Org**: https://github.com/AICT-SYNC
- **API**: https://api.sync-saas.com
- **상태**: 완료
