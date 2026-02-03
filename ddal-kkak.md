# 딸깍 (lossless-cut fork)

> Claude Agent SDK로 강의 자동화 - 기획부터 영상 편집까지

## 한줄 요약
Claude Agent SDK를 활용해 강의 기획, 대본, 문서 자료 생성, 영상 편집까지 자동화하는 프로젝트

## 컨셉
"딸깍" 한 번으로 강의 콘텐츠 전체를 생성:
1. 강의 기획서 생성
2. 대본 작성
3. 문서/슬라이드 자료 생성
4. 영상 편집 (lossless-cut 기반)

## 문제 정의
- 강의 콘텐츠 제작은 시간이 많이 걸림
- 기획 → 대본 → 자료 → 편집 각 단계가 분리되어 있음
- AI로 자동화할 수 있는 부분이 많음

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | Electron 38, React 18 |
| **Build** | Electron Vite, Vite |
| **Packaging** | Electron Builder |
| **Styling** | SCSS/Sass |

### AI
| 영역 | 기술 |
|------|------|
| **Agent** | @anthropic-ai/claude-agent-sdk |

### UI
| 영역 | 기술 |
|------|------|
| **Components** | Radix UI |
| **DnD** | @dnd-kit |
| **Animation** | motion |
| **Editor** | Milkdown (Markdown) |
| **Virtual Scroll** | @tanstack/react-virtual |
| **Modal** | sweetalert2 |

### 미디어 처리
| 영역 | 기술 |
|------|------|
| **Video/Audio** | FFmpeg 8 |
| **Image** | Sharp |
| **Timecode** | smpte-timecode |
| **CUE** | cue-parser |

### 데이터
| 영역 | 기술 |
|------|------|
| **Database** | better-sqlite3 |
| **CSV** | csv-parse, csv-stringify |
| **XML** | fast-xml-parser |
| **JSON** | json5 |

### 지도
| 영역 | 기술 |
|------|------|
| **Map** | Leaflet, react-leaflet (GPS 트랙 표시) |

### 기타
| 영역 | 기술 |
|------|------|
| **HTTP Server** | Express 5 |
| **HTTP Client** | ky |
| **GitHub API** | @octokit/core |
| **i18n** | i18next, react-i18next |
| **Logging** | winston |
| **Validation** | zod |
| **State** | immer |

## 자동화 파이프라인

```
[입력: 강의 주제]
       │
       ▼
┌─────────────────┐
│  1. 기획 생성   │ ← Claude Agent
│  (목차, 구조)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  2. 대본 작성   │ ← Claude Agent
│  (섹션별 스크립트)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3. 자료 생성   │ ← Claude Agent
│  (슬라이드, 문서)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  4. 영상 편집   │ ← FFmpeg (무손실)
│  (컷, 트림, 병합)│
└─────────────────┘
```

## 원본 프로젝트
- **lossless-cut**: https://github.com/mifi/lossless-cut
- 무손실 비디오/오디오 편집 도구
- 이 도구를 fork해서 Claude AI 자동화 기능 추가

## 링크
- **GitHub (fork)**: https://github.com/tumblecat44/lossless-cut
- **GitHub (메인)**: https://github.com/tumblecat44/ddal-kkak (준비 중)
- **상태**: 개발 중
