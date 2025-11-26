<div align="center">

# 🎓 역할 기반 학사관리 시스템  
Role-Based Academic Management System  
**Python / OOP / JSON Based Academic Platform**  

### 파이썬기초및실습 – 기말대체 프로젝트  
**Team 와해(渦解)**

</div>

---

# 📌 프로젝트 개요

본 프로젝트는 **학생(Student)**, **교수(Professor)**, **행정직원(Admin)**  
세 사용자 역할이 각각 필요한 기능을 수행할 수 있는  
**통합 학사관리 시스템(Academic Management System)** 입니다.

본 시스템은 Python 기반으로 제작되었으며  
**객체지향(OOP) 설계, 모듈화 구조, JSON 기반 데이터 연동**을 통해  
학사생활에서 필요한 핵심 기능들을 간단한 콘솔 환경에서 구현하였습니다.

---

# 🧩 개발 목적

- 역할별로 다른 학사 기능을 제공하는 통합 시스템 제작  
- JSON 데이터를 통한 경량 스토리지 구조 실습  
- Python OOP 클래스 구조 기반 설계 능력 향상  
- 실제 학사관리 기능을 단순화하여 콘솔 기반으로 모델링  

---

# 🗂️ 시스템 주요 기능

## 👨‍🎓 **학생(Student) 기능**
- 수강신청 / 수강취소  
- 시간표 조회  
- 성적 조회  
- 공지사항 열람  
- 내 정보 수정  

## 👨‍🏫 **교수(Professor) 기능**
- 담당 강의 목록 조회  
- 수강생 명단 확인  
- 성적 입력  
- 공지사항 등록  

## 🧑‍💼 **행정직원(Admin) 기능**
- 강의 개설 / 삭제  
- 전체 사용자 조회  
- 기본 시스템 데이터 관리  

---

# 🏗️ 시스템 구조

academic_system/
│
├─ main.py # 실행 파일 / 로그인 / JSON 연동
├─ data.py # 전역 데이터 저장소
│
├─ user_base.py # User 부모 클래스
├─ student.py # 학생 클래스 + 메뉴
├─ professor.py # 교수 클래스 + 메뉴
├─ admin.py # 행정직원 클래스 + 메뉴
│
├─ unified_users.json # 사용자 통합 JSON
└─ courses.json (옵션) # 강의 데이터

---

# 🔧 실행 방법

### 1. 저장소 클론
```bash
git clone https://github.com/username/academic_system.git
cd academic_system
python main.py
💾 JSON 연동 구조
✔ 프로그램 실행 시

unified_users.json 로딩

Student / Professor / Admin 객체 자동 생성

data.users에 저장

로그인 후 사용자별 menu() 실행

✔ 프로그램 종료 시

현재 상태를 다시 JSON 파일로 저장하여
데이터 영속성(Persistence) 보존

🧱 클래스 구조 (OOP Architecture)
User
│
├─ Student
│    ├─ register_course()
│    ├─ cancel_course()
│    ├─ show_timetable()
│    └─ show_grades()
│
├─ Professor
│    ├─ input_grade()
│    ├─ write_notice()
│    └─ show_students()
│
└─ Admin
     ├─ create_course()
     ├─ delete_course()
     └─ list_users()

📊 UML 개요 (팀 자체 제작)
1) Use Case Diagram

(SD 스타일, 발표자료용 간결 버전)


2) Class Diagram

(User 상속 구조 중심)


🔍 개발 진행 과정 (4주차 팀 활동 기록)
📅 1주차 – 요구사항 분석 / 구조 설계

역할별 기능 정의(Student/Professor/Admin)

JSON 기반 저장 구조 확정

UML 개념 스케치 작성

팀 역할 분담 및 GitHub 초기 세팅

📅 2주차 – 클래스 · JSON 구조 설계

User → Student / Professor / Admin 상속 구조 완성

unified_users.json 설계

student.py, professor.py, admin.py 기본 코드 작성

📅 3주차 – 기능 구현 및 통합

로그인 기능 완성

JSON → 객체 자동 생성 로직 구현

학생/교수/행정직원 메뉴 기능 70% 개발 완료

수강신청, 공지등록 등 핵심 기능 작동 확인

📅 4주차 – 전체 통합 / 발표 자료 제작

JSON 기반 전체 로직 검증 완료

SD UML 다이어그램 제작

README(과제 제출용) 정리

PPT 발표자료 및 시연 흐름 정리

⚙ 성능 · 테스트 관련 참고

프로젝트 특성상 다음처럼 테스트 가능:

JSON 로딩 시간 측정

메뉴 기능 반복 호출 테스트

공지사항/수강신청 대량 생성 스트레스 테스트

(선택 사항이며 과제에서 요구 시만 포함)

👥 Team 와해(渦解) 소개
역할	구성원
팀장	임지후
총괄	나지수
개발	김재영, 송제용, 장현준, 정종빈, 최혁
발표자료	정종빈, 나지수
<div align="center">
🎓 역할 기반 학사관리 시스템

Team 와해(渦解)
감사합니다.

</div> ```
