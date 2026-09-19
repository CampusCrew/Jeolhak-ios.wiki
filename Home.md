# 🏫 절약학개론 (Jeolhak) Wiki

<div align="center">
  <img src="https://github.com/user-attachments/assets/812e80de-5bb4-4993-86c7-004c56ea0434" width="800" alt="절약학개론 소개 배너"/>

  <b> 대학가 할인 정보, 흩어져 있지 말고 지도 위에서 한눈에. </b>

  <p> 프로젝트의 <b>기획 · 회의 · 의사결정 · 트러블슈팅 기록</b>을 모아둔 문서 저장소입니다.</p>
</div>

> 앱 소개, 주요 기능, 기술 스택, 시스템 아키텍처는 저장소 **README**에서 확인하실 수 있습니다.
> 이곳 Wiki는 **"어떻게 만들었는가"** 에 해당하는 과정 기록을 다룹니다.

---

## 📌 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| **프로젝트명** | 거지생존단 — 절약학개론 |
| **소속** | 원광대학교 컴퓨터소프트웨어공학과 캡스톤디자인(종합설계) |
| **지도교수** | 박혁규 교수님 |
| **수행기간** | 2025.03.07 ~ 2025.06.13 (약 3개월) |
| **성과** | 원광대학교 2025학년도 1학기 캡스톤디자인 경진대회 출품 |

---

## 🗂️ 기획 & 의사결정 문서

| 문서 | 내용 |
| --- | --- |
| [🧭 프로젝트 설명서](./프로젝트-설명서) | 문제 정의 · 목표 · 기술 스택 · 협업 방식 · 선행연구 조사 |
| [🗺️ 프로젝트 구상도 (기능 리스트)](./프로젝트-구상도) | 초기 기능 기획 및 화면 아이디어 |
| [🎨 디자인 구상](./디자인-구상) | 화면별 UI/UX 구상 |
| [🧩 프로젝트 진행 전략](./프로젝트-진행-전략) | 팀원 역량에 따른 역할 분배 및 협업 프로세스 설계 |
| [✅ To do List](./TodoList) | 최종 스프린트 작업 분배 |
| [🔭 향후 개선사항](./향후-개선사항) | 실 서비스 운영을 위한 보완 계획 |

---

## 🗃️ 회의록

| 주차 | 날짜 | 회의록 |
| --- | --- | --- |
| 1주차 | 03.07 (Kick-off) | [바로가기](./2025-03-07-킥오프-회의록) |
| 2주차 | 03.13 | [바로가기](./2025-03-13-회의록) |
| 3주차 | 03.20 | [바로가기](./2025-03-20-회의록) |

> 3.27 ~ 5.8 사이 회의는 노션 상 별도 텍스트 기록 없이 구두/스프린트 보드 기반으로 진행되어, 본 Wiki에는 실제 내용이 있는 킥오프~3주차 회의록만 옮겨두었습니다. 이후 진행 상황은 [To do List](./TodoList)와 각 기능별 트러블슈팅 문서로 대신합니다.

---

## 💡 개발 경험 & 트러블슈팅

<div align="center">
  <img src="https://github.com/user-attachments/assets/ec7832ff-653a-4433-a3bd-3290b60a6653" width="800" alt="개발 트러블슈팅 경험"/>
</div>

| 문서 | 내용 |
| --- | --- |
| [💀 좌표 변환 & 이미지 캐싱 문제 해결 과정](./문제해결과정-좌표변환) | 주소만 있는 매장 데이터를 좌표로 전처리하고, 썸네일 이미지 API 호출을 **88.75% 절감**한 과정. Android 지도-바텀시트 동기화, Spring MVC 구조화 경험도 함께 정리 |
| [🧢 개발 회고 — 바텀 카드뷰 컴포넌트 설계](./개발-회고) | 홈/관심 화면 공통 카드뷰를 재사용 가능하게 설계한 회고 |
| [✅ APNs 설정 가이드](./APNs-설정-가이드) | 실제 키 값 없이 정리한 APNs 발급 · 연동 · Xcode 설정 방법 |

---

## 🧻 API 명세

| 문서 | 내용 |
| --- | --- |
| [🧻 API 명세서](./API-명세서) | iOS · Android 공통 Spring Boot 서버 API 요청/응답 스펙 |

---

## 👥 팀원 소개

<table align="center">
  <tr>
    <td align="center"><img src="https://avatars.githubusercontent.com/u/62231651?v=4" width="120" height="120"/></td>
    <td align="center"><img src="https://avatars.githubusercontent.com/u/89891115?v=4" width="120" height="120"/></td>
    <td align="center"><img src="https://avatars.githubusercontent.com/u/103913165?v=4" width="120" height="120"/></td>
    <td align="center"><img src="https://avatars.githubusercontent.com/u/82390197?v=4" width="120" height="120"/></td>
  </tr>
  <tr>
    <td align="center">윤대현<br/><a href="https://github.com/YunDaeHyeon">@YunDaeHyeon</a></td>
    <td align="center">신용재<br/><a href="https://github.com/YoungJae01">@YoungJae01</a></td>
    <td align="center">김혜진<br/><a href="https://github.com/hyejin27">@hyejin27</a></td>
    <td align="center">봉가은<br/><a href="https://github.com/pongaun">@pongaun</a></td>
  </tr>
  <tr>
    <td align="center"><b>팀장 / PM</b><br/>iOS 개발<br/>서버(API)<br/>CI/CD</td>
    <td align="center"><b>팀원</b><br/>Android 개발<br/>UI/UX</td>
    <td align="center"><b>팀원</b><br/>백엔드<br/>API 구축<br/>데이터베이스</td>
    <td align="center"><b>팀원</b><br/>백엔드<br/>API 구축</td>
  </tr>
</table>
