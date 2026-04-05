# Architecture Guide

Backend(Layered, Hexagonal, Clean)과 Frontend(Atomic, Feature-Based, FSD) 아키텍처 비교 가이드

## 배포

GitHub Pages로 배포되어 있습니다.

## 구조

```
├── index.html    # 단일 파일 SPA (React CDN)
└── README.md
```

## 로컬 실행

별도 빌드 없이 `index.html`을 브라우저에서 열면 됩니다.

```bash
# 또는 로컬 서버로 실행
npx serve .
```

## 내용

### Backend

| 아키텍처 | 핵심 |
|---------|------|
| Layered | 위에서 아래로 의존. 가장 단순 |
| Hexagonal | 안과 밖을 Port/Adapter로 분리 |
| Clean | 안쪽 내부도 Entity와 UseCase로 분리 |

### Frontend

| 아키텍처 | 핵심 |
|---------|------|
| Atomic Design | 컴포넌트 크기로 분류 (UI 중심) |
| Feature-Based | 기능 단위로 코드를 모음 (실용적) |
| FSD | 계층 + 슬라이스 + 의존성 규칙 (체계적) |
