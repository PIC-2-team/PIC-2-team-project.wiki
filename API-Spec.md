# API 명세서

> 기준: [[PRD]], [[User-Flow]], [[Wireframe]], [[Glossary]], [[ERD]], [[Architecture]], [[Dev-Schedule]]
> 공통 성공·오류 응답과 페이지 형식: [[API-Response-Convention]]
> 상태: 팀 최종 검토용 v1 구현 목표 계약. 표의 M1~M3는 개발 순서이며 구현 완료 표시가 아니다.

## 1. 공통 계약

| 항목 | v1 규칙 |
|------|---------|
| 경로·본문 | Base path `/api`; JSON UTF-8. 파일 업로드만 `multipart/form-data`. |
| 응답 | 성공 `{ "success": true, "data": ... }`, 오류 `{ "success": false, "error": { "code": "...", "message": "..." } }`. 생성 `201`, 나머지 성공 `200`. |
| 인증 | M2부터 보호 API는 `Authorization: Bearer {accessToken}`; 만료 15분. Refresh token은 30일 유효한 `HttpOnly; Secure; SameSite=None` 쿠키로 회전·폐기. |
| 식별자 | URL의 ID는 내부 숫자 ID. 당사자 `P-` + 무작위 대문자·숫자 8자, 지원사 `S-` + 8자, 기관 코드는 `AA-999` 형식. 와이어프레임의 `P-0001`·`S-0001`은 화면 예시. |
| 날짜·목록 | 시각 입력은 시간대 포함 ISO 8601, 응답은 UTC ISO 8601(`Z`), 날짜는 `YYYY-MM-DD`. 오늘·월별 조회와 배정 기간은 `Asia/Seoul` 기준. `page`는 1부터, `pageSize` 기본 20·최대 100, 기본 정렬 최신순·동률이면 ID 역순. |
| 재시도 | 배정 생성·도전행동 기록 요청 생성에는 `Idempotency-Key` 헤더 필수. 같은 키와 같은 요청을 24시간 안에 재전송하면 최초 결과, 같은 키로 다른 본문을 보내면 `409`를 반환한다. |
| 오류 | 형식 `400`, 미인증 `401`, 권한 `403`, 없거나 타인 소유인 리소스 `404`, 상태 충돌 `409`, 크기 초과 `413`, 파일 형식 `415`, 필드 검증 `422`, 서버 오류 `500`. |
| 시연 | M1 인증 없는 로컬·시연 환경에는 합성 데이터만 사용한다. 실제 개인정보 사용은 M2 인증·인가 이후에 허용한다. |
| 문서 간 경로 차이 | 기존 개발 일정의 `/api/persons`, `/api/records` 대신 이 문서의 `/api/care-recipients/{careRecipientId}/...`를 v1 경로로 사용한다. 기존 ERD의 `CAREGIVER/GUARDIAN` 및 4개 기록 분류 대신 아래 역할·분류를 사용한다. |

### 역할·관계

| 주체 | 열람·작성 | 관리·제한 |
|------|-----------|-----------|
| 주 보호자 `GUARDIAN` | 본인 당사자의 기록·돌봄정보 열람·작성·수정·삭제 | 당사자 등록·프로필, 기관 연결·이전, 배정 종료, 세컨드 보호자 지정, 수정 제안 승인 |
| 세컨드 보호자 | `GUARDIAN` 계정의 당사자별 `ACTIVE` 위임 동안 주 보호자와 동일한 기록·돌봄정보 권한 | 프로필·기관·배정·위임 관계 변경 불가. 초대 수락만으로는 접근 불가 |
| 활동 지원사 `SUPPORT_WORKER` | 현재 배정 기간의 당사자 열람·기록 작성; 본인 기록 수정·삭제 | 기관 한 곳에 소속. 타인 기록은 수정 제안만 가능. 배정 종료 즉시 접근 회수 |
| 기관 `INSTITUTION` | 연결된 당사자 열람·수정 제안·기록 요청·정보 요청 중계 | 소속 지원사·배정 관리. 생활기록 직접 작성 불가 |

- 한 보호자는 당사자를 여러 명 등록할 수 있다. 당사자는 동시에 기관 한 곳에만 연결되며, 그 기관의 지원사 여러 명을 같은 기간에 배정할 수 있다.
- 세컨드 보호자의 `ACTIVE` 전환은 주 보호자가 부재 전에 직접 설정한다. 부재 여부를 자동 추정하지 않는다.
- 생활기록은 날짜가 있는 관찰 기록, 돌봄정보는 지속 관리하는 안내다. 두 카테고리 목록은 별개다.

### 공통 데이터

| 데이터 | 필드·값 |
|--------|---------|
| 성별 | `FEMALE`, `MALE`, `NOT_SPECIFIED` |
| 장애 유형 | `INTELLECTUAL`, `AUTISM`, `OTHER`(복수 선택); `OTHER`이면 `otherDisabilityType` 필수 |
| 생활기록 분류 | `COMMUNICATION`, `LIFESTYLE`, `MEAL`, `PREFERENCE`, `CHALLENGING_BEHAVIOR`, `HEALTH`, `EMERGENCY`, `OTHER` |
| 돌봄정보 분류 | `COMMUNICATION`, `PREFERENCE`, `LIFESTYLE`, `HEALTH_MEDICATION`, `PRECAUTION`, `EMERGENCY` |
| 기록 응답 | `id`, `careRecipientId`, `author`(`id/name/role/publicCode`), `content`, `category`, `recordedAt`, `createdAt`, `updatedAt`, `pinned`, `media[]` |
| 당사자 응답 | `id`, `careRecipientNumber`, `name`, `birthDate`, `gender`, `disabilityTypes`, `otherDisabilityType`, `disabilityGrade`, `latestRecordAt`, `createdAt` |
| 목록 응답 | `data.items[]`, `data.pagination`(`page/pageSize/totalItems/totalPages`) |

## 2. 인증·내 정보 (M2)

| Method | Endpoint | 요청 핵심 | 성공 `data`·규칙 |
|--------|----------|-----------|-------------------|
| `POST` | `/api/auth/consent` | `basicInfo`, `sensitiveInfo`, `caregiverShare`=`true`; `marketing` 선택; `termsVersion` | 30분 유효한 일회용 `consentTicket`. 필수 동의 거부는 `422`. |
| `POST` | `/api/auth/register` | `name`, `email`, `password`, `role`, `consentTicket`; 지원사는 `organizationCode`, 기관은 `organizationName` 추가 | 계정과 기관/소속 생성, `201` + 로그인 응답. 이메일 고유; 비밀번호 10~72자·단방향 해시. |
| `POST` | `/api/auth/google` | `idToken`; 신규 가입만 `role`, `consentTicket`, 역할별 기관 정보 | 기존 계정은 로그인 `200`, 신규는 가입 `201`. 기존 역할·기관은 변경하지 않음. |
| `POST` | `/api/auth/login` | `email`, `password` | `accessToken`, `tokenType=Bearer`, `expiresInSeconds=900`, `user`(`id/name/email/role`). 로그인 실패는 계정 존재를 숨기는 `401`. |
| `POST` | `/api/auth/refresh` | Refresh 쿠키 | 새 access token과 refresh 쿠키. |
| `POST` | `/api/auth/logout` | Refresh 쿠키 | 토큰 폐기·쿠키 만료; `{ "loggedOut": true }`. |
| `POST` | `/api/auth/invitations/accept` | 로그인한 보호자의 `invitationToken` | 초대 이메일=로그인 이메일이면 세컨드 보호자 상태 `READY`; 24시간 만료. |
| `GET` | `/api/users/me` | 없음 | `id/name/email/role/phone/publicCode/organization`. |
| `PATCH` | `/api/users/me` | `name`(1~50자), `phone`(E.164) 중 하나 이상 | 갱신된 프로필. |
| `PATCH` | `/api/users/me/password` | `currentPassword`, `newPassword`(10~72자) | `{ "changed": true }`; 이메일 가입 계정만 가능. |
| `GET`·`PUT` | `/api/users/me/notification-settings` | PUT: `recordCreated`, `recordUpdated`, `assignmentChanged`, `suggestionReceived`, `informationRequestReceived`, `recordRequestReceived` | 여섯 boolean 설정; 기본값 모두 `true`. |

## 3. 당사자·기관·돌봄 관계

| 단계 | Method | Endpoint | 요청 핵심 | 성공 `data`·권한 |
|------|--------|----------|-----------|-------------------|
| M1 | `GET` | `/api/care-recipients` | `query` 선택(이름·공개 번호), `page`, `pageSize` | 접근 가능한 당사자 목록. 기관은 연결, 지원사는 유효 배정된 당사자만 조회. |
| M1 | `POST` | `/api/care-recipients` | 필수: `name`(1~50자), `birthDate`, `disabilityTypes`(1~3개). 선택: `gender`, `disabilityGrade`(최대 20자). `OTHER`면 `otherDisabilityType` 필수 | `201` 당사자; 생성자를 주 보호자로 연결하고 공개 번호 발급. |
| M1 | `GET` | `/api/care-recipients/{careRecipientId}` | 없음 | 당사자 상세. |
| M1 | `PATCH` | `/api/care-recipients/{careRecipientId}` | 등록 필드 중 하나 이상 | 갱신된 상세; 주 보호자만. |
| M2 | `GET` | `/api/organizations/me` | 없음 | 기관 `id/name/organizationCode`. 기관 계정만. |
| M2 | `GET` | `/api/organizations/me/members` | `query` 선택(이름·지원사 공개 번호), `page/pageSize` | `id/name/publicCode/status/assignedRecipientCount` 목록. 기관만. |
| M2 | `PATCH` | `/api/organizations/me/members/{memberId}` | `status=ACTIVE` 또는 `INACTIVE` | 소속 지원사 활성화·중지. 중지 시 진행 중 배정 종료·접근 회수. 기관만. |
| M2 | `POST` | `/api/organizations/me/recipient-links` | `careRecipientNumber` | `201` 연결 요청 `id/status=PENDING`; 주 보호자에게 알림. 이미 연결된 당사자는 `409`. |
| M2 | `GET` | `/api/care-recipients/{careRecipientId}/organization-link-requests` | `status` 선택 | 주 보호자의 연결 요청 목록. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/organization-link-requests/{requestId}/accept` | 없음 | `status=ACCEPTED`; 주 보호자만. 기관 연결 생성. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/organization-link-requests/{requestId}/reject` | 없음 | `status=REJECTED`; 주 보호자만. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/institution-transfer` | `organizationCode` | 새 기관으로 즉시 이전, 기존 배정 종료·권한 회수; 주 보호자만. 미처리 정보 요청은 `CLOSED`, 기록 요청은 `CANCELLED`. |
| M2 | `GET` | `/api/care-recipients/{careRecipientId}/assignments` | `activeOnly` 선택, `page/pageSize` | `id`, 지원사(`id/name/publicCode`), 기관, `startDate/endDate/endedAt` 목록. |
| M2 | `POST` | `/api/organizations/me/assignments` | `careRecipientId`, `supportWorkerId`, `startDate` 필수; `endDate` 선택; `notify` 기본 `true` | `201` 배정; 해당 기관의 활성 지원사만 가능. 종료일은 시작일 이상, `null`이면 직접 종료할 때까지 유효. |
| M2 | `PATCH` | `/api/care-assignments/{assignmentId}` | `endDate`(날짜 또는 `null`) | 갱신된 배정; 기관만. 종료일은 한국 시간 해당 날짜까지 유효. |
| M2 | `DELETE` | `/api/care-assignments/{assignmentId}` | 없음 | `endedAt`; 기관 또는 주 보호자가 즉시 종료, 접근 회수. |
| M2 | `GET` | `/api/care-recipients/{careRecipientId}/secondary-guardian` | 없음 | 초대받은 사람·상태(`INVITED/READY/ACTIVE`)·만료시각; 주 보호자만. |
| M2 | `PUT` | `/api/care-recipients/{careRecipientId}/secondary-guardian` | `name`, `email`, `phone` | 초대/교체, `status=INVITED`; 초대 링크 24시간 유효. 주 보호자만, 기존 위임 즉시 해제. |
| M2 | `PATCH` | `/api/care-recipients/{careRecipientId}/secondary-guardian` | `{ "active": true }` 또는 `false` | 초대 수락 뒤 `READY ↔ ACTIVE`; 주 보호자만. 비활성화 즉시 접근 회수. |
| M2 | `DELETE` | `/api/care-recipients/{careRecipientId}/secondary-guardian` | 없음 | `{ "revoked": true }`; 위임 해제·접근 회수. |

- 기관 코드로 지원사 가입 시 해당 기관에 `ACTIVE`로 소속된다. 기관은 소속을 `INACTIVE`로 바꿔 접근을 끊을 수 있다. 재활성화해도 종료된 배정은 복구되지 않는다.
- 배정이 종료되거나 기관이 이전되면 해당 배정 지원사에게 보낸 미완료 기록 요청은 `CANCELLED`로 전환한다.
- 배정 완료 알림은 지원사·보호자에게 인앱으로 전달한다. 알림 전달 실패가 배정 저장을 취소하지 않는다.
- 주 보호자는 배정 종료 전 확인 화면을 거친다. 서버는 중복 종료를 `409`로 응답한다.

## 4. 생활기록·수정 제안

| 단계 | Method | Endpoint | 요청 핵심 | 성공 `data`·권한 |
|------|--------|----------|-----------|-------------------|
| M1 | `GET` | `/api/care-recipients/{careRecipientId}/records` | `date` 또는 `year`+`month`; `page/pageSize` | 기록 목록. 날짜 필터가 없으면 전체; 두 필터 동시 사용 불가; 삭제 기록 제외. |
| M1 | `GET` | `/api/care-recipients/{careRecipientId}/records/today` | 없음 | 한국 시간 오늘 기록 배열. |
| M1 | `POST` | `/api/care-recipients/{careRecipientId}/records` | `content`(trim 후 1~500자), `category`, `recordedAt`; `mediaIds` 최대 5개, `recordRequestId` 선택 | `201` 기록. 보호자·활성 세컨드 보호자·배정 지원사만. |
| M1 | `GET` | `/api/care-recipients/{careRecipientId}/records/{recordId}` | 없음 | 작성자·첨부가 포함된 기록 상세. 수정 이력은 `/revisions`로 조회. |
| M1 | `PATCH` | `/api/care-recipients/{careRecipientId}/records/{recordId}` | `content/category/recordedAt/mediaIds` 중 하나 이상; `mediaIds`는 첨부 전체 교체 | 수정된 기록·revision 생성. 보호자는 연결 기록, 지원사는 배정 중 본인 기록만 직접 수정. |
| M1 | `DELETE` | `/api/care-recipients/{careRecipientId}/records/{recordId}` | 없음 | `deletedAt/restoreUntil`; 작성자 또는 보호자. 30일 소프트 삭제 후 기록·미디어·revision 영구 삭제. |
| M1 | `POST` | `/api/care-recipients/{careRecipientId}/records/{recordId}/restore` | 없음 | 복구된 기록; 삭제 권한자만, 삭제 후 30일 이내. |
| M1 | `GET` | `/api/care-recipients/{careRecipientId}/records/{recordId}/revisions` | `page/pageSize` | `revision/changedBy/changedAt/content/category/recordedAt` 목록; 살아 있는 기록의 이력은 1년 보관. |
| M1 | `PATCH` | `/api/care-recipients/{careRecipientId}/records/{recordId}/pin` | `pinned` boolean | 갱신된 `pinned`; 보호자·활성 세컨드 보호자만. 돌봄정보 상단에 노출. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/records/{recordId}/suggestions` | `content` 필수, `category/reason` 선택 | `201` 제안 `status=PENDING`; 지원사·기관만 타인 기록에 제안. |
| M2 | `GET` | `/api/care-recipients/{careRecipientId}/record-suggestions` | `status` 기본 `PENDING`, `page/pageSize` | 제안 원본·변경 내용·제안자·상태 목록; 보호자·활성 세컨드 보호자. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/record-suggestions/{suggestionId}/decision` | `decision=APPROVE` 또는 `REJECT` | 제안 `APPROVED/REJECTED`; 승인 시 기록 수정·revision 생성. 제안 후 원본이 변했으면 `409`. |

- 도전행동 기록 요청의 `recordRequestId`를 넣어 기록을 만들 때는 해당 당사자·수신 지원사·`OPEN` 요청과 일치하고 `category=CHALLENGING_BEHAVIOR`여야 한다. 기록 저장과 요청 완료를 한 트랜잭션으로 처리한다.
- 기관은 기록을 직접 작성·수정·삭제하지 않는다. 타인 기록의 오기록은 수정 제안으로 처리한다.

## 5. 돌봄정보·미디어·AI

| 단계 | Method | Endpoint | 요청 핵심 | 성공 `data`·권한 |
|------|--------|----------|-----------|-------------------|
| M1 | `GET` | `/api/care-recipients/{careRecipientId}/care-info` | 없음 | `categories[]`(`category/content/updatedAt`), `pinnedRecords[]`. |
| M1 | `GET` | `/api/care-recipients/{careRecipientId}/care-info/{category}` | 없음 | 단일 카테고리 내용. |
| M1 | `PUT` | `/api/care-recipients/{careRecipientId}/care-info/{category}` | `content`(0~3000자; 빈 문자열은 비움) | 교체된 항목. 보호자·활성 세컨드 보호자만. |
| M3 | `POST` | `/api/care-recipients/{careRecipientId}/media` | `multipart/form-data`의 `file` | `201` `mediaId/fileName/mediaType/sizeBytes`. JPEG/PNG/WebP/MP4/MP3/M4A/WAV/WebM, 파일당 50MB, 기록당 5개. |
| M3 | `GET` | `/api/care-recipients/{careRecipientId}/media/{mediaId}/download-url` | 없음 | 권한 확인 후 5분 유효한 비공개 다운로드 URL. |
| M3 | `DELETE` | `/api/care-recipients/{careRecipientId}/media/{mediaId}` | 없음 | `{ "deleted": true }`; 미연결 파일은 업로더, 연결 파일은 기록 수정 권한자만. |
| M3 | `POST` | `/api/ai/record-drafts` | `careRecipientId`, `inputType=TEXT`+`text`(1~3000자) 또는 `inputType=AUDIO`+`mediaId`(최대 10분) | `transcript/content/category` 초안. 저장하지 않음; 사용자 검토 후 기록 생성 API 호출. |

- 미디어는 같은 당사자의 기록에만 연결한다. 운영 저장소는 비공개 S3 호환 저장소, 개발은 로컬 저장소를 사용한다.
- AI는 해당 당사자 주 보호자의 유효한 민감정보·공유 동의를 확인한 뒤 호출한다. 제공자에게 보내는 입력에는 불필요한 식별정보를 제외한다.

## 6. 요청·인앱 알림·접근 이력

| 단계 | Method | Endpoint | 요청 핵심 | 성공 `data`·권한 |
|------|--------|----------|-----------|-------------------|
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/information-requests` | `message`(1~1000자) | `201` `status=SUBMITTED`; 배정 지원사가 소속 기관에 제출. |
| M2 | `GET` | `/api/information-requests` | `status/page/pageSize` | 지원사 자신의 요청 목록. |
| M2 | `GET` | `/api/organizations/me/information-requests` | `status/page/pageSize` | 기관의 요청함. |
| M2 | `POST` | `/api/organizations/me/information-requests/{requestId}/forward` | 없음 | `status=FORWARDED`; 기관이 보호자에게 전달. |
| M2 | `GET` | `/api/care-recipients/{careRecipientId}/information-requests` | `status/page/pageSize` | 보호자·활성 세컨드 보호자의 요청함. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/information-requests/{requestId}/reply` | `message`(1~1000자) | `status=ANSWERED`; 보호자·활성 세컨드 보호자. |
| M2 | `POST` | `/api/organizations/me/information-requests/{requestId}/close` | 없음 | `status=CLOSED`; 기관만. 상태 순서 `SUBMITTED → FORWARDED → ANSWERED → CLOSED`. |
| M2 | `POST` | `/api/care-recipients/{careRecipientId}/record-requests` | `supportWorkerId` 필수, `message` 선택(최대 1000자) | `201` `status=OPEN`; 기관이 현재 배정된 지원사 **한 명**에게 도전행동 기록 요청. 유효 배정이 없으면 `409`. |
| M2 | `GET` | `/api/care-recipients/{careRecipientId}/record-requests` | `status/page/pageSize` | 기관의 당사자별 기록 요청 목록. |
| M2 | `GET` | `/api/record-requests` | `status/page/pageSize` | 수신 지원사 본인의 기록 요청함. |
| M2 | `POST` | `/api/record-requests/{requestId}/cancel` | 없음 | `status=CANCELLED`; 요청 기관만, `OPEN`에서만 가능. 응답 기록 생성 시 `COMPLETED`. |
| M2 | `GET` | `/api/notifications` | `read/page/pageSize` | 본인 인앱 알림 목록(`id/type/message/read/createdAt`). |
| M2 | `PATCH` | `/api/notifications/{notificationId}` | `read` boolean | 갱신된 알림. 다른 사람 알림 접근 불가. |
| M3 | `GET` | `/api/care-recipients/{careRecipientId}/access-logs` | `page/pageSize` | `actor/action/resourceType/resourceId/occurredAt`; 보호자·활성 세컨드 보호자만. 1년 보관. |

- 정보 요청 응답은 `id/careRecipientId/requestedBy/message/status/reply/createdAt/updatedAt`, 기록 요청 응답은 `id/careRecipientId/supportWorker/requestedBy/message/status/completedRecordId/createdAt`을 포함한다.
- 알림은 새 기록·기록 수정·배정·수정 제안 및 결정·추가 정보 요청·도전행동 기록 요청에 보낸다. v1 일반 알림 채널은 앱 내 알림함과 배지다. 세컨드 보호자 초대만 가입용 이메일 링크를 보낸다.
- 성공한 열람·생성·수정·삭제만 접근 이력에 기록하며 토큰·비밀번호·기록 본문은 로그에 넣지 않는다.

## 7. 변경 이력

| 날짜 | 내용 | 작성자 |
|------|------|--------|
| 2026-10-08 | 최초 API 경로·응답 초안 | |
| 2026-10-09 | PRD·User-Flow·Wireframe 기준 API v1 계약 및 표 정리 | Codex |
