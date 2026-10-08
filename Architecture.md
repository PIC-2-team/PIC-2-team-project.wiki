# 시스템 아키텍처

> 최초 작성: 2026-10-08

---

## 전체 구조

```mermaid
graph TD
    subgraph Client
        WEB[React Web App<br/>Vite + TypeScript]
    end

    subgraph Server
        API[Spring Boot REST API<br/>:8080]
    end

    subgraph Database
        DB[(MySQL)]
    end

    WEB -->|HTTP/JSON| API
    API -->|JPA| DB
```

---

## 레포 구조

```
PIC-2-team-project/
├── frontend/   ← React (Vite + TypeScript)
└── backend/    ← Spring Boot
```

---

## 기술 스택

| 영역 | 기술 |
|------|------|
| FE | React 19, TypeScript 6, Vite 8 |
| BE | Spring Boot, Java, JPA |
| DB | MySQL |
| API 문서 | Swagger (springdoc-openapi) |

---

## 로컬 포트

| 서비스 | 포트 |
|--------|------|
| FE (dev) | `3000` |
| BE | `8080` |
| DB | `3306` |

---

## 미결 사항

- [ ] 배포 환경 (서버, 클라우드 등)
- [ ] 인증 토큰 저장 방식 (localStorage vs httpOnly cookie)
- [ ] 파일 업로드 필요 시 스토리지 전략
