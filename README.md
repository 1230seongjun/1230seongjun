# 조성준 | Infra · Cloud Engineer

배포가 "성공"으로 끝났는지가 아니라, 서비스가 실제로 살아 있는지를 확인하는 엔지니어를 목표로 합니다.
모델을 만들어 로컬에서만 돌려 보던 경험에서 출발해, 클라우드와 온프레미스 쿠버네티스에서 배포·운영·장애 대응을 직접 구성했습니다.

- 관심 분야: 클라우드·온프레미스 인프라 운영, 쿠버네티스 네트워크, CI/CD와 운영 자동화
- 현재: NHN Cloud MLOps 부트캠프 (2026.12 수료 예정)

<br>

## Projects

### 불량제로 2차: 폐쇄망 공장용 온프레미스 쿠버네티스 플랫폼
`팀 프로젝트 · 5명` `2026.12` · [zerodefect](https://github.com/team-zerodefect/zerodefect)

파드 네트워크 정책, 배포 전 검사, 알림 관리, 모니터링 이중화를 맡았습니다.

- Hubble로 실제 통신을 기록한 뒤, 파드의 들어오는·나가는 통신을 기본 차단하고 쓰는 길만 허용 (NetworkPolicy, CiliumNetworkPolicy)
- Tekton에 PR 검사와 stage·prod 배포 설정 렌더링 검사를 추가해 깨진 설정을 배포 전에 확인
- Alertmanager 기반 알림 관리: 담당자 확인, 대상별 무음, 경보별 확인 순서, 교대 인수인계
- Prometheus·Grafana·MLflow를 2대씩 서로 다른 노드에 배치
- 장애를 일부러 내고 경보와 대응 흐름을 확인하는 stage 전용 장애 주입 콘솔

### 불량제로 1차: 표면 결함 검사 MLOps 서비스 (NHN Cloud)
`팀 프로젝트 · 5명` `2026.11` · [zerodefect - phase1](https://github.com/team-zerodefect/zerodefect/tree/phase1)

CI/CD, 서버 배포, 모니터링, DB 백업을 맡았습니다.

- GitHub Actions와 셀프 호스티드 러너로 배포 자동화: 바뀐 이미지만 커밋 SHA 태그로 NCR에 올리고, 헬스체크에 실패하면 이전 버전으로 자동 롤백
- 배포가 건너뛰어졌는데도 성공으로 표시되던 문제를 찾아, 파일이 없거나 헬스체크에 실패하면 배포도 실패하도록 수정
- 서버 재부팅 뒤 Prometheus가 켜지지 않던 원인(배포 스크립트의 `kill -s HUP`이 수동 중지로 기록됨)을 찾아 수정
- PostgreSQL 일일 자동 백업: Object Storage에 보관, 복구 시험에서 7개 테이블 행 수 일치 확인
- 점프 서버 접근 경로와 배포 전용 계정 구성, Grafana 처리 흐름 대시보드와 Slack 장애 알림

### 딥러닝 기반 피부질환 분류 서비스
`졸업작품` `2025.04 ~ 2025.12` · [skin-disease-classifier](https://github.com/1230seongjun/skin-disease-classifier)

- 약 2만 7천 장 이미지로 10개 질환을 분류하는 EfficientNetB3 전이학습 모델
- 사진을 올리면 상위 5개 질환과 신뢰도를 보여 주는 FastAPI 웹 추론 서버

### MLOps 실습: Hugging Face 텍스트 요약 서비스
`개인 실습` `2026.09` · [mlops-demo](https://github.com/1230seongjun/mlops-demo)

- FastAPI 요약 API, Streamlit 화면, MLflow 모델 레지스트리 연동, Docker Compose와 Kubernetes 배포 구성

<br>

## Tech Stack

| 구분 | 기술 | 경험 |
|---|---|---|
| 프로젝트 | Linux · Bash | 서버 운영, 배포 전용 계정 분리, 배포·백업 스크립트 |
| | NHN Cloud | VPC(Public/Private 서브넷) 환경 운영, 인스턴스·NCR 기반 배포 |
| | Docker / Compose | 멀티 컨테이너 서비스 운영 |
| | Kubernetes · Kustomize | stage·prod 배포 설정, 노드 분산과 PDB |
| | NetworkPolicy · Cilium · Hubble | 통신 기록을 근거로 파드 통신 제한 |
| | GitHub Actions · Tekton | 자동 배포·롤백, PR 검사, 배포 전 검사 |
| | Prometheus · Alertmanager · Grafana | 이중화, 알림 관리, 대시보드 |
| | Python · FastAPI | 추론 API, 알림 설정 스크립트 |
| 실습 | Ansible · Airflow · Jenkins | 서버 설정 자동화, 학습 파이프라인, CI |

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
- 2024 하계 빅데이터 캠프 경진대회 대상 (팀)
- 성적우수장학금 상위 10% (2025-2학기)

<br>

## Contact

- Email: 1230seongjun@gmail.com
