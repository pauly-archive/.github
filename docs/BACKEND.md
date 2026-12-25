# 공통 서버 pauly-api

여섯 앱이 함께 쓰는 계정 확인과 기록 저장 서버입니다. 저장소는 비공개이고 여기에는 앱이 쓰는 공개 동작만 적습니다.

| 항목 | 내용 |
| --- | --- |
| 주소 | https://pauly-api.pauly1234.workers.dev |
| 실행 | Cloudflare Workers |
| 저장 | Cloudflare D1 |
| 프레임워크 | Hono |
| 인증 | `Authorization: Bearer <Google ID 토큰>`. 서버가 토큰을 확인하고 내부 사용자 ID 를 씁니다 |

## 경로

| 메서드 | 경로 | 하는 일 | 인증 |
| --- | --- | --- | --- |
| GET | `/health` | 서버가 살아 있는지 | 없음 |
| GET | `/ready` | 데이터베이스에 연결되는지 | 없음 |
| GET | `/api/v1/projects` | 기록을 저장할 수 있는 앱 목록 | 없음 |
| GET | `/api/v1/catalog/travel` | Travel Lab 공개 추천 일정 목록 | 없음 |
| GET | `/api/v1/me` | 토큰 확인과 내부 사용자 ID | 필요 |
| DELETE | `/api/v1/me` | 내 모든 앱 기록과 사용자 정보 삭제 | 필요 |
| GET | `/api/v1/projects/{앱}/records` | 그 앱에 저장한 내 기록의 키와 버전 목록 | 필요 |
| GET | `/api/v1/projects/{앱}/records/{키}` | 기록과 버전 읽기 | 필요 |
| PUT | `/api/v1/projects/{앱}/records/{키}` | 기록 만들기와 고치기 | 필요 |
| DELETE | `/api/v1/projects/{앱}/records/{키}` | 그 기록만 삭제 | 필요 |
| POST | `/api/v1/certdeck/unlock` | CertDeck 말하기 탭 잠금 코드 확인 | 없음 |
| GET | `/api/v1/certdeck/opic` | CertDeck OPIc 연습 문항. 주인 계정만 받음 | 필요 |

- 앱 이름은 `music-lab` 과 `certdeck` 과 `great-scott-map` 과 `art-lab` 과 `cooking-lab` 과 `travel-lab` 입니다

## 조건부 저장

| 경우 | 요청 머리글 | 결과 |
| --- | --- | --- |
| 새 기록 만들기 | `If-None-Match: *` | 201 과 버전 1 |
| 새 기록인데 이미 있음 | `If-None-Match: *` | 409 와 현재 버전 |
| 기존 기록 고치기 | `If-Match: "현재 버전"` | 200 과 다음 버전 |
| 버전이 다름 | `If-Match: "예전 버전"` | 409 와 현재 버전 |
| 조건 없이 기존 기록 저장 | 없음 | 409. 기존 기록을 덮어쓰지 않습니다 |

- 기록 버전은 응답 머리글 `ETag` 로 옵니다

## 지키는 것

- CORS 는 브라우저 출처 제한일 뿐 인증 수단으로 쓰지 않습니다. 모든 기록 요청은 토큰으로 확인합니다
- 비밀값은 Cloudflare Secrets 와 GitHub Secrets 에만 두고 코드에 넣지 않습니다
- 서버가 멈춰도 앱은 브라우저 기록으로 동작합니다
- 실제 운영 기록을 바꾸거나 지우는 시험은 하지 않고 시험용 자료로 검증합니다
