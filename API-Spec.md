# API 명세서

> 기준: [[PRD]], [[User-Flow]], [[Wireframe]], [[ERD]], [[Architecture]], [[Dev-Schedule]], [[Glossary]]
> 응답 형식·오류 코드: [[API-Response-Convention]]
> 이 문서는 구현 목표 계약이다. 단계는 M1(핵심), M2(인증·관계), M3(미디어·AI·접근 이력)이다.

## 공통 약속

- 기본 경로는 `/api`; 본문은 JSON이다. 생성 `201`, 조회·수정·삭제 `200`과 공통 응답 envelope를 사용한다.
- 경로의 ID는 내부 숫자 ID다. 화면에는 별도 공개 번호 `P-XXXXXXXX`(당사자), `S-XXXXXXXX`(활동 지원사)를 표시한다. `X`는 무작위 대문자 또는 숫자다.
- 계정 역할은 `GUARDIAN`, `SUPPORT_WORKER`, `INSTITUTION`. 세컨드 보호자는 `GUARDIAN` 계정에 부여하는 **당사자별 위임 관계**다.
- M2부터 보호 API에 `Authorization: Bearer {accessToken}`을 보낸다. 타인 데이터 접근은 관계·배정 권한을 확인한다.
- 시각은 UTC ISO 8601, 날짜는 `YYYY-MM-DD`; 오늘·월별 조회와 배정 종료일은 `Asia/Seoul` 기준이다.
- 목록은 `page`(1부터), `pageSize`(기본 20, 최대 100)를 사용한다. 기본 정렬은 최신순, 같은 시각은 ID 역순이다.
- M1 인증 전 시연에는 합성 데이터만 사용한다. 개인정보를 사용하는 배포에는 M2 인증·인가가 필요하다.

## 권한 요약

- 주 보호자는 본인 당사자의 프로필·관계·기록·돌봄정보를 관리한다. 세컨드 보호자는 해당 당사자의 기록·돌봄정보 열람·작성·수정·삭제와 수정 제안 검토 권한을 갖는다. 프로필·관계 변경은 주 보호자만 한다.
- 활동 지원사는 현재 배정된 당사자를 열람하고 기록을 작성하며 본인 기록을 수정·삭제한다. 지원사 계정은 기관 한 곳에 소속된다.
- 기관은 연결된 당사자를 열람하고 지원사를 배정하며 기록·정보를 요청한다. 기관은 생활기록을 직접 작성하지 않는다.

## 인증·내 정보 (M2)

- `POST /api/auth/consent` — `basicInfo`, `sensitiveInfo`, `caregiverShare` 필수 동의; `marketing` 선택, `termsVersion` 전달. 30분 유효한 `consentTicket` 반환.
- `POST /api/auth/register` — `name`, `email`, `password`, `role`, `consentTicket`; 지원사는 `organizationCode`, 기관은 `organizationName` 추가. 이메일 중복 불가.
- `POST /api/auth/google` — Google `idToken`; 신규 가입은 `role`·`consentTicket`과 역할별 기관 정보 추가.
- `POST /api/auth/login` — `email`, `password`. 로그인·가입 성공 시 `accessToken`(15분), `user` 반환; refresh token은 30일짜리 HttpOnly 쿠키.
- `POST /api/auth/refresh` / `POST /api/auth/logout` — access token 재발급·refresh 쿠키 회전 / 세션 폐기.
- `GET /api/users/me` / `PATCH /api/users/me` — 프로필 조회 / `name`, `phone` 수정. 지원사 프로필에는 공개 번호와 소속 기관 포함.
- `PATCH /api/users/me/password` — `currentPassword`, `newPassword`; 이메일 가입 계정에만 적용.
- `GET/PUT /api/users/me/notification-settings` — `recordCreated`, `assignmentChanged`, `suggestionReceived`, `informationRequestReceived` 설정; 기본값 모두 `true`.

## 당사자·돌봄 관계 (M1 등록·조회, M2 관계)

- `GET/POST /api/care-recipients` — 접근 가능한 당사자 목록 / 주 보호자가 등록. 필수: `name`, `birthDate`, `disabilityTypes`(`INTELLECTUAL`, `AUTISM`, `OTHER`). 선택: `gender`(`FEMALE`, `MALE`, `NOT_SPECIFIED`), `disabilityGrade`. `OTHER` 선택 시 `otherDisabilityType` 필수. 공개 번호 자동 발급.
- `GET/PATCH /api/care-recipients/{careRecipientId}` — 상세 조회 / 주 보호자가 기본정보 수정. 보호자는 여러 당사자를 등록할 수 있다.
- `GET /api/organizations/me` / `GET /api/organizations/me/members` — 기관 정보·코드 / 소속 지원사 목록(`id`, `name`, `publicCode`, 담당 당사자 수).
- `POST /api/organizations/me/recipient-links` — 기관이 `careRecipientNumber`로 연결 요청. 주 보호자가 `POST /api/care-recipients/{careRecipientId}/organization-link-requests/{requestId}/accept` 또는 `/reject`로 결정.
- `POST /api/care-recipients/{careRecipientId}/institution-transfer` — 주 보호자가 `organizationCode`로 기관 이전. 기존 배정 즉시 종료. 당사자에게 활성 기관은 한 곳만 허용.
- `GET /api/care-recipients/{careRecipientId}/assignments` — 현재·과거 배정 목록; 기관·보호자·해당 지원사가 조회.
- `POST /api/organizations/me/assignments` — 기관이 `careRecipientId`, `supportWorkerId`, `startDate`(필수), `endDate`(선택), `notify`(기본 `true`)로 배정. 종료일은 시작일 이상; 빈 종료일은 직접 종료할 때까지 유효. 한 당사자에게 지원사 여러 명 배정 가능.
- `PATCH /api/care-assignments/{assignmentId}` — 기관이 `endDate` 변경. `DELETE /api/care-assignments/{assignmentId}` — 기관 또는 주 보호자가 배정 즉시 종료하고 지원사 접근 회수.
- `PUT/DELETE /api/care-recipients/{careRecipientId}/secondary-guardian` — 주 보호자가 세컨드 보호자 초대·교체 / 해제. 초대값 `name`, `email`, `phone`; 활성 위임은 한 명. `POST /api/auth/invitations/accept`에 `invitationToken`을 보내 수락(24시간 유효, 초대 이메일과 로그인 이메일 일치).

## 생활기록 (M1)

- `GET /api/care-recipients/{careRecipientId}/records` — `date` 또는 `year`+`month`로 조회; 기본은 전체 최신순. `GET /api/care-recipients/{careRecipientId}/records/today`는 한국 시간 기준 오늘 기록.
- `POST /api/care-recipients/{careRecipientId}/records` — `content`(1~500자), `category`, `recordedAt` 필수; `mediaIds`(최대 5개), `recordRequestId` 선택. 응답에 작성자·첨부·고정 여부·시각 포함.
- `GET/PATCH/DELETE /api/care-recipients/{careRecipientId}/records/{recordId}` — 상세 / `content`, `category`, `recordedAt` 수정 / 소프트 삭제. 작성자와 연결 보호자가 수정·삭제 가능; 지원사는 현재 배정 중 본인 기록만 가능.
- `POST /api/care-recipients/{careRecipientId}/records/{recordId}/restore` / `GET /api/care-recipients/{careRecipientId}/records/{recordId}/revisions` — 삭제 후 30일 내 복구 / 수정 이력 조회.
- `PATCH /api/care-recipients/{careRecipientId}/records/{recordId}/pin` — `pinned`에 `true` 또는 `false` 전달; 고정 기록은 돌봄정보 화면에도 표시.
- 생활기록 카테고리: `COMMUNICATION`, `LIFESTYLE`, `MEAL`, `PREFERENCE`, `CHALLENGING_BEHAVIOR`, `HEALTH`, `EMERGENCY`, `OTHER`.

### 타인 기록 수정 제안 (M2)

- `POST /api/care-recipients/{careRecipientId}/records/{recordId}/suggestions` — 지원사·기관이 `content`, `category`, 선택 `reason`으로 제안.
- `GET /api/care-recipients/{careRecipientId}/record-suggestions` — 보호자의 미검토 제안 목록.
- `POST /api/care-recipients/{careRecipientId}/record-suggestions/{suggestionId}/decision` — 보호자·세컨드 보호자가 승인/거절. 승인 시 기록과 수정 이력 반영; 제안 후 원본이 바뀌었으면 `409`.

## 돌봄정보 (M1)

- `GET /api/care-recipients/{careRecipientId}/care-info` — 전체 항목과 고정 기록. `GET /api/care-recipients/{careRecipientId}/care-info/{category}` — 한 항목 조회.
- `PUT /api/care-recipients/{careRecipientId}/care-info/{category}` — 보호자·세컨드 보호자가 `{ "content": "..." }`로 항목 전체 교체(최대 3000자).
- 카테고리: `COMMUNICATION`, `PREFERENCE`, `LIFESTYLE`, `HEALTH_MEDICATION`, `PRECAUTION`, `EMERGENCY`. 생활기록 카테고리와 별개다.

## 요청·알림 (M2)

- **추가 정보 요청:** 지원사가 `POST /api/care-recipients/{careRecipientId}/information-requests`에 `message`를 보내면 기관이 `GET /api/organizations/me/information-requests`로 확인하고 `POST /api/organizations/me/information-requests/{requestId}/forward`로 보호자에게 전달한다. 보호자는 `POST /api/care-recipients/{careRecipientId}/information-requests/{requestId}/reply`, 기관은 `POST /api/organizations/me/information-requests/{requestId}/close`로 종료한다. 상태: `SUBMITTED → FORWARDED → ANSWERED → CLOSED`.
- **도전행동 기록 요청:** 기관이 `POST /api/care-recipients/{careRecipientId}/record-requests`에 현재 배정된 `supportWorkerId` 한 명과 선택 `message`를 보낸다. 여러 지원사에게 일괄 전송하지 않는다. 배정 변경·종료 시 `409`.
- **기록 요청 확인:** 기관은 `GET /api/care-recipients/{careRecipientId}/record-requests`, 지원사는 `GET /api/record-requests`로 조회. 기관은 `POST /api/record-requests/{requestId}/cancel`로 취소. 수신 지원사가 `recordRequestId`와 `CHALLENGING_BEHAVIOR` 카테고리로 기록을 생성하면 `OPEN → COMPLETED`; 취소는 `CANCELLED`.
- **인앱 알림:** `GET /api/notifications`로 내 알림 조회, `PATCH /api/notifications/{notificationId}`에 `{ "read": true }`로 읽음 처리. 배정·기록·제안·정보 요청 이벤트를 제공한다.

## 미디어·AI·접근 이력 (M3)

- `POST /api/care-recipients/{careRecipientId}/media` — `multipart/form-data`의 `file`; JPEG/PNG/WebP/MP4/MP3/M4A/WAV/WebM, 파일당 50MB, 기록당 5개. `mediaId` 반환.
- `GET /api/care-recipients/{careRecipientId}/media/{mediaId}/download-url` / `DELETE /api/care-recipients/{careRecipientId}/media/{mediaId}` — 권한 확인 후 5분 유효 다운로드 URL / 삭제.
- `POST /api/ai/record-drafts` — 텍스트(`inputType=TEXT`, `text`) 또는 음성(`inputType=AUDIO`, `mediaId`)을 기록 초안으로 정리. 사용자가 검토한 뒤 생활기록 생성 API로 저장한다.
- `GET /api/care-recipients/{careRecipientId}/access-logs` — 보호자·세컨드 보호자의 접근 이력 조회. 행위자·행위·대상·시각만 제공하며 기록 본문과 비밀값은 제외.
