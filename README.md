# 🎵 SOUND KLOUD 미디어 플레이어 — 로그인 · 계정 관리 파트

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white"/>
</p>

<p align="center">
  음원을 업로드 · 검색 · 재생하고 실시간 파형을 보여 주는 음원 플랫폼과 2덱 DJ 믹싱 프로그램에서<br/>
  <b>로그인 · 회원가입 · 계정 관리 · 화면 전환</b>을 맡았습니다.
</p>

<p align="center">
  모블평생교육원 1차 프로젝트 · 2026.08.10 ~ 08.21 · 6명
</p>

---

## 📌 프로젝트 개요

팀 프로젝트는 음원 플랫폼(SOUND KLOUD)과 2덱 DJ 믹싱 프로그램입니다 (C# WinForms, MySQL, NAudio).

저는 프로그램에 들어가는 첫 관문인 **로그인 · 회원가입 · 계정 찾기 · 회원정보 수정**과, 화면 사이를 오가는 **공통 뒤로가기 · 로그아웃**을 맡았습니다. 이 저장소에는 **제가 맡은 부분만** 있습니다.

<p align="center">
  <img src="docs/images/login.jpg" width="70%"/><br/>
  <sub>로그인 화면</sub>
</p>

## 🎥 시연 영상

[![시연 영상](https://img.youtube.com/vi/ZUGbISKqVHE/0.jpg)](https://youtu.be/ZUGbISKqVHE)

▶ [시연 영상 보러가기](https://youtu.be/ZUGbISKqVHE)

---

## ⚙️ 주요 기능 (내 담당)

| 구분 | 한 일 |
|---|---|
| 로그인 | 입력값 검사, member 테이블 조회로 아이디·비밀번호 확인 (MySQL 파라미터 바인딩), 로그인 정보를 `UserSession`에 저장, 게스트 접속 |
| 회원가입 | 입력값 검사, 비밀번호 확인 비교, 개인정보 수집 동의 확인 후 가입 |
| 계정 찾기 | 이름 + 전화번호로 아이디 조회, 회원정보 확인 후 비밀번호 재설정 |
| 회원정보 수정 | 프로필 아이콘 4종 선택, 현재 비밀번호 확인 후 비밀번호 변경, 전화번호 변경 |
| 화면 전환 | 메뉴 화면(Mixing / SoundCloud 선택), 공통 뒤로가기·로그아웃(`AppNavigation`) |
| 협업 | 팀 GitHub 저장소와 개인 브랜치 6개 → test → main 통합 흐름, 업로드 안내 README |

| 회원가입 | 아이디 찾기 · 비밀번호 재설정 |
|---|---|
| ![회원가입](docs/images/signup.jpg) | ![계정 찾기](docs/images/find.jpg) |

| 메뉴 화면 | 회원정보 수정 |
|---|---|
| ![메뉴](docs/images/profile.jpg) | ![회원정보 수정](docs/images/edit.jpg) |

---

## 💡 구현 포인트

- **비밀번호 변경:** `UPDATE member SET password=@new WHERE user_id=@id AND password=@current` 처럼 현재 비밀번호를 조건에 넣고, 바뀐 행 수가 0이면 실패로 안내합니다.
- **SQL 관리:** member 테이블 SQL을 `MemberRepository`, 실행을 `DBHelper`로 모아 화면 코드에 SQL이 흩어지지 않게 했습니다 (`standalone_login`).
- **뒤로가기:** 이전 화면(Owner) → 메뉴 화면 → 로그인 순서로 돌아갈 곳을 찾습니다.
- **로그아웃:** 세션을 비우고 로그인 창을 뺀 나머지 화면을 닫습니다.

---

## 🧩 문제 해결

| 문제 | 원인 | 해결 |
|------|------|------|
| **로그아웃하면 프로그램이 꺼짐** | 메뉴 화면이 닫히면 프로그램 전체가 끝나도록 되어 있어서, 로그아웃으로 화면을 닫아도 종료됨 | 화면 이동 중임을 표시하는 `isNavigating` 플래그를 넣어 X 버튼으로 닫을 때만 종료하고, 로그아웃은 로그인 창으로 돌아가게 함 |
| **화면마다 다른 뒤로가기** | 화면마다 뒤로가기 · 로그아웃을 따로 만들어, 이전 화면이 이미 닫혀 있으면 돌아갈 곳이 없음 | 공통 `AppNavigation`으로 통일 |

---

## 🔄 화면 흐름

```
로그인 ─┬─ 회원가입
        ├─ 계정 찾기 (아이디 찾기 · 비밀번호 재설정)
        ├─ 게스트 접속 ─┐
        └─ 로그인 성공 ─┴→ 메뉴 화면 (Mixing / SoundCloud) ─→ 팀원 화면 (DJ 믹싱 · 음원 플랫폼)
                               └─ 회원정보 수정          ↑ 공통 뒤로가기 · 로그아웃 (AppNavigation)
```

---

## 📁 프로젝트 구조

```
media-player-login-account/
├── src/                 # 팀 최종 프로젝트에 들어간 내 화면 (Login, SignUp, FindAccount, ProfileEdit, Choice, AppNavigation, UserSession)
├── standalone_login/    # 통합 전에 따로 만든 로그인 단독 프로젝트 (login1_0811.sln)
├── db/                  # 처음 작성한 member 테이블 SQL
└── docs/images/         # 화면 캡처
```

> `src`는 팀 전체 프로젝트의 일부라 이 폴더만으로는 빌드되지 않습니다 (메뉴 화면이 팀원이 만든 DJ 믹싱·음원 플랫폼 화면을 엽니다). 단독으로 실행해 보려면 `standalone_login`을 사용하세요.

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **화면** | C#, WinForms (.NET) |
| **DB** | MySQL, `MySql.Data` (파라미터 바인딩) |
| **협업** | Git · GitHub (개인 브랜치 → test → main) |

---

## 🔧 실행 방법 (standalone_login)

1. MySQL에서 `db/member_schema.sql`을 실행해 `djing` 데이터베이스와 member 테이블을 만듭니다.
2. `DBHelper.cs`의 접속 문자열에서 `YOUR_PASSWORD`를 본인 MySQL 비밀번호로 바꿉니다.
3. Visual Studio 2022에서 `login1_0811.sln`을 열고 실행합니다 (NuGet `MySql.Data` 필요).

---

## 👥 팀 구성

| 이름 | 역할 | 담당 |
|------|------|------|
| 최종현 | 팀장 | 기획, DJ 믹싱 UI, 통합 |
| 공도현 | 부팀장 | 음원 재생 · 파형 · 업로드 · 좋아요 · 댓글 · 마이페이지 |
| 양승희 | 팀원 | 덱 BPM · EQ · Filter · Auto Loop |
| 조영준 | 팀원 | DB, 커뮤니티 |
| 조민경 | 팀원 | DB 설계, 세션 |
| **김하균** | **팀원** | **로그인 · 회원가입 · 계정 관리 · 화면 전환, 팀 GitHub 브랜치 흐름 정리** |

---

## 📝 아쉬운 점

- 비밀번호를 그대로 저장합니다. 해시(BCrypt 등)로 저장하도록 바꿔야 합니다.
- DB 접속 정보를 코드에 직접 썼습니다. 설정 파일로 분리해야 합니다.
- 세션 클래스가 두 개(`SessionManager`, `UserSession`)라 하나로 합치는 것이 맞습니다.
