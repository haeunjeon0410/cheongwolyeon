<div align="center">

# 🌙 靑月宴 청월연

**숙명여자대학교 2026 청파제 안내 웹사이트**

부스 지도 · 내 주변 부스 · 공연 일정을 한곳에서

[![Live](https://img.shields.io/badge/Live-cheongwolyeon--dusky.vercel.app-1e3a8a?style=flat-square&logo=vercel&logoColor=white)](https://cheongwolyeon-dusky.vercel.app)
<br/>
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

<br/>

<img src="docs/screenshots/mobile-map.webp" height="420" alt="모바일 축제 지도" />
&nbsp;&nbsp;
<img src="docs/screenshots/mobile-schedule.webp" height="420" alt="모바일 공연 일정" />

</div>

<br/>

## ✨ 한눈에 보기

<div align="center">

| 👥 방문자 | 📄 페이지뷰 | 🔥 에브리타임 | ⏱️ 개발 |
| :---: | :---: | :---: | :---: |
| **506명** 실측<br/><sub>전체 약 2,000명+ 추정</sub> | **791회** | **추천 330**<br/>**스크랩 340** | **3일**<br/><sub>1인 개발</sub> |

</div>

- 에브리타임 핫게시판 · 메인 게시
- 공개 2시간 만에 트래픽 30GB → WebP 전환으로 이미지 용량 95% 감소

<br/>

## 📈 실사용 데이터

**Vercel Web Analytics**로 측정했습니다 (09.16 오후 6시 ~ 09.17).

<img src="docs/analytics/visitors.webp" alt="Vercel Analytics: 방문자 506, 페이지뷰 791" />

- 시간당 최대 약 70명 (09.16 오후 6시)

<details>
<summary><b>전체 방문자 약 2,000명은 어떻게 추정했나요?</b></summary>
<br/>

Analytics 적용(09.16 오후 6시) 이전 구간은 트래픽 전송량으로 환산했습니다.

1. Analytics를 켠 뒤: 전송량 약 0.82GB, 방문자 506명 → **1명당 약 1.6MB**
2. Analytics를 켜기 전 첫날 낮: 전송량 약 5.1GB → 같은 비율이면 **약 2,000~3,200명**
3. 하한값인 **약 2,000명 이상**으로 표기 (이미지 최적화 전 구간은 제외)

<img src="docs/analytics/transfer-after.webp" alt="Vercel 트래픽 전송량 그래프 (09.16~17)" />

</details>

<br/>

## 🔧 트러블슈팅: 공개 2시간 만에 트래픽 30GB

| | 문제 | 해결 |
| --- | --- | --- |
| **원인** | 배경 · 지도 · 마스코트 이미지를 PNG 원본 그대로 배포 | 모든 이미지를 **WebP로 변환** |
| **이미지 용량** | 71.8MB | **3.7MB** (약 95% ↓) |
| **시간당 전송량** | 최대 약 15GB | 수백 MB 수준 |

<img src="docs/analytics/transfer-burst.webp" alt="공개 직후 시간당 전송량이 15GB까지 치솟은 그래프" />

<br/>

## 🗺️ 주요 기능

| | 기능 | 설명 |
| :---: | --- | --- |
| 🗺️ | **축제 지도** | 제1·제2캠퍼스 지도에 부스 위치 60곳, 부스 149개 표시 · 날짜/카테고리 필터 |
| 📍 | **내 주변** | 위치 정보로 가까운 부스를 거리순 정렬 · 음식/체험/판매 필터 |
| 🔍 | **부스 검색** | 부스 이름 · 메뉴로 검색하고 지도 위치로 이동 |
| 🎤 | **공연 일정** | 메인 무대와 버스킹 구분 · 지금 진행 중인 공연 표시 |
| 📢 | **더보기** | 공지 · 푸드트럭 · 놀이기구 · 포토부스 · 협찬사 · 공식 SNS |
| 🧭 | **길찾기** | 부스 위치를 카카오맵으로 바로 열기 |

<br/>

## 📱 화면

모바일: 하단 탭 바 · PC: 좌측 사이드바

<div align="center">

| 인트로 | 축제 지도 | 내 주변 | 공연 일정 | 더보기 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/mobile-intro.webp" width="150" alt="모바일 인트로" /> | <img src="docs/screenshots/mobile-map.webp" width="150" alt="모바일 축제 지도" /> | <img src="docs/screenshots/mobile-nearby.webp" width="150" alt="모바일 내 주변" /> | <img src="docs/screenshots/mobile-schedule.webp" width="150" alt="모바일 공연 일정" /> | <img src="docs/screenshots/mobile-more.webp" width="150" alt="모바일 더보기" /> |

</div>

<details>
<summary><b>PC 화면 보기</b></summary>
<br/>

| 축제 지도 | 공연 일정 |
| :---: | :---: |
| <img src="docs/screenshots/pc-map.webp" alt="PC 축제 지도" /> | <img src="docs/screenshots/pc-schedule.webp" alt="PC 공연 일정" /> |
| **내 주변** | **더보기** |
| <img src="docs/screenshots/pc-nearby.webp" alt="PC 내 주변" /> | <img src="docs/screenshots/pc-more.webp" alt="PC 더보기" /> |

</details>

<br/>

## 🛠️ 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| **Frontend** | React 19 · TypeScript · Vite |
| **지도 · 위치** | 직접 만든 벡터 캠퍼스 지도 · Geolocation API · 카카오맵 링크 |
| **배포** | Vercel (GitHub 연동 자동 배포) |
| **측정** | Vercel Web Analytics (커스텀 이벤트 8종) · Speed Insights |

<details>
<summary><b>추적한 커스텀 이벤트</b></summary>
<br/>

`booth_view` · `search_result_click` · `nearby_booth_click` · `location_use` · `filter_use` · `day_change` · `schedule_view` · `external_link_click`

</details>

<br/>

## 📌 프로젝트 정보

| 기간 | 인원 | 규모 |
| --- | --- | --- |
| 2026.09.15 ~ 09.17 (3일) | 1인 | 커밋 16개 · 소스 약 4.6천 줄 |

<br/>

## 🚀 로컬 실행

```bash
npm install
npm run dev
```
