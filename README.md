<p align="right">
  <a href="README.md"><img src="https://img.shields.io/badge/한국어-0A66C2?style=for-the-badge" alt="한국어"></a>
  <a href="README_en.md"><img src="https://img.shields.io/badge/English-6E7781?style=for-the-badge" alt="English"></a>
</p>

# 이지훈

**Data & Backend Developer** · Python · SQL · FastAPI · Azure

데이터 흐름부터 API, 데이터베이스, 실행 환경까지 연결해 실제로 동작하는 서비스를 만듭니다.

Microsoft Data School에서 데이터 엔지니어링과 클라우드 기반 서비스 개발을 학습했습니다. Python·SQL을 활용한 데이터 처리, FastAPI·PostgreSQL 기반 백엔드, RAG 애플리케이션, Docker·Kubernetes 기반 실행 환경을 프로젝트에서 다뤘습니다.

이커머스에서 9년 이상 일했고, 그중 6년 이상은 머천다이징·영업을 담당했습니다. 반도체 팹처럼 낯선 도메인도 현장 학습과 자료 조사로 빠르게 파악해 프로젝트에 적용했습니다. 기술 자체보다 해결할 문제와 운영 흐름을 먼저 이해하고, 구현 과정과 검증 결과를 문서로 남기는 것을 중요하게 생각합니다. AI 코딩 도구를 사용하며, 결과는 리뷰와 테스트로 검증합니다.

## 포트폴리오·이력서 다운로드

| 문서 | 한국어 | English |
| --- | --- | --- |
| 포트폴리오 (PDF) | [다운로드](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Portfolio_Jihun_Lee_Master_KR.pdf) | [Download](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Portfolio_Jihun_Lee_Master_EN.pdf) |
| 이력서 (PDF) | [다운로드](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Resume_Jihun_Lee_Master_KR.pdf) | [Download](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Resume_Jihun_Lee_Master_EN.pdf) |

## What I Work With

| 영역 | 기술 및 경험 |
| --- | --- |
| Backend | Python, FastAPI, REST API, SQLAlchemy, Alembic, Pydantic, Auth0 (JWT) |
| Data | PostgreSQL, Azure SQL, SQL, 데이터 수집·변환·분석 |
| Cloud & Runtime | Docker, Kubernetes, AKS, Azure App Service, Azure Functions |
| AI Integration | RAG, Azure AI Foundry, Azure OpenAI, Azure AI Search, pgvector |
| Frontend & App | Next.js, React, TypeScript, SwiftUI |
| Collaboration | Git, 기능 브랜치 통합, 병합 충돌 해결, 기술 문서화 |

## 주요 프로젝트

### FAB Smart Factory Monitoring Platform

**Microsoft Data School 최종 팀 프로젝트 (최우수상, 팀) · 비공개 팀 저장소**

FAB 운영 이벤트와 공정·품질 예측 결과를 연결하고, 인시던트 발생 시 담당자가 관련 정보와 대응 근거를 확인한 뒤 조치 결과를 기록할 수 있도록 구성한 플랫폼입니다. 반도체 도메인은 한국나노기술원(KANC) 팹 투어와 논문·특허 조사로 한 달 동안 학습해 현장 요구를 파악했습니다.

**팀 전체 시스템**

- Kafka·Flink 기반 제조 이벤트 처리와 PostgreSQL 저장
- FastAPI 기반 조회 API와 웹·모바일 애플리케이션 연동
- Docker 기반 로컬 실행 환경과 Kubernetes·AKS 배포 환경 구성
- 제조 데이터, ML 추론 결과 및 RAG 기반 대응 정보 연결

**담당한 작업**

- 서비스 구성 요소와 데이터 흐름을 정의하는 시스템 아키텍처 공동 설계
- SwiftUI 기반 iOS 앱과 FastAPI·SQLAlchemy·PostgreSQL API 구현: 인시던트 조회, RAG 대응 정보 확인, 담당자 조치 결과 기록 흐름
- 현장 규칙을 서버에서 적용: Auth0 JWT(RS256) 역할 권한, 스캔한 장비·위치 기반 도착 검증, 동시 수락·제출을 위한 행 잠금(row lock), 상태 전이 이력 기록
- 실시간 인시던트 피드 연동(읽기 전용 소스 DB, 중복 이벤트 ID는 409 처리)과 SOP·장애 데이터 적재
- 컨테이너화 후 ACR 업로드, AKS 초기 배포 구성 (최종 배포는 팀장 완료)
- 통합 과정에서 서비스 상태와 로그를 확인해 오류 원인을 점검하고 실행 절차 문서화

### [MOOV — 통합 모빌리티 서비스 프로토타입](https://github.com/jihun-james-lee/moov-local)

지도, 인증, 추천, RAG 기반 AI 대화 도우미 기능을 하나의 모바일 중심 서비스로 통합한 팀 프로젝트입니다.

- Azure AI Foundry·Azure AI Search 기반 RAG 파이프라인과 RAG 미니 데모, 대화 기록·TTS·위기 감지 흐름 구현
- 사용자별 데이터 분리와 인증 정보·세션 저장 방식 개선
- 지역·시간·취향 조건을 반영한 나들이 코스 추천 로직 및 DB 연동
- QA 과정에서 코스 데이터 1,049건 중 149건만 노출되는 문제를 발견하고, 이미지 매핑 121건을 SQL로 복구 (롤백용 백업 테이블 유지)
- 팀원별 기능 브랜치 통합, 병합 충돌 확인·해결(AI 보조 코딩 활용), 컨테이너 시작 타임아웃 해결 후 Azure App Service 배포
- **Next.js · FastAPI · PostgreSQL · Azure AI Search · Azure App Service**

### [ZERO — 재고·수요 예측 및 AI 리포트 대시보드](https://github.com/jihun-james-lee/5dt-team2-Next.js-project-2nd)

상품과 HUB별 재고 위험, 매출 현황, 수요 예측 결과를 보여주고, 근거 데이터와 함께 AI 리포트를 제공하는 팀 프로젝트입니다. 수요 예측 화면은 사전에 계산된 예측 결과(주간 실제 수량 대비 예측 수량)를 조회합니다.

- Azure Functions로 네이버 데이터랩을 월 단위에서 일 단위로 재수집해 Azure SQL에 적재하고, 피처 테이블·스키마(6테이블) 설계
- 실판매 데이터는 기업 기밀이라 기간 내 확보가 어려워 계절지수 기반 가상 데이터 생성
- 재고·매출 API와 데이터베이스 연동, 재고 API 병목 개선: SKU별 쿼리 약 1,500개를 벌크 쿼리 4개와 인덱스로 대체 (289 SKU 약 2초)
- 안전재고·WOS 기반 위험 상태와 목표 달성률 계산 정확도 개선
- 역할별 접근 제어와 프론트엔드 필터·백엔드 API 연결
- 팀원별 기능 브랜치 통합, 병합 충돌 해결 및 통합본 배포
- **Next.js · FastAPI · Azure SQL · Azure OpenAI · Azure AI Search**

## Background

- Microsoft Data School — 데이터 엔지니어링·클라우드·AI 프로젝트, 최종 프로젝트 최우수상 (팀)
- 한국방송통신대학교 통계·데이터과학과 졸업 (2026.08)
- 이커머스 9년 이상 — 머천다이징·영업 6년 이상, 재무·기업 전략 총괄
- Microsoft Certified: Azure Data Fundamentals (DP-900), SQLD
- TOEIC 970

## Contact

- Email: halley99@naver.com
- LinkedIn: [linkedin.com/in/jihunjameslee](https://www.linkedin.com/in/jihunjameslee)
