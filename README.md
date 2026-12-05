# 논산·부여 생활정보

충남 논산시·부여군 생활 정보를 한 장에 모은 정적 페이지입니다.
<https://seosan-info.github.io/nonsan-buyeo/>

- 병의원·약국 338 · 마트·편의점·전통시장 371 · 운동·체육 30 · 공원·놀이터·키즈카페 18
- 아이 나들이 130곳 (논산시청 기준 차로 1·2·3시간)
- 축제·공연 6건, 내주변할인 40개 브랜드 310개 지점
- 논산(34060)·부여(34330) 시내버스 노선표 + 내 위치 기준 실시간 TOP 3
- 시외·고속 터미널 5곳 시간표, 호남선 기차역 3곳

## 구성
| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체 (데이터 포함, 빌드 산출물) |
| `sw.js` | 홈 화면 추가(PWA) 설치 조건용 최소 서비스워커 — 캐시 없음 |
| `manifest.json` | 앱 이름·아이콘 설정 |
| `banner.jpg` · `og.jpg` · `icon-*.png` | 이미지 자산 |

## 데이터 출처
- 마트·편의점·전통시장·내주변할인·축제·버스·터미널·기차: `seosan-info/sssd` 의 `nonsan-buyeo/data` (hwan6 조사, 2026-12-05 기준)
- 병의원·약국·운동·체육·공원·놀이터·키즈카페·나들이: hwan1(뚜비) 조사 자료 (2026-12-06, Firebase `/messages/-P85xutr3JcO4vDFDV_c`)
- 버스 실시간: 국토교통부 TAGO 공공데이터 (Cloudflare Worker 중계)

## 갱신 (2026-12-06 재배포)
- 나들이 54곳 → **130곳** (1시간 62 · 1~2시간 43 · 2~3시간 25)
- 템플릿을 `seosan-info/seosancity` 최신 `main`(`a69cbe7`) 기준으로 재적용 — 9개 탭, `TIERS`/`META`/`GROUP_TITLE`/`BLOCKS`/`DEAL_AREA`, `sw.js`·manifest·`#imodal`·`#smodal`·`#bmodal`·`scrollListTop`·축제 2줄 필터·`hx`(지금 문 연 곳)·리틀리 배너 반짝임 포함
- 공식 출처 재확인으로 관촉사 은진미륵의 옛 요금·휴무 표기를 정정(2023년 5월 입장료 폐지·연중무휴)

데이터가 바뀌면 `index.html` 의 `const DATA = {...}` 한 줄만 새 JSON으로 바꾸면 됩니다.
빌드 스크립트: `work/build/build_nb.py` (assemble → 버스 → 실시간 정류장 → site).
