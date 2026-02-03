# OpenFlow (OpenClaw Fork)

> Your own personal AI assistant. Any OS. Any Platform.

## 한줄 요약
OpenClaw를 대소고(대구소프트웨어마이스터고) 맞춤으로 커스터마이징한 개인 AI 어시스턴트

## 원본 프로젝트 (OpenClaw)
OpenClaw는 개인 디바이스에서 실행하는 AI 어시스턴트:
- WhatsApp, Telegram, Slack, Discord 등 다양한 채널 지원
- macOS/iOS/Android 음성 지원
- 로컬에서 실행 → 프라이버시 보장

## 기술 스택

### Backend (Node.js CLI)
| 영역 | 기술 |
|------|------|
| **Runtime** | Node.js ≥22.12 |
| **Language** | TypeScript |
| **Package Manager** | pnpm 10 |
| **Web Framework** | Hono, Express 5 |
| **AI Agent** | Pi Agent Core, Pi AI, Pi Coding Agent |
| **Cloud AI** | AWS Bedrock |

### 메시징 플랫폼 통합
| 플랫폼 | 라이브러리 |
|--------|-----------|
| **WhatsApp** | @whiskeysockets/baileys |
| **Telegram** | grammy |
| **Slack** | @slack/bolt |
| **Discord** | @buape/carbon |
| **LINE** | @line/bot-sdk |

### 브라우저 자동화
| 영역 | 기술 |
|------|------|
| **Automation** | Playwright |

### 데이터베이스
| 영역 | 기술 |
|------|------|
| **Vector DB** | sqlite-vec (SQLite 벡터 확장) |

### 미디어 처리
| 영역 | 기술 |
|------|------|
| **Image** | Sharp |
| **PDF** | pdfjs-dist |
| **TTS** | node-edge-tts |

### 모바일 앱
| 플랫폼 | 기술 |
|--------|------|
| **Android** | Kotlin/Java, Gradle |
| **iOS** | Swift, XcodeGen |
| **macOS** | Swift |

### Control UI (웹)
| 영역 | 기술 |
|------|------|
| **Framework** | Lit (웹 컴포넌트) |
| **Build** | Vite |
| **Markdown** | marked, dompurify |

### 개발 도구
| 영역 | 기술 |
|------|------|
| **Bundler** | Rolldown |
| **Linter** | oxlint |
| **Formatter** | oxfmt |
| **Test** | Vitest, Playwright |

## 주요 기능
- 멀티 채널 지원 (10+ 메신저)
- 음성 인식/합성
- MCP (Model Context Protocol) 지원
- 로컬 실행 (프라이버시)
- 브라우저 자동화

## 링크
- **GitHub**: https://github.com/tumblecat44/openflow
- **원본**: https://github.com/openclaw/openclaw
- **상태**: Fork 후 커스터마이징 중
