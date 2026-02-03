# LifePing (ping-my-location)

> 위치를 자동으로 수집하여 AI가 읽을 수 있는 형식으로 저장하는 앱

## 한줄 요약
위치 데이터 자동 수집 앱 - JSONL 형식으로 AI가 바로 읽을 수 있게

## 문제 정의
- 위치 데이터를 AI가 접근할 수 있는 형태로 저장하고 싶음
- 기존 앱들은 AI 친화적인 형식으로 데이터를 제공하지 않음

## 해결 방법
- 백그라운드에서 자동으로 위치 수집
- JSONL 형식으로 저장 (AI가 바로 읽을 수 있음)
- 설정한 서버로 자동 전송
- 오프라인 지원 (전송 실패 시 로컬 저장 후 재시도)

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | TypeScript |
| **Framework** | React Native 0.83 |
| **UI** | React 19, React Native Paper (Material Design) |
| **State** | Zustand |
| **Location** | @react-native-community/geolocation |
| **Storage** | @react-native-async-storage/async-storage |
| **HTTP** | Axios |
| **Icons** | React Native Vector Icons |
| **ID** | uuid |

## 주요 기능
- **백그라운드 위치 수집**: 앱 꺼도 주기적으로 위치 기록
- **자동 전송**: 설정한 서버로 HTTP POST
- **오프라인 지원**: 전송 실패 시 로컬에 저장 후 재시도
- **배터리 최적화**: 절약/균형/정확 모드 선택
- **JSONL 형식**: AI가 바로 읽을 수 있음

## 데이터 형식

```jsonl
{"ts":"2026-01-29T14:30:00+09:00","lat":35.8714,"lng":128.6014,"acc":10,"label":"auto"}
{"ts":"2026-01-29T15:00:00+09:00","lat":35.8720,"lng":128.6020,"acc":8,"label":"auto"}
```

| 필드 | 설명 |
|------|------|
| `ts` | ISO 8601 타임스탬프 |
| `lat` | 위도 |
| `lng` | 경도 |
| `acc` | 정확도 (미터) |
| `label` | `auto` (자동) / `manual` (수동) |

## 프로젝트 구조

```
src/
├── components/   # UI 컴포넌트
├── screens/      # 화면 (홈, 설정)
├── services/     # 위치 추적, HTTP 전송 로직
├── stores/       # Zustand 스토어
└── types/        # TypeScript 타입 정의
```

## 링크
- **GitHub**: https://github.com/tumblecat44/ping-my-location
- **상태**: 개발 중
