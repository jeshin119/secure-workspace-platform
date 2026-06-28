# 📑 Secure-Collaboration-Service

> **클라우드 환경에서 접근 통제와 공급망 보안을 강화한 사용자 맞춤형 협업 서비스 개발**
> * **개발 기간:** 2025.07.16 ~ 2025.08.04
> * **개발 인원:** 5인
> * **주요 역할:** **API 및 데이터베이스 설계, FastAPI 기반 백엔드 개발, CI/CD 및 공급망 보안 구성**
> * **사용 기술:** Terraform, AWS(EKS, ECR, DynamoDB, S3, RDS, KMS, CloudWatch, CloudTrail, GuardDuty), FastAPI, GitHub Actions, Postman, ERDCloud
> * **git hub:**  https://github.com/jeshin119/fastapi-safe-slack , https://github.com/j1nseop/Terraform-eks
> * **발표 자료:**  https://docs.google.com/presentation/d/1Y68Nl7-sIHdGcVJPiSEuLomG6lRROikoTd2ujOXB9bc/edit?usp=sharing
> * **API 명세서**: [Postman Documentation](https://documenter.getpostman.com/view/46454605/2sB3B7NDYM)
> * **화면기획서**: [Figma Design](https://www.figma.com/design/ynWWgfetCF9Z4kNvp9UsgJ/aws-%EB%B3%B4%EC%95%88-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-2%EC%B0%A8?node-id=0-1&t=B4JgkOdj2m98knfl-1)
> * **ERD**: [ERDCloud](https://www.erdcloud.com/d/esyuuB6DMhpTR7oED)
---

## 1. 프로젝트 배경 및 목적

### 1-1. 기존 협업 서비스의 보안 취약점
* **기능 중심 설계의 보안 공백:** 기존의 채팅 기반 협업 서비스들은 채널별 권한 제한, 웹 연동 등 실시간 협업 편의성에는 강점을 가지나, 보안적인 관리 요소는 매우 취약함.
* **단조로운 권한 제어 구조:** 대부분의 기존 도구들은 채널 단위로만 권한 제어가 가능하며, 직급별 세부 설정, 파견직 만료일 관리, 관리자 승인 체계 등이 부재함.
* **정밀한 통제 기능 부족:** 협업 중 공유되는 파일이나 접근 시간에 대해 정밀하게 설정을 제한할 수 없어 중요 자산 유출 위험이 존재함.

### 1-2. 해결 전략
* **다차원 세부 접근 통제:** 직급별 접근 제한, 공개/비공개 승인제, 시간 기반 접근 제한, 파일별 개별 권한 설정이 가능한 정밀한 보안 메커니즘을 서비스에 내재화함.
* **보안 점검의 자동화:** 보안 점검 프로세스를 CI/CD 파이프라인에 통합하여, 코드가 배포되기 전 취약점을 자동으로 검출하고 운영 안정성을 확보함.
* **인프라 정책의 코드화:** AWS 보안 설정을 코드화하여 인프라 전체에 일관된 정책을 적용하고 모든 변경 이력을 명확히 관리함.

---

## 2. 시스템 아키텍처 및 기술 스택

### 2-1. 시스템 아키텍처
<img width="755" height="447" alt="image" src="https://github.com/user-attachments/assets/ffbd8b27-77f6-4332-99c2-290a15c6fbd0" />

### 2-2. 기술 스택 및 사용 목적

| 분류 | 기술 스택 | 사용 목적 |
| :--- | :--- | :--- |
| **화면 기획** | **Figma** | 사용자 중심의 업무 프로세스를 시각화하고 화면 구조를 기획함. |
| **클라우드 / 인프라** | **AWS VPC, EKS, ECR** | **VPC:** 독립된 네트워크 공간을 분리하여 외부 위협을 차단함.<br>**EKS:** 안정적인 쿠버네티스 클러스터 환경을 배포하고 컨테이너 런타임을 관리함.<br>**ECR:** 배포를 위한 도커 이미지를 안전하게 보관하는 저장소로 활용함. |
| **데이터베이스 / 스토리지** | **RDS, DynamoDB, S3** | **RDS (MySQL):** 사용자 정보, 직급별 권한, 결재 승인 등 관계형 데이터를 구조화하여 저장함.<br>**DynamoDB:** 채널별 대용량 실시간 채팅 기록을 고속으로 처리하기 위해 NoSQL 구조를 채택함.<br>**S3:** 협업 시 공유되는 대용량 파일을 관리하며, 파일 주소 노출에 대비해 비공개(Private ACL) 설정을 적용함. |
| **백엔드 / 인증** | **FastAPI, JWT, RBAC** | **FastAPI:** 비동기 처리를 통해 실시간 채팅 및 게시글 데이터 요청을 빠르게 처리함.<br>**JWT / RBAC:** 인증을 수행하고 직급별, 파일별 세부 접근 제어를 구현함. |
| **CI/CD / 인프라 코드화** | **Terraform, GitHub Actions** | **Terraform:** AWS 인프라 및 보안 정책을 코드화하여 관리함.<br>**GitHub Actions:** 배포 전 취약점 스캔을 포함한 자동화 파이프라인을 구축함. |
| **보안 / 모니터링 관리** | **IAM, CloudWatch,<br>GuardDuty, CloudTrail,<br>KMS** | **IAM:** 서비스 간 접근 권한을 제어함.<br>**CloudWatch:** 인프라 성능 모니터링 및 이상 징후 알림을 설정함.<br>**GuardDuty:** 인프라 내 지능형 위협을 탐지함.<br>**CloudTrail:** 시스템 내 모든 API 호출 이력을 기록하여 투명성을 확보함.<br>**KMS:** 데이터 및 세션 암호화 키를 통합 관리함. |

---

## 3. 핵심 기능 및 개발 내용

### 3-1. API 및 다차원 권한 데이터베이스 설계
* **다차원 권한 모델링:** 기존 채널 단위 통제를 넘어 직급별 세부 설정, 파견직 만료일 관리, 채널별 독립적 관리자 지정을 처리할 수 있는 관계형 데이터베이스 구조를 설계함.
* **시간 및 파일 권한 테이블 구조화:** 시간 기반 접근 제한 정보와 파일마다 개별 권한을 설정할 수 있는 매핑 테이블을 ERDCloud를 통해 스키마로 구축함.

<p align="center">
  <img src="./images/erd.png" alt="Secure Collaboration Service ERD" width="95%">
  <br>
  <sub>10개 테이블로 구성한 ERD — 사용자·직급·워크스페이스·채널·파일·메시지 권한 관계를 다차원으로 모델링</sub>
</p>

<p align="center">
  <img src="./images/workspace-permission.png" alt="워크스페이스 권한 모델" width="85%">
  <br>
  <sub>roles·workspace_members 스키마 — 직급(level)과 파견직(is_contractor·만료일) 조건으로 접근을 차등 제어</sub>
</p>

### 3-2. FastAPI 기반 보안 협업 기능 및 NoSQL 채팅 구현
* **정밀한 역할 기반 접근제어 적용:** 일반적인 접근 통제 외에도 '공개/비공개+승인제', '관리자 승인 필수' 등 업무 프로세스를 반영한 세부 접근 제어 기능을 백엔드 로직으로 구현함.
* **내부자 위협 방지 및 감사 로그 구현:** 권한 오남용과 내부 정보 유출을 탐지하고 추적할 수 있도록, 사용자의 모든 중요 행위(파일 접근, 권한 변경 등)를 기록하는 감사 로그 생성 시스템을 구축함.
* **DynamoDB 구조 설계:** 실시간 채팅의 속도와 유연성을 확보하기 위해 NoSQL을 채택함. 채널 아이디(`channel_id`)를 파티션 키로, 타임스탬프(`timestamp`)를 정렬 키로 구성하여 채널별 채팅 기록 분리 및 고속 조회를 실현함.
* **S3 및 boto3 비공개 연동:** 파이썬 `boto3` 라이브러리를 사용하여 백엔드와 AWS S3 스토리지 간 연동을 구현함. S3 객체는 비공개(Private)로 저장하고, 백엔드 로직을 통해 접근 권한 검증이 완료된 사용자에게만 단기 만료 Pre-signed URL을 발급하여 파일을 다운로드하도록 구현함.

<p align="center">
  <img src="./images/auth-security.png" alt="인증 보안 구현" width="85%">
  <br>
  <sub>회원가입·로그인 화면과 인증 보안 — bcrypt 비밀번호 해싱, 입력값 Sanitization(XSS 방지) 적용</sub>
</p>

* **DynamoDB 구조 설계:** 실시간 채팅의 속도와 유연성을 확보하기 위해 NoSQL을 채택함. 채널 아이디(`channel_id`)를 파티션 키로, 타임스탬프(`timestamp`)를 정렬 키로 구성하여 채널별 채팅 기록 분리 및 고속 조회를 실현함.

<p align="center">
  <img src="./images/chat-dynamodb.png" alt="실시간 채팅 및 DynamoDB 구조" width="85%">
  <br>
  <sub>실시간 채팅 화면과 DynamoDB 저장 구조 — channel_id 파티션 키·timestamp 정렬 키로 채널별 기록을 고속 조회</sub>
</p>

* **S3 및 boto3 비공개 연동:** 파이썬 `boto3` 라이브러리를 사용하여 백엔드와 AWS S3 스토리지 간 연동을 구현함. S3 객체는 비공개(Private)로 저장하고, 백엔드 로직을 통해 접근 권한 검증이 완료된 사용자에게만 단기 만료 Pre-signed URL을 발급하여 파일을 다운로드하도록 구현함.

<p align="center">
  <img src="./images/file-s3.png" alt="파일 기능 및 S3 연동" width="85%">
  <br>
  <sub>파일 업로드·다운로드 화면과 S3 연동 — boto3로 Private ACL 저장, 직책·유효기간 기반 접근 제어 적용</sub>
</p>

### 3-3. EKS 인프라 코드화 및 다층 보안 파이프라인 통합
* **인프라 자산 코드화:** Terraform을 사용하여 VPC 분리, EKS 클러스터 구성, IAM 권한 할당 등 전체 클라우드 인프라를 코드화하여 구축 안정성을 확보함.
* **배포 전 취약점 자동 검출 및 공급망 보안:** GitHub Actions 파이프라인 내에 보안 점검 단계를 통합하여 소스코드와 컨테이너 이미지의 보안 결함을 사전에 탐지하고 운영 안정성을 확보함. 
* **컨테이너 및 런타임 보안 설정:** Docker 컨테이너 내 프로세스의 실행 계정을 제한하고 디렉토리 권한 최소화를 적용함. 또한 커널 시스템콜 제한 프로파일을 연동하여 컨테이너 런타임의 안정성을 확보함.
* **이미지 서명을 통한 무결성 확보:** 배포 파이프라인 단계에서 컨테이너 이미지 디지털 서명을 적용하여 변조 공격을 방어함.

---

## 4. 프로젝트 기대효과 및 회고

### 4-1. 프로젝트 기대효과
* **보안성과 생산성의 동시 강화:** 실시간 배포 파이프라인과 보안 점검의 자동화를 통합하여 취약점을 상시 차단하는 동시에 개발 운영 속도를 높임.
* **운영 표준화 및 유지관리성 확보:** Terraform 기반으로 구축된 인프라 구조와 보안 정책을 자산화하여, 향후 인프라 확장 시 일관된 보안 표준으로 재사용이 가능함.
* **내부자 위협 방지 및 운영 투명성:** 역할 기반 접근 제어와 CloudTrail, 내부 감사 로그 추적 기능을 통해 권한 오남용을 방지하고 시스템 운영의 신뢰도를 확보함.
