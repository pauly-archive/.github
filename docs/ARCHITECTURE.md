# 공통 구조

모든 사이트는 GitHub Pages 의 정적 파일이고 기록은 먼저 브라우저에 저장합니다. 로그인한 사람의 기록만 공통 서버 pauly-api 에 앱별로 저장합니다.

## 전체 그림

```mermaid
flowchart LR
  U[브라우저] -->|화면과 공개 자료| P[GitHub Pages 여섯 사이트]
  U -->|로그인한 경우만 기록| A[pauly-api]
  A --> D[(Cloudflare D1)]
  G[GitHub Actions] -->|검사와 빌드와 배포| P
  G -->|공개 자료 수집| S[박물관 API와 위키데이터와 공개 RSS]
  G -->|검사와 배포| A
```

## 설계 원칙

| 원칙 | 내용 |
| --- | --- |
| 정적 우선 | 공개 자료와 화면은 정적 파일이라 공통 서버가 멈춰도 그대로 열립니다 |
| 브라우저 먼저 | 기록은 브라우저 저장소에 먼저 쓰고 로그인하지 않아도 모든 기능을 씁니다 |
| 서버는 기록만 | 공통 서버는 계정 확인과 기록 저장만 맡고 공개 자료를 대신 내려주지 않습니다. 예외는 Travel Lab 추천 일정 목록입니다 |
| 덮어쓰지 않기 | 기기 사이 기록이 다르게 바뀌면 자동으로 덮어쓰지 않고 사용자가 고릅니다 |
| 공개 자료는 빌드 때 | 박물관과 위키데이터와 RSS 자료는 Actions 가 미리 받아 정적 파일로 배포합니다 |

## 화면 구조

- Music Lab 과 Art Lab 과 Cooking Lab 과 Travel Lab 은 React 단일 페이지 앱입니다. GitHub Pages 가 앱 안 경로를 모르므로 빌드 때 `index.html` 을 `404.html` 로 복사해 어느 주소로 들어와도 앱이 열리게 합니다
- 빌드 때 화면 주소와 공개 자료 상세 주소마다 `index.html` 과 같은 내용의 html 도 만듭니다. GitHub Pages 는 `/cooking-lab/dishes` 요청에 `dishes.html` 을 200 으로 주므로 이 주소들은 바로 들어와도 HTTP 상태가 200 입니다
- 브라우저에만 있는 내 기록과 외부 API 로 그때그때 찾는 작품의 주소는 미리 만들 수 없어 `404.html` 이 받습니다. 이런 주소는 HTTP 상태가 404 여도 화면은 정상입니다
- CertDeck 은 탭으로 화면을 바꾸는 React 앱입니다
- Great Scott 지도는 빌드 도구 없는 한 화면짜리 사이트와 글마다 만든 정적 페이지입니다

## 기록 동기화

여섯 앱이 같은 방식을 씁니다. 코드는 앱마다 있고 동작은 같습니다.

| 항목 | 방식 |
| --- | --- |
| 로그인 | Google ID 토큰으로 공통 서버가 확인한 내부 사용자 ID 를 받습니다 |
| 토큰 | 탭 저장소(sessionStorage)에만 두고 내부 사용자 ID 와 묶습니다. 앱이 직접 만드는 쿠키는 없습니다 |
| 로그인 유지 | Google ID 토큰은 발급 뒤 1시간이 지나면 만료되고, 탭을 닫으면 사라집니다. 앱은 만료 30초 전부터 토큰을 버리고 서버는 만료 뒤 60초가 지나면 거절합니다 |
| 자동 다시 로그인 | Art Lab, Cooking Lab, Travel Lab 은 토큰이 없을 때 탭으로 돌아오면 10분에 한 번 Google 자동 로그인을 시도합니다. 브라우저에 Google 로그인 쿠키가 있을 때만 성공하고, Google 에서 로그아웃하거나 쿠키를 지우면 다시 로그인 버튼을 눌러야 합니다. Music Lab, CertDeck, Great Scott 지도는 자동으로 다시 로그인하지 않습니다 |
| CertDeck 말하기 잠금 | 코드로 연 상태는 그 탭에만 1시간 남고 지나면 다시 잠깁니다 |
| 저장 공간 | 로그인 전 기록은 `앱이름:항목` 에 두고 로그인한 기록은 `앱이름:account:<내부 ID>:항목` 에 따로 둡니다 |
| 지금 계정 | `앱이름:active-owner` 에 둡니다. 다른 탭에서 계정을 바꾸면 앞 계정의 토큰으로 쓰지 않습니다 |
| 서버 기록 | 앱마다 `data` 키 하나에 `{ app, savedAt, data }` 모양으로 저장합니다 |
| 조건부 저장 | 처음에는 `If-None-Match: *` 로 만들고 이후에는 `If-Match` 에 서버 버전을 보냅니다 |
| 자동 동기화 | 기록이 바뀌고 1초 뒤와 탭으로 돌아왔을 때와 다른 탭이 기록을 바꿨을 때 맞춥니다 |
| 충돌 | 양쪽이 다르게 바뀌면 멈추고 이 기기와 서버 가운데 고릅니다. 고르지 않은 쪽은 백업 파일로 내려받을 수 있습니다 |
| 로그인 전 기록 | 사용자가 복사를 고를 때만 계정 공간에 합칩니다 |
| 올리지 않는 것 | 테마와 동기화 상태 같은 기기별 설정 |

### 앱별로 올리는 항목

| 앱 | 항목 |
| --- | --- |
| Music Lab | `progress` 와 `compositions` 와 `composition-current` |
| CertDeck | `progress` |
| Great Scott 지도 | `personal` |
| Art Lab | `favorites` 와 `journal` 과 `quiz-score` 와 `public-museum-records` |
| Cooking Lab | `recipes` 와 `logs` 와 `fav-public` 과 `shopping` |
| Travel Lab | `trips` |

### 삭제 범위

| 앱 | 삭제 버튼이 지우는 것 |
| --- | --- |
| Art Lab 과 Cooking Lab 과 Travel Lab | 계정과 모든 앱의 서버 기록. `DELETE /api/v1/me` |
| Music Lab 과 CertDeck 과 Great Scott 지도 | 그 앱의 서버 기록만. 다른 앱 기록은 그대로 |

- 어느 경우든 확인 창을 거칩니다
