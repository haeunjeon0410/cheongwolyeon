<p align="center">
  <img src="docs/images/cover.webp" alt="靑月宴 청월연" width="100%">
</p>

<p align="center">
  <b>부스 위치, 내 주변 부스, 공연 일정을 휴대폰 하나로 찾는 축제 안내 웹사이트</b><br>
  숙명여자대학교 2026 청파제 「靑月宴」 · 2026.09.16 ~ 09.17
</p>

<p align="center">
  <a href="https://cheongwolyeon-dusky.vercel.app"><img src="https://img.shields.io/badge/Live-cheongwolyeon--dusky.vercel.app-1e2a44?logo=vercel&logoColor=white" alt="Live"></a>
  <img src="https://img.shields.io/badge/React_19-TypeScript-1e2a44?logo=react&logoColor=white" alt="React 19 · TypeScript">
  <img src="https://img.shields.io/badge/Vite-Vercel-1e2a44?logo=vite&logoColor=white" alt="Vite · Vercel">
</p>

<br>

## 배포 결과

<p align="center"><img src="docs/images/deploy-result.webp" alt="축제 이틀간 방문자 2,000명 이상, 실측 506명, 페이지뷰 791회, 에브리타임 스크랩 340" width="100%"></p>

축제 전날 밤 에브리타임에 공개해 핫게시판과 메인에 올랐고, 축제 이틀 동안 학생들이 현장에서 사용했습니다.

**방문자 추정 방법**
Vercel Analytics는 첫날 18시에 적용해, 가장 붐빈 첫날 낮은 집계되지 않았습니다. 이 구간은 Vercel 트래픽 전송량으로 환산했습니다.

- 분석 적용 후: 전송량 약 0.82GB, 방문자 506명 → 1명당 약 1.6MB
- 분석 적용 전 첫날 낮: 전송량 약 5.1GB → 약 2,000~3,200명
- 이 중 하한값을 택해 **2,000명 이상**으로 표기

<br>

## 주요 기능

### 1. 축제 지도
제1·제2캠퍼스 지도 위에 부스 149개를 위치별로 표시합니다. 날짜와 카테고리로 거르고, 부스를 누르면 메뉴와 운영 시간을 봅니다.

<p align="center"><img src="docs/images/feature-map.webp" alt="축제 지도" width="100%"></p>

<br>

### 2. 내 주변 부스
현재 위치에서 가까운 부스를 거리순으로 보여 줍니다. 음식 · 체험 · 판매로 나눠 볼 수 있습니다.

<p align="center"><img src="docs/images/feature-nearby.webp" alt="내 주변 부스" width="100%"></p>

<br>

### 3. 공연 일정
메인 무대와 버스킹을 나눠 시간순으로 보여 주고, 지금 진행 중인 공연을 표시합니다.

<p align="center"><img src="docs/images/feature-schedule.webp" alt="공연 일정" width="100%"></p>

<br>

### 4. 더보기
공지, 푸드트럭, 놀이기구, 포토부스, 협찬사, 공식 SNS를 한곳에 모았습니다.

<p align="center"><img src="docs/images/feature-more.webp" alt="더보기" width="100%"></p>

<br>

이 밖에 부스 이름 · 메뉴 검색과 카카오맵 길찾기 링크가 있습니다. 모바일은 하단 탭 바, PC는 좌측 사이드바로 화면을 따로 구성했습니다.

<br>

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| Frontend | React 19 · TypeScript · Vite |
| 지도 · 위치 | 캠퍼스 지도 컴포넌트 · Geolocation API · 카카오맵 링크 |
| 배포 | Vercel (GitHub 연동 자동 배포) |
| 측정 | Vercel Web Analytics · Speed Insights |

<br>

## 실행

```bash
npm install
npm run dev
```
