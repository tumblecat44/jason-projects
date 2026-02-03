# 도담도담 Android

> 학생들을 위한, 학생들이 만든, 스마트 스쿨 플랫폼

## 한줄 요약
대구소프트웨어마이스터고등학교 학생들을 위한 스마트 스쿨 플랫폼 Android 앱

## 문제 정의
- 기숙사 생활 관리가 종이 장부로 불편함
- 외출/외박, 심야 자습 등을 손으로 직접 작성
- 선생님이 일일이 관리해야 하는 불편함

## 해결 방법
- 모바일 앱으로 외출/외박 신청
- 심야 자습 신청 자동화
- 급식 메뉴, 기상송, 퇴사 버스 신청 통합

## 기술 스택

| 영역 | 기술 |
|------|------|
| **Language** | Kotlin 2.0.20 |
| **Platform** | Kotlin Multiplatform (Android + iOS) |
| **Architecture** | Multi-Module (80+ modules), Clean Architecture |
| **DI** | Koin 4.0 |
| **Network** | Ktor Client 3.1 |
| **UI** | Jetpack Compose Multiplatform 1.6 |
| **Design System** | DDS (Dodam Design System) 1.7 |
| **Image** | Coil 3 |
| **Local Storage** | DataStore |
| **Firebase** | Analytics, Crashlytics, Messaging |
| **Build** | Gradle (Kotlin DSL), AGP 8.2, KSP |
| **Serialization** | kotlinx-serialization |
| **Async** | Kotlinx Coroutines |

## 아키텍처
```
feature-*/ (학생/교사/학부모별 분리)
    │
    ▼
data-*/ (Data Layer)
    │
    ▼
network-*/ (Network Layer - Ktor)
    │
    ▼
designsystem/, ui/ (공통 UI)
```

## 주요 기능
- **급식 메뉴**: 오늘의 급식 메뉴 확인
- **외출/외박 신청**: 쉽고 편리한 신청
- **심야 자습 신청**: 자습 신청 자동화
- **기상송 신청**: 아침 기상송 신청
- **퇴사 버스 신청**: 버스 신청

## 배포
- **Play Store**: https://dodam.b1nd.com/android

## 링크
- **GitHub**: https://github.com/Team-B1ND/dodamdodam-android
- **Play Store**: https://dodam.b1nd.com/android
- **Website**: https://dodam.b1nd.com
- **상태**: 운영 중
