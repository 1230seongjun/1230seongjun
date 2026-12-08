# 조성준 | Infra · Network · Cloud Engineer

배포가 "성공"으로 끝났는지가 아니라, 서비스가 실제로 살아 있는지를 확인하는 엔지니어를 목표로 합니다.
모델을 만들어 로컬에서만 돌려 보던 경험에서 출발해, 지금은 클라우드 위에서 배포·운영·장애 대응을 직접 구성하고 있습니다.

- 관심 분야: 데이터센터·AI/GPU 인프라 네트워크, 클라우드 인프라 운영, CI/CD와 운영 자동화
- 현재: NHN Cloud MLOps 부트캠프 (2026.12 수료 예정)

<br>

## Tech Stack

| 구분 | 기술 | 경험 |
|---|---|---|
| 프로젝트 적용 | Linux (Ubuntu) | 서버 운영, 배포 전용 계정 분리, systemd 서비스 등록, 점프 서버 구성 |
| | NHN Cloud | VPC(Public/Private 서브넷) 환경 운영, 인스턴스·NCR 기반 배포 |
| | Docker / Compose | 멀티 컨테이너 서비스 운영 |
| | GitHub Actions | CI/CD 구축 (헬스체크, 자동 롤백, 배포 전 점검) |
| | Bash · Python | 배포 스크립트 운영, 알림 설정 자동화 스크립트 |
| | Grafana | 서비스 대시보드, Slack 장애 알림 |
| 실습 | Kubernetes · Ansible | 클러스터 구성과 NKS 배포 실습, 서버 설정 자동화 실습 |
| 실습 | MLflow · Airflow · Jenkins · Argo CD | 모델 관리, 학습 파이프라인, CI, GitOps 실습 |

<br>

## Projects

### 불량제로: 제품 표면 결함 검사 MLOps 서비스
`팀 프로젝트 · 팀장` `2026.11` · [ksdd2-mlops](https://github.com/1230seongjun/ksdd2-mlops)

인프라·서버 배포, CI/CD, 모니터링을 맡았습니다.

- Public/Private 서브넷 분리 구조에서 점프 서버 접근 경로와 배포 전용 계정 구성
- GitHub Actions + 셀프 호스티드 러너로 배포 자동화: 변경된 이미지만 커밋 SHA 태그로 NCR에 올리고, 헬스체크에 실패하면 이전 버전으로 자동 롤백
- 설정 파일 경로 불일치로 배포가 건너뛰어졌는데도 성공으로 표시되던 문제를 찾아 배포 과정을 다시 구성
- 인증서 폴더 권한 문제로 배포가 멈춘 뒤 배포 전 점검 단계 추가
- main 브랜치 보호 규칙(PR, CI 통과 후 병합) 설정
- Grafana 처리 흐름 대시보드와 Slack 장애 알림 구성

### 딥러닝 기반 피부질환 분류 서비스
`졸업작품` `2025.04 ~ 2025.12` · [skin-disease-classifier](https://github.com/1230seongjun/skin-disease-classifier)

- 10개 클래스, 약 2만 7천 장 피부질환 이미지로 EfficientNetB3 전이학습 모델 개발
- 클래스 불균형 해소: 증강(회전·이동·확대·반전) 오버샘플링과 언더샘플링으로 클래스별 데이터 수 조정
- 2단계 학습(분류층 학습 후 마지막 20개 층 파인튜닝), 증강 규모·배치 크기별 비교 실험
- FastAPI 웹 추론 서버 구현: 사진 업로드 시 상위 5개 질환과 신뢰도 표시

### MLOps 실습: Hugging Face 텍스트 요약 서비스
`개인 실습` `2026.09` · [mlops-demo](https://github.com/1230seongjun/mlops-demo)

- FastAPI 요약 API, Streamlit 화면, MLflow 모델 레지스트리 연동
- Docker Compose 로컬 배포, Kubernetes Deployment와 NFS PV/PVC 구성

<br>

## Education & Certificates

**학력**
- 경기과학기술대학교 컴퓨터모바일융합공학과 (전공심화, 학사) · 2026.02 졸업 · 4.14 / 4.5
- 경기과학기술대학교 컴퓨터모바일융합과 (전문학사) · 2025.02 졸업 · 3.77 / 4.5
- 주요 과목: 컴퓨터네트워크, 네트워크설계, 클라우드네트워킹설계, 클라우드컴퓨팅, 딥러닝

**자격증**
- 리눅스마스터 2급 (2026.07)
- 데이터분석 준전문가 ADsP (2026.06)
- 정보처리산업기사 (2024.09)

**수상 및 장학**
- 2024 하계 빅데이터 캠프 경진대회 대상 (팀, 발표 담당)
- 성적우수장학금 상위 10% (2025-2학기)

<br>

## Contact

- Email: 1230seongjun@gmail.com
