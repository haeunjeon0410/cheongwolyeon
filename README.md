<div align="center">

# 靑月宴 청월연

**숙명여자대학교 2026 청파제 안내 웹사이트**

부스 지도 · 내 주변 부스 · 공연 일정을 한곳에서

[![Live](https://img.shields.io/badge/Live-cheongwolyeon--dusky.vercel.app-1e2a44?style=flat-square&logo=vercel&logoColor=white)](https://cheongwolyeon-dusky.vercel.app)
![React](https://img.shields.io/badge/React_19-1e2a44?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1e2a44?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-1e2a44?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-1e2a44?style=flat-square&logo=vercel&logoColor=white)

<br/>

<img src="docs/screenshots/mobile-map.webp" height="420" alt="모바일 축제 지도" />
&nbsp;&nbsp;
<img src="docs/screenshots/mobile-schedule.webp" height="420" alt="모바일 공연 일정" />

</div>

<br/>

## 한눈에 보기

<div align="center">

| 방문자 | 페이지뷰 | 에브리타임 |
| :---: | :---: | :---: |
| **506명** 실측<br/><sub>전체 약 2,000명+ 추정</sub> | **791회** | **추천 330**<br/>**스크랩 340** |

</div>

<br/>

## 실사용 데이터

**Vercel Web Analytics**로 측정했습니다 (09.16 오후 6시 ~ 09.17).

<img src="docs/analytics/visitors.webp" alt="Vercel Analytics: 방문자 506, 페이지뷰 791" />

<br/>

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| **축제 지도** | 제1·제2캠퍼스 지도에 부스 위치 60곳, 부스 149개 표시 · 날짜/카테고리 필터 |
| **내 주변** | 위치 정보로 가까운 부스를 거리순 정렬 · 음식/체험/판매 필터 |
| **부스 검색** | 부스 이름 · 메뉴로 검색하고 지도 위치로 이동 |
| **공연 일정** | 메인 무대와 버스킹 구분 · 지금 진행 중인 공연 표시 |
| **더보기** | 공지 · 푸드트럭 · 놀이기구 · 포토부스 · 협찬사 · 공식 SNS |
| **길찾기** | 부스 위치를 카카오맵으로 바로 열기 |

<br/>

## 화면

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

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| **Frontend** | React 19 · TypeScript · Vite |
| **지도 · 위치** | 직접 만든 벡터 캠퍼스 지도 · Geolocation API · 카카오맵 링크 |
| **배포** | Vercel (GitHub 연동 자동 배포) |
| **측정** | Vercel Web Analytics · Speed Insights |

<br/>

## 로컬 실행

```bash
npm install
npm run dev
```
