# 서비스 목록

pauly-archive 는 개인 학습 기록과 실습 코드를 모은 조직입니다. 공개 사이트 여섯 개와 기록을 저장하는 공통 서버 하나로 이루어집니다.

## 사이트

| 서비스 | 하는 일 | 사이트 | 저장소 |
| --- | --- | --- | --- |
| Music Lab | 음악 이론과 화성학을 읽고 듣고 조작하며 배웁니다 | https://pauly-archive.github.io/music-lab/ | `music-lab` |
| Art Lab | 공개 소장품 자료로 미술 작품을 보고 감상을 기록합니다 | https://pauly-archive.github.io/art-lab/ | `art-lab` |
| Cooking Lab | 레시피를 정리하고 가진 재료로 찾고 요리 기록과 장보기 목록을 남깁니다 | https://pauly-archive.github.io/cooking-lab/ | `cooking-lab` |
| Travel Lab | 여행 일정과 장소와 예산과 기록을 한곳에서 관리합니다 | https://pauly-archive.github.io/travel-lab/ | `travel-lab` |
| CertDeck | 자격 시험 대비 카드 학습과 말하기 모의고사를 합니다 | https://pauly-archive.github.io/certdeck/ | `certdeck` |
| Great Scott 지도 | 개인 블로그의 공개 RSS 에 나온 장소를 지도로 봅니다 | https://pauly-archive.github.io/great-scott-map/ | `great-scott-map` |

## 공통 서버

| 이름 | 하는 일 | 주소 | 저장소 |
| --- | --- | --- | --- |
| pauly-api | Google 계정 확인과 앱별 기록 저장과 여행 공개 일정 제공 | https://pauly-api.pauly1234.workers.dev | 비공개 |

## 기술

| 서비스 | 화면 | 자료와 배포 |
| --- | --- | --- |
| Music Lab 과 Art Lab 과 Cooking Lab 과 Travel Lab | React 19 와 Vite 8 과 TypeScript 7 과 Tailwind CSS 4 | GitHub Actions 로 검사하고 GitHub Pages 에 배포 |
| CertDeck | React 18 과 Vite 5 와 TypeScript 5 | GitHub Actions 로 검사하고 GitHub Pages 에 배포 |
| Great Scott 지도 | 빌드 도구 없는 HTML 과 JavaScript | Python 스크립트가 매일 공개 RSS 를 읽고 GitHub Pages 에 배포 |
| pauly-api | Hono | Cloudflare Workers 와 D1 |

## 주요 공개 자료

| 서비스 | 자료 | 기준일 |
| --- | --- | --- |
| Music Lab | 12단계 커리큘럼과 레슨 37개와 음계 22종과 코드 47종. 저작권이 있는 음원과 악보와 원곡 멜로디는 넣지 않습니다 | 2026-12-23 |
| Art Lab | 국립중앙박물관과 메트로폴리탄 미술관과 시카고 미술관과 클리블랜드 미술관의 공개 자료. 이미지는 이용 조건을 확인한 것만 씁니다 | 2026-12-23 |
| Cooking Lab | 식약처 레시피 견본 5개와 NHLBI 공개 레시피 54개와 위키북스 레시피 42개와 위키데이터 백 나라 요리 사전 2936개 | 2026-12-24 |
| Travel Lab | 위키데이터 세계유산 184개 나라 1438곳과 도시 관광지 14개 도시 87곳과 추천 일정 19개 | 2026-12-22 |
| CertDeck | AICE 대비 파이썬 카드 40장과 한국사능력검정시험 대비 한국사 카드 40장과 새로 만든 TOEIC Speaking 4회분과 OPIc 15문항. 말하기 탭은 코드로 잠금 | 2026-12-25 |
| Great Scott 지도 | 공개 RSS 의 글 50개와 위치를 확인한 장소 24곳 | 2026-12-23 |

- 개수와 출처와 이용 조건의 자세한 내용은 각 저장소의 docs 폴더에 있습니다
