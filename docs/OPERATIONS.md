# 운영

배포와 자료 갱신은 모두 GitHub Actions 로 합니다. 사람이 서버에 들어가 직접 고치는 단계는 없습니다.

## 워크플로

| 저장소 | 워크플로 | 도는 때 | 하는 일 |
| --- | --- | --- | --- |
| `music-lab` | CI and Deploy | main push 와 PR 과 수동 | 검사와 빌드 뒤 Pages 배포 |
| `art-lab` | CI and Deploy | main push 와 PR 과 수동과 매일 한국 시각 05:20 | 박물관 공개 자료를 받아 검사한 뒤 Pages 배포 |
| `cooking-lab` | CI and Deploy | main push 와 PR 과 수동 | 검사와 빌드 뒤 Pages 배포 |
| `cooking-lab` | MFDS recipe preview | 수동 | 식약처 레시피를 검토용 파일로만 받습니다. 저장소에는 쓰지 않습니다. 전체 자료는 싣지 않기로 해서 지금은 쓰지 않습니다 |
| `travel-lab` | CI and Deploy | main push 와 PR 과 수동 | 검사와 빌드 뒤 Pages 배포 |
| `travel-lab` | Refresh travel data | 매주 월요일 한국 시각 06:23 | 세계유산과 도시 관광지 자료 갱신 |
| `certdeck` | CertDeck | main push 와 PR 과 수동 | 검사와 빌드 뒤 Pages 배포 |
| `great-scott-map` | Sync RSS and deploy GitHub Pages | 매일 한국 시각 09:00 과 main push 와 수동 | 공개 RSS 를 읽어 자료를 만들고 Pages 배포 |
| `pauly-api` | API CI | main push 와 PR 과 수동 | 타입 검사와 테스트 |
| `pauly-api` | Deploy API | main push 와 수동 | 검사 뒤 데이터베이스 마이그레이션과 Workers 배포 |
| `pauly-api` | Monitor | 6시간마다 | 여섯 사이트와 주요 공개 자료와 서버 상태와 토큰 없는 요청 거절 확인 |

- PR 에서는 검사만 하고 배포는 main 에서만 합니다

## 바꾼 뒤 확인 순서

1. 저장소의 검사 명령으로 테스트와 빌드를 통과시킵니다
2. 커밋하고 원격과 충돌이 없는지 확인한 뒤 일반 push 를 합니다
3. Actions 실행이 성공했는지 봅니다
4. 실제 사이트에서 바꾼 화면이 보이는지 확인합니다
5. 지금 동작하는 것과 계획을 나누어 README 와 docs 를 고칩니다

## 장애 때 동작

| 상황 | 동작 |
| --- | --- |
| 공통 서버가 멈춤 | 사이트와 공개 자료는 그대로 열리고 기록은 브라우저에 쌓였다가 다음에 맞춥니다 |
| 박물관 자료 수집 실패 | Art Lab 은 마지막 배포본의 자료를 먼저 이어받고 수집에 실패한 기관은 기존 자료를 유지합니다 |
| 여행 자료 갱신에서 개수가 줄어듦 | Travel Lab 갱신 스크립트가 멈추고 기존 자료를 둡니다 |
| 공개 RSS 실패 | Great Scott 지도는 배포하지 않고 이전 사이트를 둡니다 |
| 기기 사이 기록 충돌 | 덮어쓰지 않고 사용자가 고를 때까지 멈춥니다 |

## 알아 둘 것

- 내 기록 상세처럼 미리 만들 수 없는 앱 안 주소로 바로 들어가면 브라우저 콘솔에 404 가 보일 수 있습니다. GitHub Pages 의 단일 페이지 앱 처리 방식이고 화면은 정상입니다. 화면 주소와 공개 자료 상세 주소는 200 으로 열립니다
- 공통 서버의 백업과 복구 절차는 비공개 저장소 문서에 있습니다
