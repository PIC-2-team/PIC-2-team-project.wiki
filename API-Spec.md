# API 명세서

> 갱신: 2026-10-09
> 화면 요구 기준: [[User-Flow]], [[Wireframe]], [[PRD]]
> 공통 응답: [[API-Response-Convention]]

이 문서는 화면 흐름에서 필요한 API와 현재 합의된 계약을 연결한다. `확정 계약`은 현재 API Spec에 정의된 경로·필드이고, `초안`은 화면 요구에서 도출했으나 FE·BE가 합의해야 하는 내용이다. 초안은 팀 결정 전 구현 계약으로 사용하지 않는다.

## 공통 규칙

- Base path: `/api`; 요청·응답 본문은 JSON이다.
- 모든 업무 API는 `success/data` 또는 `success/error` envelope를 사용한다.
- 성공 상태: 조회·수정 `200`, 생성 `201`. 오류 상태: `400`, `401`, `403`, `404`, `422`, `500`.
- 경로의 `{id}`, `{recordId}`는 숫자 ID다. 응답은 API-Response-Convention의 페이지네이션 형식을 따른다.
- 날짜·시각은 ISO 8601 형식이다. 날짜 필터는 `YYYY-MM-DD`; 기록 시각은 offset이 포함된 timestamp를 사용한다. 서버의 업무 시간대는 `Asia/Seoul` 기본값이며 운영 시간대 정책은 확인이 필요하다.
- 현재 M1 프로토타입에는 인증·인가가 연결되지 않았다. 인증 이후 모든 당사자 데이터 조회는 로그인 사용자의 역할과 유효한 돌봄 관계를 기준으로 제한해야 한다.

## 화면과 API 범위

| 화면/흐름 | API 범위 | 상태 |
|-----------|----------|------|
| 이용 동의 | `POST /auth/consent` | 경로와 본문 확정, 저장 시점·약관 버전 미정 |
| 역할 선택·가입·로그인 | `POST /auth/login` 등 | login만 정의. 역할별 가입·Google OAuth 계약 미정 |
| 당사자 등록·목록·상세 | `/care-recipients` | GET 경로만 확정. 등록 필드/관계 초안은 아래 참조 |
| 홈 | `/users/me`, 당사자 요약, `/records/today` | 오늘 기록 경로 정의. 사용자·당사자·수정 제안 요약 계약 미정 |
| 생활기록 | `/care-recipients/{id}/records` | 월/일 목록·오늘·생성 정의. 상세·권한별 수정 미정 |
| 돌봄정보 | `/care-recipients/{id}/care-info` | 조회·수정 경로 정의. 내용 스키마 미정 |
| 더보기·돌봄 관계 | 프로필·로그아웃·관계 관리 | 사용자 GET/PATCH와 로그아웃만 정의. 기관·대리인 API 미정 |
| 기관 배정 | 대상자·활동 지원사 고유번호, 시작일 필수·종료일 선택, 배정 알림 | API 미정 |

## Auth

| Method | Endpoint | 설명 | 명세 상태 |
|--------|----------|------|-----------|
| `POST` | `/api/auth/consent` | 이용 동의 제출 | 확정 경로·필드 |
| `POST` | `/api/auth/login` | 이메일·비밀번호 로그인 | 확정 경로·기본 필드 |
| `POST` | `/api/auth/logout` | 로그아웃 | 경로만 정의 |

### `POST /api/auth/consent`

```json
{
  "basicInfo": true,
  "sensitiveInfo": true,
  "caregiverShare": true,
  "marketing": false
}
```

성공 응답은 `200`과 `{ "success": true, "data": null }`이다. Wireframe상 앞의 세 동의는 필수이고 marketing은 선택이다. 필수 검증과 동의 기록을 사용자 계정에 연결하는 시점, 약관 버전 보관은 확정해야 한다.

### `POST /api/auth/login`

요청:

```json
{ "email": "user@example.com", "password": "string" }
```

성공 응답 `200`:

```json
{
  "success": true,
  "data": {
    "accessToken": "string",
    "user": { "id": 1, "name": "김OO", "role": "CAREGIVER" }
  }
}
```

PRD는 JWT와 Google OAuth를 결정했지만, API의 토큰 전달 위치(Authorization header 또는 cookie), refresh, 만료·회수 정책은 정하지 않았다. User-Flow에는 보호자·활동 지원사·기관별 가입 흐름이 있으나 register endpoint와 역할 값이 없다. 이를 정하기 전 인증을 구현하지 않는다.

## User

| Method | Endpoint | 설명 | 명세 상태 |
|--------|----------|------|-----------|
| `GET` | `/api/users/me` | 내 프로필 조회 | 확정 경로·응답 예시 |
| `PATCH` | `/api/users/me` | 프로필 수정 | 경로만 정의; 수정 필드 미정 |

`GET /api/users/me` 성공 응답:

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

현재 API 예시와 백엔드 enum에는 `CAREGIVER`, `GUARDIAN`이 있으나 User-Flow는 돌봄 보호자, 세컨드 보호자, 활동 지원사, 기관을 구분한다. API role과 계정/관계 모델은 팀 합의 전까지 미확정이다.

## CareRecipient (피돌봄자)

| Method | Endpoint | 설명 | 명세 상태 |
|--------|----------|------|-----------|
| `GET` | `/api/care-recipients` | 로그인 사용자가 담당하는 당사자 목록 | 경로만 확정; 응답 필드·권한 미정 |
| `GET` | `/api/care-recipients/{id}` | 당사자 상세 | 경로만 확정; 응답 필드·권한 미정 |
| `POST` | `/api/care-recipients` | 당사자 등록 | Wireframe에서 도출한 초안; 합의 전 |

당사자 등록 화면이 요구하는 필드는 이름, 생년월일, 성별, 복수 장애 유형, 선택 장애 등급이며 당사자 고유번호는 자동 발급된다. 다음 payload의 enum/필수 여부/응답은 초안이다.

```json
// Draft request — enum values and field validation are not agreed
{
  "name": "홍길동",
  "birthDate": "2000-01-01",
  "gender": "남성",
  "disabilityTypes": ["지적 장애", "자폐성 장애"],
  "disabilityGrade": "1급"
}
```

고유번호 형식·노출 범위, 복수 당사자 등록 여부, 생성한 보호자와 당사자의 연결 규칙을 정해야 한다. Wireframe 필드를 그대로 DB/API enum으로 간주하지 않는다.

당사자 및 활동 지원사 목록 카드에는 각각 고유번호를 이름과 함께 표시한다. 최신 Wireframe의 `P-0001`, `S-0001`은 설명용 예시이며 실제 번호 형식과 응답 필드명은 확정하지 않았다.

## DailyRecord (생활기록)

### 경로

| Method | Endpoint | 설명 | 명세 상태 |
|--------|----------|------|-----------|
| `GET` | `/api/care-recipients/{id}/records` | 날짜 또는 월 기준 목록 | 확정 |
| `GET` | `/api/care-recipients/{id}/records/today` | 오늘 기록 | 확정 |
| `POST` | `/api/care-recipients/{id}/records` | 기록 생성 | 확정 |
| `GET` | `/api/care-recipients/{id}/records/{recordId}` | 상세 조회 | Wireframe 요구, 경로 초안 |
| `PATCH` | `/api/care-recipients/{id}/records/{recordId}` | 기록 수정 | 경로만 확정; body·권한 미정 |
| `DELETE` | `/api/care-recipients/{id}/records/{recordId}` | 기록 삭제 | 경로만 확정; 응답·복구 정책 미정 |

### 기록 분류 미결

현재 API Spec과 구현 enum은 `EMOTION`, `SCHEDULE`, `HEALTH`, `OTHER`이다. User-Flow/Wireframe에는 `COMMUNICATION`, `LIFESTYLE`, `MEAL`, `PREFERENCE`, `CHALLENGING_BEHAVIOR`, `HEALTH`, `EMERGENCY`, `OTHER`에 해당하는 기록 흐름이 있고, PRD에는 별도 생활정보 카테고리가 있다. 돌봄정보의 `COMMUNICATION`, `PREFERENCE`, `LIFESTYLE`, `HEALTH_MEDICATION`, `PRECAUTION`, `EMERGENCY`와도 겹친다. 기록 분류와 돌봄정보 분류를 나눌지 통합할지 결정한 뒤 최종 enum을 정한다.

### `GET /api/care-recipients/{id}/records`

Query parameters:

| 이름 | 필수 | 설명 |
|------|------|------|
| `date` | 선택 | 특정 날짜, `YYYY-MM-DD` |
| `year` + `month` | 선택 | 특정 월. 두 값은 함께 전달 |
| `page` | 선택 | 1부터 시작, 기본값 `1` |
| `pageSize` | 선택 | 기본값 `20`, 허용 범위 `1`–`100` |

`date`와 `year/month`는 함께 쓸 수 없다. 성공 응답 `200`:

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "content": "조용한 공간에서 안정된 모습을 보였어요.",
        "category": "EMOTION",
        "recordedAt": "2026-10-08T14:30:00Z"
      }
    ],
    "pagination": { "page": 1, "pageSize": 20, "totalItems": 5, "totalPages": 1 }
  }
}
```

정렬은 `recordedAt` 내림차순, 시각이 같으면 `id` 내림차순이다. FE 달력은 월별 결과를 날짜별로 묶으므로 필요한 월 전체를 받도록 `pageSize`와 페이지 순회 정책을 맞춰야 한다.

### `GET /api/care-recipients/{id}/records/today`

성공 응답 `200`의 `data`는 기록 배열이다. 날짜 경계는 서버 설정 시간대(`Asia/Seoul` 기본값)를 따른다.

```json
{
  "success": true,
  "data": [
    { "id": 1, "content": "외출 전에 미리 알려주니 잘 따라왔어요.", "category": "SCHEDULE", "recordedAt": "2026-10-08T14:15:00Z" }
  ]
}
```

### `POST /api/care-recipients/{id}/records`

요청:

```json
{
  "content": "외출 전에 미리 알려주니 잘 따라왔어요.",
  "category": "SCHEDULE",
  "recordedAt": "2026-10-08T14:15:00Z"
}
```

현재 구현 검증: `content`는 공백만 입력할 수 없고 최대 500자, `category`와 `recordedAt`은 필수다. 성공은 `201`과 생성된 기록을 포함한 공통 envelope다. API의 최종 분류 체계가 합의되면 category 값도 갱신한다.

### 상세·수정·삭제·수정 제안

Wireframe은 기록 상세에서 작성자, 첨부, 수정 이력을 표시한다. User-Flow는 본인 기록은 직접 수정·삭제하고, 활동 지원사는 보호자 작성 기록에 수정 제안을 보내 보호자가 승인/거절하도록 한다. 이에 따라:

- 상세 `GET`, PATCH body, DELETE 응답 코드와 soft/hard delete 및 복구 정책을 정한다.
- 작성자 식별과 권한은 인증·돌봄 관계 모델이 확정된 후 적용한다.
- 수정 제안은 M7 요구다. 생성·목록·승인/거절 경로, payload, 동시 수정, 알림을 별도 계약으로 정한다.
- pin, 미디어 첨부, revision 필드는 Wireframe 요구지만 현재 기록 response에는 없다. 저장 방식 및 응답 포함 여부를 정한 뒤 추가한다.

## CareInfo (돌봄정보)

카테고리 초안: `COMMUNICATION` | `PREFERENCE` | `LIFESTYLE` | `HEALTH_MEDICATION` | `PRECAUTION` | `EMERGENCY`.

| Method | Endpoint | 설명 | 명세 상태 |
|--------|----------|------|-----------|
| `GET` | `/api/care-recipients/{id}/care-info` | 전체 돌봄정보 | 경로 확정; 배열/빈 카테고리 응답 정의 필요 |
| `GET` | `/api/care-recipients/{id}/care-info/{category}` | 카테고리별 조회 | 확정 경로·응답 예시 |
| `PUT` | `/api/care-recipients/{id}/care-info/{category}` | 카테고리별 수정 | 경로만 정의; request body 미정 |

카테고리별 GET 성공 응답 예시:

```json
{
  "success": true,
  "data": {
    "category": "HEALTH_MEDICATION",
    "content": {},
    "updatedAt": "2026-10-08T12:00:00Z"
  }
}
```

Wireframe은 돌봄정보 상단에 pin된 생활기록도 표시한다. 이를 CareInfo 데이터에 복제할지 pin된 record를 함께 반환할지 결정해야 한다. `content` 내부 스키마는 카테고리별 예시와 입력 규칙이 합의될 때 확정한다.

## 후속 화면 흐름 — API 미정

아래는 User-Flow/Wireframe 요구이며 현재 API 경로로 확정하지 않았다. Dev-Schedule에 제안 경로가 있어도 이 문서의 기존 `/care-recipients/{id}/records` 계약과 충돌하면 FE·BE 합의가 우선이다.

| 기능 | 요구 동작 | 결정할 계약 |
|------|----------|-------------|
| 기관/활동 지원사 가입 | 기관 코드 검증, 소속 등록, 기관 코드 발급 | register/OAuth endpoint, 역할 값, 코드 만료·중복 정책 |
| 식별번호 표시 | 당사자 `P-...`, 활동 지원사 `S-...` 번호를 각 목록 카드에 표시 | 번호 형식·발급 주체·조회 응답 필드 |
| 돌봄 관계 관리 | 기관 배정, 시작일 필수·종료일 선택, 즉시 종료, 기관 이전 | 관계 모델, endpoint, 상태 전이, 권한·이력 |
| 기관 배정 알림 | 배정 완료 시 활동 지원사·보호자에게 알림 (Wireframe 기본 체크) | 수신자, 선택 저장, 실패·재시도 정책 |
| 도전행동 기록 요청 | 당사자를 선택하고 그 당사자에게 배정된 활동 지원사를 수신자로 지정; 메시지는 선택 | 수신자 결정 시점, 본문 제약, 상태·알림 endpoint |
| 세컨드 보호자 | 이름·연락처 등록/수정/해제, 부재 시 권한 이전 | 계정 여부, 연락처 검증, 위임 발동 방식 |
| 추가 정보 요청 | 활동 지원사가 기관에 요청을 전달하고 보호자에게 중계 | 요청 상태, 대상·열람 권한, 알림 |
| 알림 | 새 기록, 배정, 수정 제안 및 검토 결과 알림 | 전달 채널, 구독, 재시도와 개인정보 노출 |
| 미디어 업로드 | 사진·영상·음성 첨부와 열람 | multipart/presigned URL, 저장소, 크기·형식·보존 |
| AI 기록 정리 | 텍스트/음성을 정리·분류하고 사용자가 확인 후 저장 | 요청·응답, 공급자, 동의·민감정보 처리, 실패 처리 |
| 접근 이력 | 누가 언제 어떤 정보를 열람/수정했는지 확인 | 기록 범위, 조회 API, 보존 기간 (PRD Should) |

## 문서 불일치와 합의 항목

1. 기록 분류와 돌봄정보 분류를 구분하고 최종 enum을 정한다.
2. User-Flow의 보호자·세컨드 보호자·활동 지원사·기관과 현재 `CAREGIVER`/`GUARDIAN` role의 매핑을 정한다.
3. 당사자 등록의 필드 형식, 장애 유형 enum, 고유번호 생성/노출, 등록자 관계를 정한다.
4. 기록 상세, 수정·삭제 payload/응답, 수정 이력 및 M7 제안 API를 정한다.
5. care-info category별 body, pin 조회 방식, 홈 요약 응답을 정한다.
6. JWT+Google OAuth의 회원가입·토큰 전달·refresh·logout 계약을 정한다.
7. Dev-Schedule의 `/api/records`, `/api/persons` 제안과 본 명세의 `/api/care-recipients/{id}/records` 경로 중 어떤 경로를 유지할지 확인한다.
8. 최신 Wireframe의 식별번호 표시, 선택 종료일, 배정 알림, 기록 요청 수신자 규칙을 데이터 응답·검증에 반영한다.

## 구현 상태 (2026-10-09)

- 구현됨: 기록 월/일 목록, 오늘 목록, 기록 생성. H2 기반 통합 테스트가 있다.
- 라우트만 있고 미구현: auth, user, care-recipient, care-info 조회/수정 stub; record PATCH/DELETE는 `501 NOT_IMPLEMENTED`.
- 프론트 코드 연결: 기록 생성·월별 목록·오늘 기록. 화면 대부분은 아직 mock/static UI이며 이 문서의 후속 흐름을 구현한 상태가 아니다.

## 변경 이력

| 날짜 | 내용 | 작성자 |
|------|------|--------|
| 2026-10-08 | 최초 API 경로·응답 초안 | |
| 2026-10-09 | User-Flow·Wireframe 기준 화면/API 매핑, 계약·초안·미결 구분 | |
