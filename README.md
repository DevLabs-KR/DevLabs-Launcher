<p align="center"><sub>DEVLABS &nbsp; / &nbsp; WORLD PLATFORM</sub></p>

<h1 align="center">DevLabs Launcher</h1>

<p align="center"><strong>서버를 만나는 순간부터, 게임에 접속하기까지.</strong></p>

<p align="center">Minecraft: Java Edition 모드 서버를 위한 Windows 데스크톱 런처</p>

<p align="center">
  <a href="#프로젝트">프로젝트</a> &nbsp;·&nbsp;
  <a href="#인터페이스">인터페이스</a> &nbsp;·&nbsp;
  <a href="DESIGN.md">디자인 노트</a> &nbsp;·&nbsp;
  <a href="#서비스-정책">서비스 정책</a>
</p>

<br>

![DevLabs Launcher 홈 화면](screenshots/Home.webp)

<sub>01 &nbsp; / &nbsp; HOME — ELYSIUM, RPG SEASON 01</sub>

<br>

## 프로젝트

DevLabs Launcher는 서버마다 다른 게임 환경을 한곳에서 관리하기 위해 개발하고 있습니다. 서버 선택부터 계정 연결, 모드팩 설치와 업데이트, 게임 실행까지의 과정을 하나의 인터페이스로 연결합니다.

서버의 세계관은 화면마다 다르게 표현하되, 탐색과 조작 방식은 일관되게 유지합니다. 플레이어가 설치나 환경 설정에 쓰는 시간을 줄이고 게임에 집중할 수 있도록 하는 것이 개발의 출발점입니다.

**비공식 프로젝트 안내** — DevLabs Launcher는 Mojang Studios 또는 Microsoft의 공식 Minecraft 제품이나 서비스가 아니며, 두 회사의 승인·제휴를 나타내지 않습니다. Minecraft 및 관련 상표의 권리는 각 권리자에게 있습니다.

| | |
| :--- | :--- |
| 제품 | DevLabs Launcher / Native Edition |
| 플랫폼 | Windows |
| 대상 | Minecraft: Java Edition 모드 서버 |
| 상태 | 정식 배포 전 개발 단계 |
| 공개 범위 | 제품 소개, 디자인 스크린샷, 정책 및 개발 문서 |

### 주요 개발 범위

| 기능 | 설계 및 개발 방향 |
| :--- | :--- |
| 계정 | Microsoft 로그인, Xbox 및 Minecraft 인증, 프로필과 정품 소유권 확인 |
| 게임 환경 | Minecraft 버전 및 Java 런타임 관리, Fabric·Forge·NeoForge 기반 환경 구성 |
| 서버 콘텐츠 | 서버별 파일 구성, 모드팩 설치 및 업데이트 |
| 다운로드 | 진행 상태, 파일 검증, 전송 관리 |
| 설정 | 메모리 할당, 게임 해상도, 테마 및 사용자 환경 |
| 런처 배포 | 공식 버전 확인과 업데이트, Windows 포터블 배포 지향 |

Rust 기반 런처 엔진을 중심으로 개발을 진행하고 있습니다. 위 항목은 프로젝트의 개발 범위이며, 개별 기능의 검증 완료나 정식 지원을 뜻하지 않습니다. Minecraft Services API 사용 승인 및 전체 인증 흐름의 검증은 별도로 확인해야 합니다.

<br>

## 인터페이스

배경과 서버 타이틀에는 충분한 공간을 두고, 접속 상태와 실행 동작은 하단에 모았습니다. 계정과 설정, 설치 관리처럼 목적이 다른 화면에서도 같은 탐색 구조와 시각적 규칙을 유지합니다.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/Login.webp"><img src="screenshots/Login.webp" alt="계정 연결 화면" width="100%"></a>
      <br><sub>02 &nbsp; / &nbsp; ACCOUNT</sub>
      <h4>계정 연결</h4>
      Microsoft 로그인에 집중할 수 있도록 주요 행동을 하나로 정리했습니다. 비대칭 레이아웃과 세계관 이미지가 홈의 분위기를 이어갑니다.
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/Download.webp"><img src="screenshots/Download.webp" alt="다운로드 관리 화면" width="100%"></a>
      <br><sub>03 &nbsp; / &nbsp; DOWNLOAD</sub>
      <h4>다운로드 관리</h4>
      설치 단계와 전송 정보를 분리했습니다. 진행률, 현재 상태, 세부 작업을 한 화면에서 구분할 수 있도록 구성했습니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/Setting.webp"><img src="screenshots/Setting.webp" alt="런처 설정 화면" width="100%"></a>
      <br><sub>04 &nbsp; / &nbsp; PREFERENCES</sub>
      <h4>런처 설정</h4>
      왼쪽에는 설정 분류를, 오른쪽에는 세부 항목을 배치했습니다. 항목별 설명과 조작 영역의 위치를 일정하게 유지합니다.
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/News%26Updates.webp"><img src="screenshots/News%26Updates.webp" alt="뉴스 및 업데이트 화면" width="100%"></a>
      <br><sub>05 &nbsp; / &nbsp; NEWS &amp; UPDATES</sub>
      <h4>뉴스 및 업데이트</h4>
      공지와 패치노트, 이벤트를 이미지 중심의 카드로 구성했습니다. 별도의 레이어에서 콘텐츠를 탐색하되 기존 화면의 맥락은 유지합니다.
    </td>
  </tr>
</table>

<sub>이미지를 선택하면 원본을 확인할 수 있습니다. 공개 화면은 개발 중인 디자인이며 표시된 서버 정보나 기능의 실제 운영 상태를 보증하지 않습니다.</sub>

<br>

## 디자인

서버의 배경 이미지를 화면의 중심에 두고, 정보의 성격에 따라 명암과 흐림의 정도를 조절했습니다. 반투명 패널과 얇은 경계선은 필요한 정보만 구분하는 데 사용합니다. 색상보다 제목의 크기와 정렬, 여백을 우선하여 화면의 위계를 정리합니다.

계정 연결부터 다운로드, 설정, 뉴스에 이르기까지 각각의 화면이 같은 제품처럼 느껴지도록 구성했습니다. 세부적인 설계 기준과 화면별 의도는 [디자인 노트](DESIGN.md)에 기록합니다.

<br>

## 개발 및 인증

Microsoft OAuth 2.0 Authorization Code Flow(PKCE), Xbox Live 및 XSTS 인증, Minecraft 액세스 토큰 발급과 소유권·프로필 조회를 지원하는 방향으로 개발하고 있습니다. 인증은 Microsoft의 공식 페이지를 이용하며 런처가 Microsoft 계정 비밀번호를 직접 수집하지 않도록 설계합니다. 자체 등록한 애플리케이션 클라이언트 ID와 안전한 로컬 인증 저장을 사용하도록 개발하며, 실제 구현 및 API 권한은 출시 전에 확인합니다.

Minecraft 게임 및 제3자 콘텐츠의 이용과 배포는 각 권리자의 조건에 따릅니다. 정식 실행 파일과 배포 경로는 확정 후 이 저장소에 안내합니다. 현재 화면 및 문서 공개가 정식 배포를 의미하지는 않습니다.

<br>

## 서비스 정책

| 문서 | 내용 |
| :--- | :--- |
| [개인정보처리방침](PRIVACY.md) | 개인정보 처리 및 권리 행사 · 출시 전 공개 초안 |
| [최종 사용자 사용권 계약](EULA.md) | 런처 사용권 및 서비스 이용 조건 · 출시 전 공개 초안 |
| [저작권 및 이용 정책](COPYRIGHT.md) | 지식재산권, 브랜드 사용 및 권리 침해 대응 |
| [제3자 권리 및 라이선스 고지](THIRD_PARTY_NOTICES.md) | 외부 소프트웨어 및 콘텐츠 권리 안내 |
| [보안 취약점 신고](SECURITY.md) | 취약점 비공개 제보 및 대응 절차 |
| [변경 이력](CHANGELOG.md) | 공개 문서 및 제품 변경 사항 |

본 저장소는 오픈소스 저장소나 무료 디자인 리소스가 아닙니다. DevLabs가 정당하게 권리를 보유하는 창작물의 무단 복제·변형·2차 가공·재배포 및 공식 제품 사칭 등 권리 침해를 금지합니다. 침해가 확인되면 사용 중단 요청과 플랫폼 신고, 손해배상 청구 등 법이 허용하는 민·형사상 조치를 포함하여 강력하게 대응합니다. 법령, 제3자 라이선스 및 GitHub 약관에 따라 허용되는 이용은 예외입니다.

<br>

---

**devlabs.**  
<sub>WORLD PLATFORM &nbsp; / &nbsp; NATIVE EDITION</sub>

프로젝트 · API 검토 · 권리 관련 문의  
[devlabs.kr@gmail.com](mailto:devlabs.kr@gmail.com)

<sub>© 2026 DevLabs. All rights reserved.</sub>
