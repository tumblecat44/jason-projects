# OpenPaygent

> Deploy and monetize LangGraph AI agents with scale-to-zero infrastructure

## 한줄 요약
LangGraph AI 에이전트를 원클릭 배포하고 수익화할 수 있는 플랫폼

## 문제 정의
- AI 에이전트를 배포하려면 인프라 설정이 복잡함
- 스케일링, 비용 관리, 수익화 모두 개발자가 직접 해야 함
- LangGraph 에이전트 특화 배포 플랫폼이 없음

## 해결 방법
- GitHub 연동으로 원클릭 배포
- Fly.io 기반 scale-to-zero (사용한 만큼만 비용)
- x402 마이크로페이먼트로 수익화

## 기술 스택

### Monorepo
| 영역 | 기술 |
|------|------|
| **Package Manager** | pnpm 9 |
| **Build** | Turborepo |
| **Language** | TypeScript, Python |

### Gateway (API 게이트웨이 + 결제 프록시)
| 영역 | 기술 |
|------|------|
| **Language** | Python 3.11 |
| **Framework** | FastAPI, Uvicorn |
| **Database** | PostgreSQL (asyncpg) |
| **HTTP Client** | httpx |
| **Payment** | x402 (EVM 마이크로페이먼트) |

### Builder (에이전트 빌드 & 배포)
| 영역 | 기술 |
|------|------|
| **Language** | Python 3.12 |
| **Framework** | FastAPI, Uvicorn |
| **GitHub** | PyGithub, PyJWT |
| **Deploy** | Fly.io CLI (컨테이너 내부) |

### Dashboard (개발자 대시보드)
| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | Next.js 14 (App Router) |
| **Auth** | NextAuth 5 |
| **Database** | PostgreSQL (pg) |
| **UI** | Radix UI, Tailwind CSS, Lucide React |
| **Test** | Playwright, Vitest |

### Infrastructure
| 영역 | 기술 |
|------|------|
| **Database** | Neon PostgreSQL (Serverless) |
| **Deploy** | Fly.io (서울 리전, auto-scaling) |
| **Container** | Docker (multi-stage build) |

## 아키텍처

```
GitHub Repository
       │ Push Event
       ▼
┌─────────────┐      ┌──────────────┐
│   Builder   │─────▶│  Fly.io      │
│   Service   │      │  Registry    │
└─────────────┘      └──────┬───────┘
                            │
       ┌────────────────────┘
       ▼
┌─────────────┐      ┌──────────────┐      ┌──────────────┐
│  Dashboard  │      │   Gateway    │      │ Agent        │
│  (Next.js)  │─────▶│   Service    │─────▶│ Machines     │
└─────────────┘      └──────────────┘      │ (scale-to-0) │
                                           └──────────────┘
```

## 주요 기능
- **One-Click Deployment**: GitHub 레포 연결 → 자동 배포
- **Scale-to-Zero**: Fly.io Machines, cold start < 3초
- **Secret Management**: 환경변수 암호화 저장
- **Auto-Rebuild**: GitHub push → 자동 재빌드/배포
- **x402 결제**: EVM 기반 마이크로페이먼트

## DB 스키마
- `agents` - 에이전트 메타데이터
- `checkpoints` - LangGraph 상태 영속화 (JSONB)
- `secrets` - 암호화된 시크릿

## 링크
- **GitHub**: https://github.com/tumblecat44/openpaygent (private)
- **상태**: 개발 중
