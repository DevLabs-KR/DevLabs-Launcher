<p align="center"><sub>DEVLABS &nbsp; / &nbsp; WORLD PLATFORM</sub></p>

<h1 align="center">DevLabs Launcher</h1>

<p align="center">
  Minecraft: Java Edition을 위한 커스텀 데스크톱 런처<br>
  세계관에서 시작해 플레이로 이어지는 경험을 설계합니다.
</p>

<p align="center">
  <a href="#프로젝트-소개">프로젝트 소개</a> &nbsp;·&nbsp;
  <a href="#인터페이스">인터페이스</a> &nbsp;·&nbsp;
  <a href="DESIGN.md">디자인 노트</a> &nbsp;·&nbsp;
  <a href="COPYRIGHT.md">저작권</a> &nbsp;·&nbsp;
  <a href="PRIVACY.md">개인정보처리방침</a> &nbsp;·&nbsp;
  <a href="EULA.md">EULA</a>
</p>

<br>

![DevLabs Launcher — Elysium 홈 화면](screenshots/Home.webp)

<sub>FIG. 01 &nbsp; / &nbsp; HOME — ELYSIUM, RPG SEASON 01</sub>

<br>

## 프로젝트 소개

DevLabs Launcher는 Minecraft: Java Edition 서버의 접속 환경을 하나의 데스크톱 애플리케이션으로 통합하는 프로젝트입니다. 서버 탐색과 계정 연결, 게임 환경 구성, 설치 및 업데이트 관리를 일관된 인터페이스 안에서 제공하는 것을 목표로 합니다.

우리는 런처가 게임과 분리된 도구로 느껴지지 않기를 바랍니다. 서버마다 다른 세계관을 화면의 중심에 두고, 플레이에 필요한 기능은 그 주변에 배치했습니다. 게임에 접속하기 전의 짧은 시간도 서비스 경험의 일부로 다룹니다.

| 구분 | 내용 |
| :--- | :--- |
| 프로젝트 | DevLabs Launcher / Native Edition |
| 플랫폼 | Windows |
| 대상 | Minecraft: Java Edition 모드 서버 |
| 개발 상태 | 정식 배포 전 개발 단계 |
| 공개 범위 | UI/UX 디자인 및 프로젝트 문서 |

<br>

## 디자인 방향

### 세계관을 중심으로

서버 이미지는 단순한 장식이 아니라 화면의 분위기를 결정하는 요소입니다. 홈에서는 풍경의 스케일을 살리고, 설정이나 다운로드 화면에서는 같은 계열의 배경을 흐리게 처리해 정보가 먼저 읽히도록 구성했습니다.

### 기능은 필요한 만큼 드러나도록

제목의 크기, 정보의 배열, 표면의 명암만으로 우선순위가 전달되도록 설계했습니다. 색상은 최소한으로 사용하며 서버 상태나 작업 완료처럼 의미가 있는 정보에 강조를 집중합니다. 반투명 패널과 얇은 경계선은 화면을 여러 조각으로 나누기보다 하나의 공간 안에서 기능을 구분하기 위한 선택입니다.

세부 설계 기준은 [디자인 노트](DESIGN.md)에 정리했습니다.

<br>

## 인터페이스

홈에서는 서버 선택, 접속 상태와 지연 시간, 실행 동작을 하단에 모아 배경과 서버 타이틀에 충분한 공간을 확보했습니다. 계정 연결 이후의 사용 흐름 역시 상단의 공통 탐색 구조를 따릅니다.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/Login.webp"><img src="screenshots/Login.webp" alt="계정 연결 화면" width="100%"></a>
      <br><sub>FIG. 02 &nbsp; / &nbsp; ACCOUNT</sub>
      <h4>계정 연결</h4>
      Microsoft 로그인에 집중할 수 있도록 주요 행동을 하나로 정리했습니다. 비대칭 레이아웃과 세계관 이미지가 홈의 분위기를 이어갑니다.
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/Download.webp"><img src="screenshots/Download.webp" alt="다운로드 관리 화면" width="100%"></a>
      <br><sub>FIG. 03 &nbsp; / &nbsp; DOWNLOAD</sub>
      <h4>다운로드 관리</h4>
      설치 단계와 전송 정보를 분리했습니다. 진행률, 현재 상태, 세부 작업을 한 화면에서 구분할 수 있도록 구성했습니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/Setting.webp"><img src="screenshots/Setting.webp" alt="런처 설정 화면" width="100%"></a>
      <br><sub>FIG. 04 &nbsp; / &nbsp; PREFERENCES</sub>
      <h4>런처 설정</h4>
      왼쪽에는 설정 분류를, 오른쪽에는 세부 항목을 배치했습니다. 항목별 설명과 조작 영역의 위치를 일정하게 유지합니다.
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/News%26Updates.webp"><img src="screenshots/News%26Updates.webp" alt="뉴스 및 업데이트 화면" width="100%"></a>
      <br><sub>FIG. 05 &nbsp; / &nbsp; NEWS &amp; UPDATES</sub>
      <h4>뉴스 및 업데이트</h4>
      공지와 패치노트, 이벤트를 이미지 중심의 카드로 구성했습니다. 별도의 레이어에서 콘텐츠를 탐색하되 기존 화면의 맥락은 유지합니다.
    </td>
  </tr>
</table>

<sub>스크린샷을 선택하면 원본 크기로 확인할 수 있습니다. 화면은 개발 중인 디자인을 소개하며 표시된 서버 정보와 기능의 실제 운영 상태를 보증하지 않습니다.</sub>

<br>

## 개발 및 서비스 안내

본 저장소는 프로젝트의 디자인과 개발 방향을 공개하는 공간입니다. 런처의 소스코드, 편집 가능한 디자인 원본 및 재사용 가능한 리소스는 공개 대상에 포함하지 않습니다.

### 계정 인증 및 Minecraft API

정품 Minecraft 계정을 이용한 인증과 게임 실행을 지원하기 위해 Microsoft OAuth 2.0 Authorization Code Flow(PKCE), Xbox Live 및 XSTS 인증, Minecraft 액세스 토큰 발급, 소유권 확인 및 프로필 조회를 목표로 개발하고 있습니다.

런처는 Microsoft 계정 비밀번호를 직접 수집하지 않도록 설계되며, 인증 토큰의 안전한 저장과 자체 등록된 Microsoft 애플리케이션 클라이언트 ID 사용을 지향합니다. API 연동 및 승인 상태는 별도로 확인되어야 합니다.

### 서비스 정책

| 문서 | 안내 |
| :--- | :--- |
| [개인정보처리방침](PRIVACY.md) | 개인정보 처리 목적, 저장 및 보호, 외부 서비스, 권리 행사 |
| [최종 사용자 사용권 계약 (EULA)](EULA.md) | 런처 사용권, 이용 제한, 업데이트 및 책임 |

<br>

## 저작권 및 이용 정책

**Copyright © 2026 DevLabs. All rights reserved.**

본 저장소는 오픈소스 프로젝트나 무료 디자인 리소스가 아닙니다. DevLabs가 독자적으로 창작하고 정당하게 권리를 보유하는 디자인 표현 및 공개 자료에 관한 모든 권리는 해당 권리자에게 유보됩니다.

사전 서면 허가 없이 보호되는 디자인 표현이나 화면 구성, 이미지를 복제·모방·변형·2차 가공·재배포하거나 다른 프로젝트에 무단으로 적용하는 등 권리를 침해하는 행위를 금지합니다. 상업적 이용과 비상업적 이용에 동일하게 적용되며, 출처 표기만으로 이용 권한이 부여되지는 않습니다.

**권리 침해가 확인될 경우 증거 확보, 사용 중단 및 삭제 요청, 플랫폼 신고, 손해배상 청구 등 관련 법령이 허용하는 범위에서 필요한 민·형사상 절차를 포함하여 강력하게 대응합니다.**

GitHub 서비스 약관에 따라 허용되는 열람 및 포크와 관련 법령이 허용하는 이용은 예외입니다. 보호 범위 및 세부 대응 방침은 [저작권 및 이용 정책](COPYRIGHT.md)을 참고해 주세요.

<br>

---

<p>
  <strong>devlabs.</strong><br>
  <sub>WORLD PLATFORM &nbsp; / &nbsp; NATIVE EDITION</sub>
</p>

프로젝트 및 API 검토 문의: [devlabs.kr@gmail.com](mailto:devlabs.kr@gmail.com)

<sub>DevLabs Launcher는 독립적으로 개발하는 비공식 프로젝트입니다. Mojang Studios 또는 Microsoft의 공식 제품이나 제휴 프로젝트가 아니며, 제3자 상표와 콘텐츠의 권리는 각 권리자에게 있습니다.</sub>

<sub>© 2026 DevLabs. All rights reserved.</sub>
