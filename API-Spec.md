# API 명세서

> 응답 포맷 공통 규칙 → [[API-Response-Convention]]  
> 최초 작성: 2026-10-08

---

## Auth

| Method | Endpoint | 설명 |
|--------|----------|------|
| `POST` | `/api/auth/consent` | 이용동의 |
| `POST` | `/api/auth/login` | 로그인 |
| `POST` | `/api/auth/logout` | 로그아웃 |

### POST /api/auth/consent
```json
// Request
{
  "basicInfo": true,
  "sensitiveInfo": true,
  "caregiverShare": true,
  "marketing": false
}

// Response 200
{ "success": true, "data": null }
```

### POST /api/auth/login
```json
// Request
{ "email": "user@example.com", "password": "string" }

// Response 200
{
  "success": true,
  "data": {
    "accessToken": "string",
    "user": { "id": 1, "name": "김OO", "role": "CAREGIVER" }
  }
}
```

---

## User

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/users/me` | 내 프로필 조회 |
| `PATCH` | `/api/users/me` | 프로필 수정 |

### GET /api/users/me
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "김OO",
    "email": "user@example.com",
    "role": "CAREGIVER"
  }
}
```

---

## CareRecipient (피돌봄자)

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/care-recipients` | 담당 피돌봄자 목록 |
| `GET` | `/api/care-recipients/:id` | 피돌봄자 상세 |

---

## DailyRecord (생활기록)

카테고리: `EMOTION` | `SCHEDULE` | `HEALTH` | `OTHER`

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/care-recipients/:id/records` | 기록 목록 (날짜 필터) |
| `GET` | `/api/care-recipients/:id/records/today` | 오늘 기록 |
| `POST` | `/api/care-recipients/:id/records` | 기록 추가 |
| `PATCH` | `/api/care-recipients/:id/records/:recordId` | 기록 수정 |
| `DELETE` | `/api/care-recipients/:id/records/:recordId` | 기록 삭제 |

### GET /api/care-recipients/:id/records
```
Query: ?date=2026-10-08   (특정 날짜)
       ?year=2026&month=10 (월별 전체)
```
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "content": "조용한 공간에서 안정된 모습을 보였어요.",
        "category": "EMOTION",
        "recordedAt": "2026-10-08T10:30:00Z"
      }
    ],
    "pagination": { "page": 1, "pageSize": 20, "totalItems": 5, "totalPages": 1 }
  }
}
```

### POST /api/care-recipients/:id/records
```json
// Request
{
  "content": "외출 전에 미리 알려주니 잘 따라왔어요.",
  "category": "SCHEDULE",
  "recordedAt": "2026-10-08T14:15:00Z"
}
```

---

## CareInfo (돌봄정보)

카테고리: `COMMUNICATION` | `PREFERENCE` | `LIFESTYLE` | `HEALTH_MEDICATION` | `PRECAUTION` | `EMERGENCY`

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/care-recipients/:id/care-info` | 전체 돌봄정보 |
| `GET` | `/api/care-recipients/:id/care-info/:category` | 카테고리별 조회 |
| `PUT` | `/api/care-recipients/:id/care-info/:category` | 카테고리별 수정 |

### GET /api/care-recipients/:id/care-info/:category
```json
{
  "success": true,
  "data": {
    "category": "HEALTH_MEDICATION",
    "content": { },
    "updatedAt": "2026-10-08T12:00:00Z"
  }
}
```

---

## 미결 사항

- [ ] 인증 방식 확정 (JWT 헤더 vs 쿠키)
- [ ] 회원가입 플로우 상세 (소셜 로그인 여부)
- [ ] 돌봄정보 각 카테고리 내부 필드 구조
- [ ] 돌봄 제공자 ↔ 피돌봄자 다대다 여부
