# 📊 설문조사 기반 데이터 공유 플랫폼

> 설문을 생성하고 응답 데이터를 수집·분석하며, 공개 범위에 따라 결과를 공유할 수 있는 플랫폼입니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2022.09.05 – 2022.12.13 |
| 형태 | 가천대학교–카카오엔터프라이즈 팀 프로젝트 |
| 팀 구성 | 4명 |
| 담당 역할 | 그룹 관리 |
| 프로젝트 저장소 | [uRibbon/survey_platform_project](https://github.com/uRibbon/survey_platform_project) |

## 🎯 Project Overview

- 설문 제작 및 답변 수집
- 설문 결과 통계 제공
- 공개 범위에 따른 설문 결과 열람
- 설문 응답 데이터 엑셀 다운로드
- 그룹을 통한 설문 대상자 관리

## 👩🏻‍💻 My Contribution — Group Management

팀 내에서 **그룹 관리 기능**을 담당했습니다.

### 구현 기능

| 기능 | 설명 |
|---|---|
| 그룹 목록 조회 | 사용자의 그룹 목록을 페이지 단위로 조회 |
| 그룹 생성 | 그룹 정보를 전달받아 신규 그룹 등록 |
| 그룹 상세 조회 | 특정 그룹의 상세 정보와 참여자 정보 조회 |
| 그룹 삭제 | 그룹 참여자가 없는 경우 삭제 처리 |
| 그룹 참여 | 사용자와 그룹의 참여 관계 등록 |
| 참여 여부 확인 | 특정 사용자의 그룹 참여 여부 조회 |

### 주요 구현 내용

**1. 그룹과 사용자 관계 관리**
- 그룹 정보와 사용자 정보를 연결하는 관계 데이터 처리
- 그룹 참여 요청 시 사용자와 그룹의 연결 정보 저장

**2. 삭제 가능 조건 적용**
- 그룹 삭제 요청 시 참여자 존재 여부 확인
- 참여자가 없는 경우에만 삭제 처리하고, 참여자가 존재하면 삭제 불가 응답

**3. API와 서비스 로직 분리**
- Controller에서 그룹 관련 요청을 처리
- Service에서 그룹 생성·조회·삭제 등 비즈니스 로직 수행
- Repository를 통해 그룹 및 사용자 관계 데이터 처리

## 🧰 Project Tech Stack

### Backend
- Java 11
- Spring Boot 2.7.5
- Spring Data JPA
- QueryDSL
- Spring Cloud
- OpenFeign
- Kafka
- Eureka
- Keycloak

### Database & Infrastructure
- MariaDB
- Docker
- Jenkins
- Argo CD
- Kubernetes
- Kakao i Cloud

### Frontend
- React

> 위 기술 스택은 프로젝트 전체의 README와 빌드 설정을 기준으로 정리했습니다. 개인 담당 범위는 그룹 관리 기능입니다.

## 💡 What I Learned

- 화면 기능을 데이터 모델과 API, 서비스 로직으로 연결하는 경험
- 그룹과 사용자 사이의 관계 데이터를 처리하는 방법
- 단순 CRUD를 넘어 업무 규칙에 따라 처리 결과를 제어하는 방법
- 여러 서비스가 연결된 프로젝트에서 담당 도메인의 역할을 이해하는 중요성

## 🔗 Links

- [전체 프로젝트 README](https://github.com/uRibbon/survey_platform_project)
- [그룹 관리 Controller](https://github.com/uRibbon/survey_platform_project/tree/main/survey_platform_backend_auth/src/main/java/com/cloud/auth/controller)
