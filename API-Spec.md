# API 명세서

> 기준: PRD, User-Flow, Wireframe, ERD, Architecture, Dev-Schedule, Glossary, API-Response-Convention
> 갱신: 2026-10-09 | 계약 버전: v1

이 페이지는 API 구현 기준이다. 여러 문서의 충돌은 아래 **v1 계약 결정**으로 정리한다. 일정은 Dev-Schedule의 M1~M3를 따른다. M1은 합성 데이터로 동작을 검증하고, 실제 개인정보를 사용하는 배포는 M2 인증·인가 적용 뒤 허용한다.

## v1 계약 결정

1. 당사자 하위 리소스 경로 `/api/care-recipients/{careRecipientId}/...`를 사용한다. Dev-Schedule에 제안된 `/api/persons`, `/api/records`는 사용하지 않는다.
2. 계정 역할은 `GUARDIAN`, `SUPPORT_WORKER`, `INSTITUTION`이다. 세컨드 보호자는 별도 최상위 역할이 아니라 당사자에 연결된 `SECONDARY_GUARDIAN` 위임 관계다.
3. 생활기록은 시간 순 관찰 기록이고, 돌봄정보는 지속적으로 관리하는 안내 정보다. 두 데이터의 카테고리를 별도로 둔다.
4. 보호자는 당사자를 여러 명 등록할 수 있다. 당사자·활동 지원사·기관 코드는 내부 숫자 ID와 별개인 공개용 식별자다.
5. 본인 기록은 작성자가 직접 수정·삭제할 수 있다. 타인 기록 변경은 수정 제안으로 처리하고 보호자가 승인한다. 삭제 기록은 30일 동안 복구할 수 있다.
6. 알림은 v1에서 인앱 알림으로 제공한다. 푸시, 이메일/SMS 및 기록 리마인더는 v1 범위에 넣지 않는다.
7. 이 문서의 문자열 제한, 파일 제한, 초대 만료 시간은 v1 고정값이다. FE 검증과 BE 검증은 같은 값을 사용한다.
8. 한 당사자에게 같은 기간 여러 활동 지원사를 배정할 수 있다. 기관이 도전행동 기록을 요청할 때는 현재 배정된 지원사 한 명을 직접 선택하며, 전체 지원사에게 일괄 전송하지 않는다.

## 공통 규칙

- Base path: `/api`; JSON 요청과 응답은 UTF-8이다.
- API 성공 응답은 `{ "success": true, "data": ... }`, 실패 응답은 `{ "success": false, "error": { "code": "...", "message": "..." } }`다.
- 생성은 `201`, 조회·수정·상태 변경은 `200`을 반환한다. 삭제도 공통 envelope를 위해 `200`과 결과 데이터를 반환한다.
- ID path parameter는 내부 숫자 ID다. 화면·기관 간 식별에 필요한 공개 코드는 별도 필드로 제공한다.
- 페이지네이션은 `page` 1부터 시작, 기본 `pageSize=20`, 최대 `100`이다. 정렬은 기본 최신순, 같은 시각이면 ID 내림차순이다.
- 시각은 UTC ISO 8601 (`Z`)로 반환한다. 날짜만 있는 값은 `YYYY-MM-DD`다. 일/월 필터와 배정 종료일의 날짜 경계는 `Asia/Seoul` 기준이다.
- M2 이후 보호 API는 `Authorization: Bearer {accessToken}`을 사용한다. 권한표에 없는 사용자는 `403 FORBIDDEN`을 받는다.
- M1은 로컬/시연 환경에서 합성 데이터로만 실행한다. 인증 없는 M1 API에 실제 당사자 개인정보를 입력하지 않는다.

## 식별자 및 enum

| 항목 | 형식 |
|------|------|
| 계정 역할 | `GUARDIAN`, `SUPPORT_WORKER`, `INSTITUTION` |
| 세컨드 보호자 관계 | `SECONDARY_GUARDIAN` (계정 역할이 아닌 관계 유형) |
| 당사자 공개 번호 | `P-` + 대문자/숫자 8자 무작위 코드, 예: `P-7K4M2Q9A` |
| 활동 지원사 공개 번호 | `S-` + 대문자/숫자 8자 무작위 코드, 예: `S-3N8C5R2B` |
| 기관 가입 코드 | `AA-999` 형식, 예: `DG-001`; 기관별 고유 |
| 성별 | `FEMALE`, `MALE`, `NOT_SPECIFIED` |
| 장애 유형 | `INTELLECTUAL`, `AUTISM`, `OTHER` |
| 생활기록 카테고리 | `COMMUNICATION`, `LIFESTYLE`, `MEAL`, `PREFERENCE`, `CHALLENGING_BEHAVIOR`, `HEALTH`, `EMERGENCY`, `OTHER` |
| 돌봄정보 카테고리 | `COMMUNICATION`, `PREFERENCE`, `LIFESTYLE`, `HEALTH_MEDICATION`, `PRECAUTION`, `EMERGENCY` |

Wireframe의 `P-0001`, `S-0001`은 화면 예시다. API는 열거 추측을 막기 위해 순차 번호 대신 무작위 공개 코드를 사용한다. 장애 등급은 기관/시점별 표현 차이를 수용하도록 자유 문자열(최대 20자)로 저장한다.

### 생활기록과 돌봄정보 분리

생활기록 카테고리는 날짜가 있는 관찰 기록에 사용한다. 돌봄정보 카테고리는 새 돌봄 제공자가 참고하는 지속 정보에 사용한다. `HEALTH`와 `HEALTH_MEDICATION`, `EMERGENCY`와 `PRECAUTION`은 서로 다른 데이터 목적이므로 각각 별도 코드로 유지한다.

## 권한 정책

| 동작 | GUARDIAN | 위임된 세컨드 보호자 | SUPPORT_WORKER | INSTITUTION |
|------|----------|----------------------|----------------|-------------|
| 당사자 등록·프로필 수정 | 본인 소유 당사자 | 불가 | 불가 | 불가 |
| 당사자 생활기록/돌봄정보 열람 | 연결된 당사자 | 연결된 당사자 | 현재 배정 기간의 당사자 | 연결/배정된 당사자 |
| 생활기록 생성 | 연결된 당사자 | 연결된 당사자 | 현재 배정 기간의 당사자 | 불가 |
| 본인 생활기록 수정·삭제 | 가능 | 가능 | 가능 | 불가 |
| 타인 기록 수정 | 가능 | 가능 | 수정 제안만 | 수정 제안만 |
| 수정 제안 승인/거절 | 가능 | 가능 | 불가 | 불가 |
| 기관/활동 지원사 배정 | 불가 | 불가 | 불가 | 소속 기관 당사자에 가능 |
| 돌봄 관계 종료/기관 이전 | 당사자 소유자 | 불가 | 불가 | 기관 배정만 종료 가능 |
| 접근 이력 조회 | 연결된 당사자 | 연결된 당사자 | 불가 | 불가 |

세컨드 보호자의 권한은 초대가 수락된 동안 해당 당사자에서만 보호자와 동일하다. 활동 지원사는 한 기관에만 소속된다. 당사자는 한 시점에 하나의 기관에만 연결되지만 해당 기관은 여러 활동 지원사를 배정할 수 있다.

## Auth

| Method | Endpoint | 단계 | 설명 |
|--------|----------|------|------|
| `POST` | `/api/auth/consent` | M2 | 가입 전 동의 제출 |
| `POST` | `/api/auth/register` | M2 | 이메일/비밀번호 계정 생성 |
| `POST` | `/api/auth/google` | M2 | Google 로그인 또는 최초 가입 |
| `POST` | `/api/auth/login` | M2 | 이메일/비밀번호 로그인 |
| `POST` | `/api/auth/refresh` | M2 | access token 갱신 |
| `POST` | `/api/auth/logout` | M2 | refresh token 폐기 및 쿠키 삭제 |
| `POST` | `/api/auth/invitations/accept` | M2 | 로그인한 GUARDIAN의 세컨드 보호자 초대 수락 |

### 동의

`POST /api/auth/consent` 요청:

```json
{
  "basicInfo": true,
  "sensitiveInfo": true,
  "caregiverShare": true,
  "marketing": false,
  "termsVersion": "2026-10-09"
}
```

필수 세 항목 중 하나라도 `false`이면 `422 VALIDATION_ERROR`다. 성공 `200`은 30분 유효한 일회용 `consentTicket`을 반환한다. 가입 성공 시 ticket의 동의 내역을 계정에 연결한다. 마케팅 거부는 가입을 막지 않는다.

### 계정 생성 및 Google 로그인

`POST /api/auth/register` 요청:

```json
{
  "name": "김OO",
  "email": "user@example.com",
  "password": "example-password",
  "role": "GUARDIAN",
  "consentTicket": "one-time-ticket"
}
```

비밀번호는 10~72자이며 저장 시 단방향 해시한다. `SUPPORT_WORKER` 가입에는 `organizationCode`가 필수다. `INSTITUTION` 가입에는 `organizationName`이 필수이며 성공 시 기관 코드가 발급된다. 이메일은 계정 간 고유하다.

`POST /api/auth/google`은 `{ "idToken": "...", "role": "GUARDIAN", "consentTicket": "...", "organizationCode": null }`을 받는다. 기존 계정이면 role/기관을 변경하지 않고 로그인한다. 신규 계정은 `role`, 동의 ticket, 활동 지원사인 경우 유효한 기관 코드를 요구한다.

로그인·가입 응답 `200` 또는 `201`:

```json
{
  "success": true,
  "data": {
    "accessToken": "jwt",
    "tokenType": "Bearer",
    "expiresInSeconds": 900,
    "user": { "id": 1, "name": "김OO", "email": "user@example.com", "role": "GUARDIAN" }
  }
}
```

refresh token은 `HttpOnly`, `Secure`, `SameSite=None` 쿠키로만 전달하며 유효기간은 30일이다. access token은 15분이다. `/refresh`는 새 access token과 refresh cookie를 회전 발급한다. 로그아웃은 refresh token을 폐기하고 쿠키를 만료한다.

### 로그인

`POST /api/auth/login` 요청은 `{ "email": "user@example.com", "password": "..." }`이다. 성공 응답은 위 token 응답과 같다. 실패한 자격 증명은 계정 존재 여부를 드러내지 않는 `401 UNAUTHORIZED`다.

## User

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/users/me` | 내 프로필 |
| `PATCH` | `/api/users/me` | 이름/연락처 수정 |
| `PATCH` | `/api/users/me/password` | 비밀번호 변경 |
| `GET` | `/api/users/me/notification-settings` | 알림 설정 조회 |
| `PUT` | `/api/users/me/notification-settings` | 알림 설정 교체 |

프로필 응답은 `id`, `name`, `email`, `role`, `publicCode`, `phone`을 포함한다. 프로필 수정은 `name`(1~50자), `phone`(E.164 형식)을 부분 갱신한다. 비밀번호 변경 요청은 `currentPassword`, `newPassword`를 받으며 새 비밀번호는 10~72자다. Google 전용 계정에는 비밀번호 변경 API를 사용할 수 없다.

알림 설정은 `recordCreated`, `assignmentChanged`, `suggestionReceived`, `informationRequestReceived` boolean으로 구성한다. 기본값은 전부 `true`이며, 알림 전달은 인앱으로 한정한다.

## CareRecipient (당사자)

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/care-recipients` | 내가 접근할 수 있는 당사자 목록 |
| `POST` | `/api/care-recipients` | 당사자 등록; 생성자를 주 보호자로 연결 |
| `GET` | `/api/care-recipients/{careRecipientId}` | 당사자 상세 |
| `PATCH` | `/api/care-recipients/{careRecipientId}` | 당사자 기본정보 수정 |

생성 요청:

```json
{
  "name": "홍길동",
  "birthDate": "2000-01-01",
  "gender": "MALE",
  "disabilityTypes": ["INTELLECTUAL", "OTHER"],
  "otherDisabilityType": "발달 관련 기타 유형",
  "disabilityGrade": "1급"
}
```

`name`(필수, 1~50자), `birthDate`(필수, 과거 날짜), `gender`(선택), `disabilityTypes`(1~3개), `disabilityGrade`(선택, 20자 이하)가 규칙이다. `OTHER`를 선택한 경우 `otherDisabilityType`(1~50자)이 필수다. 응답에는 숫자 `id`와 공개 `careRecipientNumber`가 포함된다. 한 주 보호자는 당사자를 여러 명 등록할 수 있다.

상세/목록 응답 필드는 `id`, `careRecipientNumber`, `name`, `birthDate`, `gender`, `disabilityTypes`, `otherDisabilityType`, `disabilityGrade`, `createdAt`이다. 당사자 삭제 API는 제공하지 않고 관계 종료 및 계정 데이터 삭제 절차로 처리한다.

## Organization 및 돌봄 관계

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/organizations/me` | 기관 프로필·기관 코드 조회 |
| `GET` | `/api/organizations/me/members` | 소속 활동 지원사 목록 |
| `POST` | `/api/organizations/me/recipient-links` | 기관과 당사자 연결 |
| `POST` | `/api/care-recipients/{careRecipientId}/organization-link-requests/{requestId}/accept` | 기관 연결 승인 |
| `POST` | `/api/care-recipients/{careRecipientId}/organization-link-requests/{requestId}/reject` | 기관 연결 거절 |
| `GET` | `/api/care-recipients/{careRecipientId}/assignments` | 현재/과거 배정 조회 |
| `POST` | `/api/organizations/me/assignments` | 활동 지원사 배정 |
| `PATCH` | `/api/care-assignments/{assignmentId}` | 배정 종료일 변경 |
| `DELETE` | `/api/care-assignments/{assignmentId}` | 즉시 배정 종료 |
| `POST` | `/api/care-recipients/{careRecipientId}/institution-transfer` | 기관 이전 |
| `PUT` | `/api/care-recipients/{careRecipientId}/secondary-guardian` | 세컨드 보호자 초대/교체 |
| `DELETE` | `/api/care-recipients/{careRecipientId}/secondary-guardian` | 세컨드 보호자 해제 |

기관-당사자 연결 요청은 `{ "careRecipientNumber": "P-7K4M2Q9A" }`이다. 요청은 `PENDING` 상태로 생성되고 보호자에게 인앱 알림을 보낸다. 주 보호자가 수락해야 기관과 당사자가 연결된다. 한 당사자에는 동시에 한 기관만 연결할 수 있다. 새 기관으로의 이전은 아래 기관 이전 API를 사용한다. 연결된 당사자는 해당 기관 소속의 보호자와 기관 사용자만 관리한다.

배정 요청:

```json
{
  "careRecipientId": 12,
  "supportWorkerId": 34,
  "startDate": "2026-10-15",
  "endDate": null,
  "notify": true
}
```

시작일은 필수, 종료일은 선택이며 `null`이면 종료 전까지 유효하다. 종료일은 시작일보다 앞설 수 없다. 배정 종료일은 해당 날짜의 23:59:59 (Asia/Seoul)까지 권한이 유효하다. `notify` 기본값은 `true`이며 활동 지원사와 보호자에게 인앱 알림을 보낸다. 종료 `DELETE`는 `endedAt`을 기록하고 즉시 접근을 회수한다.

기관 이전은 `{ "organizationCode": "DG-001" }`을 받는다. 요청 성공 시 기존 기관의 모든 배정을 종료하고 새 기관에 당사자를 연결한다. 새 기관은 활동 지원사를 다시 배정한다.

세컨드 보호자 요청은 `{ "name": "김OO", "email": "second@example.com", "phone": "+821012345678" }`이다. 이메일 초대 링크는 24시간 유효하고 수락 전에는 데이터 접근 권한이 없다. 초대받은 사람은 먼저 `GUARDIAN` 계정을 생성한 뒤 인증된 상태에서 `POST /api/auth/invitations/accept`에 `{ "invitationToken": "..." }`을 보낸다. 초대 이메일과 로그인 계정 이메일이 일치해야 한다. 활성 위임은 당사자당 한 명이다.

## DailyRecord (생활기록)

### 경로

| Method | Endpoint | 단계 | 설명 |
|--------|----------|------|------|
| `GET` | `/api/care-recipients/{careRecipientId}/records` | M1 | 날짜/월 목록 |
| `GET` | `/api/care-recipients/{careRecipientId}/records/today` | M1 | 오늘 목록 |
| `POST` | `/api/care-recipients/{careRecipientId}/records` | M1 | 기록 생성 |
| `GET` | `/api/care-recipients/{careRecipientId}/records/{recordId}` | M1 | 상세 조회 |
| `PATCH` | `/api/care-recipients/{careRecipientId}/records/{recordId}` | M1 | 기록 수정 |
| `DELETE` | `/api/care-recipients/{careRecipientId}/records/{recordId}` | M1 | 휴지통으로 이동 |
| `POST` | `/api/care-recipients/{careRecipientId}/records/{recordId}/restore` | M1 | 삭제 복구 |
| `GET` | `/api/care-recipients/{careRecipientId}/records/{recordId}/revisions` | M1 | 수정 이력 |
| `PATCH` | `/api/care-recipients/{careRecipientId}/records/{recordId}/pin` | M1 | 중요 정보 고정/해제 |

### 목록 조회

`GET .../records` query:

| 이름 | 규칙 |
|------|------|
| `date` | `YYYY-MM-DD`; 단일 날짜 조회 |
| `year`, `month` | 함께 전달; 해당 월 조회 |
| `page`, `pageSize` | 공통 페이지네이션 규칙 |

`date`와 `year/month`는 동시에 전달하지 않는다. 성공 `200`의 `data`는 `{ "items": [record], "pagination": {...} }`다. 삭제된 기록은 기본 목록에서 제외한다. `today`는 한국 시간 기준 오늘의 기록 배열을 반환한다.

### 기록 생성·응답

요청:

```json
{
  "content": "조용한 공간에서 안정된 모습을 보였어요.",
  "category": "PREFERENCE",
  "recordedAt": "2026-10-08T14:30:00Z",
  "mediaIds": []
}
```

`content`는 trim 후 1~500자, `category`와 ISO timestamp는 필수, `mediaIds`는 선택이며 최대 5개다. `recordRequestId`는 해당 기록 요청에 대한 응답 기록일 때 선택한다. 지정하면 요청의 수신 지원사·당사자·상태가 일치해야 하며, 카테고리는 `CHALLENGING_BEHAVIOR`여야 한다. 기록 저장과 요청을 `COMPLETED`로 바꾸는 작업을 한 트랜잭션으로 처리한다. 생성 성공은 `201`이다. `record` 응답은 `id`, `careRecipientId`, `author`(id/name/role/publicCode), `content`, `category`, `recordedAt`, `createdAt`, `updatedAt`, `pinned`, `media[]`를 포함한다.

### 수정·삭제·복구

PATCH body는 아래 필드 중 하나 이상을 받는다. 수정 전 상태를 revision으로 저장한다.

```json
{ "content": "수정된 내용", "category": "COMMUNICATION", "recordedAt": "2026-10-08T15:00:00Z" }
```

작성자는 본인 기록을 수정·삭제할 수 있다. 보호자/위임된 세컨드 보호자는 연결된 당사자의 기록을 수정·삭제할 수 있다. 활동 지원사/기관은 본인 기록만 직접 수정·삭제한다. 다른 작성자의 기록을 바꾸려면 수정 제안을 사용한다.

DELETE는 soft delete이며 `deletedAt`과 `restoreUntil`(삭제 시각 + 30일)을 반환한다. 작성자 또는 보호자는 기간 내 복구할 수 있다. 30일이 지나면 기록, 연결 미디어, 해당 기록의 revision을 영구 삭제한다. 삭제되지 않은 기록의 revision은 1년 보관한다. 복구는 `POST .../restore`로 수행한다.

### 수정 제안

| Method | Endpoint | 단계 | 설명 |
|--------|----------|------|------|
| `POST` | `/api/care-recipients/{careRecipientId}/records/{recordId}/suggestions` | M2 | 타인 기록 수정 제안 |
| `GET` | `/api/care-recipients/{careRecipientId}/record-suggestions` | M2 | 보호자 미검토 제안 목록 |
| `POST` | `/api/care-recipients/{careRecipientId}/record-suggestions/{suggestionId}/decision` | M2 | 승인/거절 |

제안 요청은 `{ "content": "제안 본문", "category": "PREFERENCE", "reason": "추가 관찰 내용" }`이며 `content` 필수, `reason` 선택이다. 상태는 `PENDING`, `APPROVED`, `REJECTED`다. 승인 시 제안 내용을 기록에 적용하고 revision을 생성한다. 대상 기록이 제안 이후 수정됐으면 `409 CONFLICT`로 거절하며 제안자는 새 제안을 작성한다. 승인/거절은 보호자 또는 위임된 세컨드 보호자만 가능하다.

### 핀

`PATCH .../records/{recordId}/pin` 요청은 `{ "pinned": true }` 또는 `false`다. 한 당사자당 고정 개수 제한은 두지 않는다. 핀된 기록은 돌봄정보 응답의 `pinnedRecords`에 최신 기록순으로 포함한다.

## CareInfo (돌봄정보)

카테고리는 `COMMUNICATION`, `PREFERENCE`, `LIFESTYLE`, `HEALTH_MEDICATION`, `PRECAUTION`, `EMERGENCY`다. 각 카테고리는 한 개의 자유 서술 본문(`content`, 0~3000자)으로 관리한다. 기록 분류와 달리 식습관/관찰 일지는 DailyRecord에 둔다.

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/care-recipients/{careRecipientId}/care-info` | 전체 카테고리와 핀 목록 |
| `GET` | `/api/care-recipients/{careRecipientId}/care-info/{category}` | 카테고리 조회 |
| `PUT` | `/api/care-recipients/{careRecipientId}/care-info/{category}` | 본문 전체 교체 |

PUT body는 `{ "content": "갑작스러운 소리에 민감하게 반응할 수 있습니다." }`다. 빈 문자열은 해당 카테고리 내용을 비운다. PUT은 보호자/위임된 세컨드 보호자만 수행한다. 전체 GET 응답은 `data.categories[]`(category/content/updatedAt)와 `data.pinnedRecords[]`를 포함한다.

## Media (미디어)

| Method | Endpoint | 설명 | 단계 |
|--------|----------|------|------|
| `POST` | `/api/care-recipients/{careRecipientId}/media` | 파일 업로드 | M3 |
| `GET` | `/api/care-recipients/{careRecipientId}/media/{mediaId}/download-url` | 5분 유효 다운로드 URL 발급 | M3 |
| `DELETE` | `/api/care-recipients/{careRecipientId}/media/{mediaId}` | 미디어 삭제 | M3 |

업로드는 `multipart/form-data`의 `file` 필드를 사용한다. 허용 형식은 JPEG, PNG, WebP, MP4, MP3, M4A, WAV, WebM이고 파일당 최대 50MB, 기록당 최대 5개다. 성공 `201`은 `mediaId`, `fileName`, `mediaType`, `sizeBytes`를 반환한다. 미디어는 같은 당사자의 기록에만 연결할 수 있다. 저장소 구현은 개발에서 로컬, 운영에서 S3 호환 private bucket을 사용하며 API 응답은 provider에 종속되지 않는다. 다운로드는 권한 확인 후 5분 signed URL을 발급한다.

## AI Record Draft (AI 기록 정리)

| Method | Endpoint | 단계 | 설명 |
|--------|----------|------|------|
| `POST` | `/api/ai/record-drafts` | M3 | 텍스트/음성 입력을 기록 초안으로 정리 |

텍스트 요청은 `{ "inputType": "TEXT", "text": "오늘 음악을 들으니 편안해했어요." }`, 음성 요청은 `{ "inputType": "AUDIO", "mediaId": 8 }`이다. 입력은 둘 중 하나만 허용한다. 텍스트는 1~3000자, 음성은 Media에 업로드된 최대 10분 파일이다. 응답은 `{ "draftId": "...", "transcript": "...", "content": "...", "category": "PREFERENCE" }`다. 초안은 저장되지 않으며 사용자가 검토·수정한 뒤 DailyRecord 생성 API를 호출한다. AI에는 민감정보 동의가 있는 당사자 정보만 전송한다.

## InformationRequest (추가 정보 요청)

| Method | Endpoint | 설명 | 단계 |
|--------|----------|------|------|
| `POST` | `/api/care-recipients/{careRecipientId}/information-requests` | 활동 지원사가 기관에 요청 | M2 |
| `GET` | `/api/organizations/me/information-requests` | 기관 요청함 조회 | M2 |
| `POST` | `/api/organizations/me/information-requests/{requestId}/forward` | 기관이 보호자에게 전달 | M2 |
| `POST` | `/api/care-recipients/{careRecipientId}/information-requests/{requestId}/reply` | 보호자 답변 | M2 |
| `POST` | `/api/organizations/me/information-requests/{requestId}/close` | 기관이 요청 종료 | M2 |

요청 body는 `{ "message": "복약 시간을 확인 부탁드립니다." }`이며 1~1000자다. 상태는 `SUBMITTED`, `FORWARDED`, `ANSWERED`, `CLOSED`다. 기관 전달은 `SUBMITTED`를 `FORWARDED`로, 보호자 답변은 `ANSWERED`로, 기관 종료는 `CLOSED`로 바꾼다. 전달/답변 시 요청자, 기관 담당자, 연결된 보호자에게 인앱 알림을 보낸다.

## RecordRequest (생활기록 작성 요청)

기관이 당사자에게 현재 배정된 활동 지원사 한 명을 지정해 기록 작성을 요청한다. 이 흐름은 기관이 보호자에게 추가 돌봄정보를 묻는 `InformationRequest`와 별개다.

| Method | Endpoint | 설명 | 단계 |
|--------|----------|------|------|
| `POST` | `/api/care-recipients/{careRecipientId}/record-requests` | 기관이 배정 지원사 한 명에게 기록 요청 | M2 |
| `GET` | `/api/care-recipients/{careRecipientId}/record-requests` | 기관의 당사자별 요청 내역 | M2 |
| `GET` | `/api/record-requests` | 활동 지원사의 내 요청함 | M2 |
| `POST` | `/api/record-requests/{requestId}/cancel` | 요청 기관이 미완료 요청 취소 | M2 |

생성 요청은 `{ "supportWorkerId": 34, "message": "특정 상황의 도전행동 기록을 남겨주세요." }`다. `supportWorkerId`는 필수이고, `message`는 선택(최대 1000자)이다. 요청은 `CHALLENGING_BEHAVIOR` 카테고리 기록을 요구한다. 서버는 요청 시점에 해당 지원사가 같은 기관 소속이며 당사자에 유효하게 배정되어 있는지 확인한다. 유효 지원사가 한 명이어도 클라이언트가 그 ID를 전달한다. 배정이 없거나 선택한 배정이 종료됐으면 `409 CONFLICT`다.

요청 상태는 `OPEN`, `COMPLETED`, `CANCELLED`다. 응답 필드는 `id`, `careRecipientId`, `supportWorker`(id/name/publicCode), `requestedBy`(id/name), `message`, `status`, `createdAt`, `completedRecordId`다. 목록은 공통 페이지네이션을 따른다. 생성 성공 시 지원사에게 인앱 알림을 보낸다. 지원사가 해당 `recordRequestId`를 넣고 `CHALLENGING_BEHAVIOR` 카테고리로 생활기록을 생성하면 기록 저장과 요청 완료를 한 트랜잭션으로 처리한다. 기관은 본인 기관의 요청만 조회·취소할 수 있고, 활동 지원사는 자신에게 온 요청만 조회할 수 있다. 이미 완료되거나 취소된 요청은 취소할 수 없다(`409 CONFLICT`).

## Notification (인앱 알림)

| Method | Endpoint | 설명 | 단계 |
|--------|----------|------|------|
| `GET` | `/api/notifications` | 내 알림 목록 | M2 |
| `PATCH` | `/api/notifications/{notificationId}` | 읽음 상태 변경 | M2 |

이벤트 종류는 `RECORD_CREATED`, `ASSIGNMENT_CHANGED`, `SUGGESTION_RECEIVED`, `SUGGESTION_DECIDED`, `INFORMATION_REQUEST_RECEIVED`다. PATCH body는 `{ "read": true }`다. v1 알림 채널은 앱 내 알림함과 화면 배지이며 푸시·SMS·이메일은 보내지 않는다.

## AccessLog (접근 이력)

| Method | Endpoint | 설명 | 단계 |
|--------|----------|------|------|
| `GET` | `/api/care-recipients/{careRecipientId}/access-logs` | 보호자/위임자 접근 이력 | M3 |

성공한 사용자 열람·생성·수정·삭제 이벤트를 기록한다. 조회 응답은 `actor`(name/role), `action`, `resourceType`, `resourceId`, `occurredAt`을 포함하며 최신순 페이지네이션한다. 비밀번호, token, 본문, 민감정보 값은 로그에 저장하지 않는다. 보관 기간은 1년이다.

## HTTP 오류

| HTTP | code | 사용 상황 |
|------|------|----------|
| `400` | `VALIDATION_ERROR` | query/filter 형식 오류 |
| `401` | `UNAUTHORIZED` | 인증 정보 없음/만료/오류 |
| `403` | `FORBIDDEN` | 역할 또는 관계 권한 없음 |
| `404` | `NOT_FOUND` | 대상 리소스 없음 또는 접근 가능한 관계 없음 |
| `409` | `CONFLICT` | 중복 이메일/코드, 오래된 수정 제안, 이미 종료된 관계 |
| `413` | `PAYLOAD_TOO_LARGE` | 파일 한도 초과 |
| `415` | `UNSUPPORTED_MEDIA_TYPE` | 허용하지 않는 파일 형식 |
| `422` | `VALIDATION_ERROR` | 필수 필드·enum·길이 검증 실패 |
| `500` | `INTERNAL_ERROR` | 처리되지 않은 서버 오류 |

모든 오류는 API-Response-Convention의 error envelope를 사용한다. 리소스 존재 여부로 타 사용자/당사자 정보를 노출하지 않도록 권한 없는 리소스는 `404`로 응답한다.

## 단계별 구현 계약

| 단계 | 포함 API |
|------|----------|
| M1 | 당사자 등록/조회, 생활기록 CRUD·복구·이력·핀, 돌봄정보 조회/수정; 개발·시연 합성 데이터 |
| M2 | 계정/동의/Google OAuth/JWT, 역할 인가, 기관/관계/위임, 수정 제안, 추가 정보 요청, 인앱 알림 |
| M3 | 미디어 업로드, AI 초안, 접근 이력 |

## 변경 이력

| 날짜 | 내용 | 작성자 |
|------|------|--------|
| 2026-10-08 | 최초 API 경로·응답 초안 | |
| 2026-10-09 | 프로젝트 전체 문서 기준 v1 API 계약 재정리 및 M1~M3 범위 확정 | Codex |
