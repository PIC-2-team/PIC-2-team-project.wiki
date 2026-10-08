# ERD

> 최초 작성: 2026-10-08  
> 가정: 돌봄 제공자(CAREGIVER) 1명이 여러 피돌봄자를 담당

```mermaid
erDiagram
    USER {
        bigint id PK
        string name
        string email
        string password
        enum role "CAREGIVER | GUARDIAN"
        datetime createdAt
    }

    CONSENT {
        bigint id PK
        bigint userId FK
        boolean basicInfo
        boolean sensitiveInfo
        boolean caregiverShare
        boolean marketing
        datetime agreedAt
    }

    CARE_RECIPIENT {
        bigint id PK
        string name
        datetime createdAt
    }

    CAREGIVER_RECIPIENT {
        bigint caregiverId FK
        bigint recipientId FK
    }

    DAILY_RECORD {
        bigint id PK
        bigint careRecipientId FK
        bigint authorId FK
        text content
        enum category "EMOTION | SCHEDULE | HEALTH | OTHER"
        datetime recordedAt
        datetime createdAt
    }

    CARE_INFO {
        bigint id PK
        bigint careRecipientId FK
        enum category "COMMUNICATION | PREFERENCE | LIFESTYLE | HEALTH_MEDICATION | PRECAUTION | EMERGENCY"
        json content
        datetime updatedAt
    }

    USER ||--|| CONSENT : "동의"
    USER ||--o{ CAREGIVER_RECIPIENT : "담당"
    CARE_RECIPIENT ||--o{ CAREGIVER_RECIPIENT : "담당됨"
    CARE_RECIPIENT ||--o{ DAILY_RECORD : "기록됨"
    CARE_RECIPIENT ||--o{ CARE_INFO : "정보"
    USER ||--o{ DAILY_RECORD : "작성"
```

---

## 미결 사항

- [ ] 돌봄 제공자 ↔ 피돌봄자 관계가 1:N인지 N:M인지 확정 필요
- [ ] CARE_INFO.content JSON 스키마를 카테고리별로 분리할지 통합 JSON으로 갈지
- [ ] 이미지/파일 첨부 기록 지원 여부 (DAILY_RECORD 확장)
