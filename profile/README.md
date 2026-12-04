

# AXIOM
<p align="center">
  <img src="./images/axiom_logo.png" alt="AXIOM 로고" width="480" />
</p>

**흩어진 AI Agent를 연결하고, 조직의 AI 자산을 한눈에.**

AXIOM은 사내 AI Agent의 역할과 관계를 구조화하는 **온톨로지 기반 Agent Map 플랫폼**입니다.
조직마다 개발하는 Agent를 함께 살펴보고, 유사·중복 기능을 찾아 기존 자산의 재사용과 협업을 돕습니다.

## 서비스 체험

**[AXIOM 바로가기](https://u2-2.skala-us.com)**

> 배포 사이트는 **SKALA 망 내부에서만 접속할 수 있습니다.** 외부 네트워크에서는 접속이 제한됩니다.

아래 테스트 계정으로 역할별 화면을 확인할 수 있습니다.

| 역할 | 이메일 (ID) | 비밀번호 |
| --- | --- | --- |
| 경영진 | `axiom.executives@gmail.com` | `12344321` |
| 직원 | `axiom.employees@gmail.com` | `12345678` |

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| **Agent 등록** | 설명문에서 핵심 정보를 추출하고, 사용자의 검토를 거쳐 등록합니다. |
| **유사·중복 후보 탐색** | 의미 기반 검색으로 비슷한 Agent를 찾고 비교 근거를 제공합니다. |
| **온톨로지 맵** | 조직·업무·기능을 기준으로 Agent 간 관계를 시각화합니다. |
| **Agent 관리** | 등록된 Agent의 상세 정보와 개발 상태를 조회하고 관리합니다. |
| **경영진 대시보드** | 조직의 Agent 현황과 분포를 한눈에 살펴봅니다. |
| **질의 챗봇** | 자연어로 Agent를 검색하고, 근거를 바탕으로 설명과 비교 결과를 확인합니다. |

### 등록 흐름

```text
설명문 입력 → AI 정보 추출 → 사용자 검토 → 유사·중복 후보 확인 → 등록
```

## 시스템 구성

![AXIOM 시스템 아키텍처](./images/system_architecture.png)

Backend는 인증과 업무 데이터를 관리하고, AI 서비스는 정보 추출·유사도 검색·질의 처리를 담당합니다.
PostgreSQL에는 업무 데이터를, Neo4j에는 Agent의 관계와 검색용 벡터를 저장합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React, TypeScript, Vite, Three.js |
| Backend | Java 21, Spring Boot, Spring Security, JPA, Flyway |
| AI | Python, FastAPI, Qwen3, BGE-M3, OpenAI API |
| Database | PostgreSQL, Neo4j |
| Infrastructure | AWS EKS, ECR, RDS, Docker, Kubernetes, NGINX Ingress |
| CI/CD | GitHub Actions |
| Monitoring | Spring Boot Actuator, Prometheus |

## 저장소 구성

서비스별로 저장소를 분리해 관리합니다. 저장소 이름을 누르면 해당 GitHub 저장소로 이동합니다.

| 저장소 | 역할 | 주요 경로 |
| --- | --- | --- |
| [axiom-front](https://github.com/sk-axiom/axiom-front) | 웹 UI, 온톨로지 맵, Agent 관리 및 대시보드 | `src/app/` 화면 구성 · `src/features/` 기능별 UI · `src/shared/` 공통 코드 · `src/mocks/` 개발용 가짜 API |
| [axiom-backend](https://github.com/sk-axiom/axiom-backend) | 인증·권한, Agent 등록·관리, AI 서비스 연동 | `src/main/java/` API 및 업무 로직 · `src/main/resources/` 환경 설정 · `src/main/resources/db/migration/` DB 마이그레이션 |
| [axiom-ai](https://github.com/sk-axiom/axiom-ai) | 정보 추출, 분류, 유사·중복 후보 검색 및 챗봇 | `app/api/` API · `app/dedup/` 추출·분류 · `app/search/` 의미 검색 · `app/graph/` 그래프 저장·조회 · `app/chatbot/` 질의 처리 |
| [axiom-infra](https://github.com/sk-axiom/axiom-infra) | Kubernetes 배포 및 운영 설정 | `apps/` 서비스 매니페스트 · `ingress/` HTTPS·라우팅 · `scheduling/` 예약 확장 |
| [.github](https://github.com/sk-axiom/.github) | Organization 소개 | `profile/README.md` 프로젝트 소개 · `profile/images/` 로고·아키텍처 |

## 프로젝트 실행 방법

아래는 macOS·Linux 기준 로컬 개발 절차입니다. **Node.js 22 이상, Java 21, Python 3.11, Docker Compose**가 필요합니다.
PostgreSQL은 별도로 준비하고, Neo4j는 AI 저장소의 Docker Compose로 실행합니다.

### 1. 저장소 준비

같은 상위 폴더에서 필요한 저장소를 내려받습니다.

```bash
git clone https://github.com/sk-axiom/axiom-front.git
git clone https://github.com/sk-axiom/axiom-backend.git
git clone https://github.com/sk-axiom/axiom-ai.git
git clone https://github.com/sk-axiom/axiom-infra.git

cp axiom-backend/.env.example axiom-backend/.env
cp axiom-ai/.env.example axiom-ai/.env
```

각 `.env`에 개발 환경 값을 입력합니다. 실제 비밀번호와 API 키는 커밋하지 않습니다.

| 서비스 | 설정할 값 |
| --- | --- |
| Backend | PostgreSQL 접속 정보 `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` · Neo4j 접속 정보 · `JWT_SECRET_BASE64` · `AI_BASE_URL` |
| AI | Neo4j 접속 정보 · 챗봇용 `OPENAI_API_KEY`, `OPENAI_MODEL` · 등록 동기화용 `SPRING_AGENT_SYNC_TOKEN` |

Backend와 AI는 같은 Neo4j를 사용하도록 설정합니다. 사용자 이름 변수는 Backend가 `NEO4J_USERNAME`, AI가 `NEO4J_USER`입니다.
JWT 키는 `openssl rand -base64 32`로 생성할 수 있습니다. 등록 동기화를 사용할 때는 양쪽 실행 환경의 `SPRING_AGENT_SYNC_TOKEN`도 맞춥니다.
회원가입을 시험하려면 Backend의 회원가입·SMTP 설정과 직원 명부를 별도로 준비합니다.

### 2. Neo4j 및 AI 실행

```bash
cd axiom-ai
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt

# 최초 실행 시 모델 다운로드
.venv/bin/python -m scripts.download_model --model qwen3-4b-instruct
.venv/bin/python -m scripts.download_model --model bge-m3

docker compose up -d
.venv/bin/uvicorn app.main:app --port 8000 --env-file .env
```

모델 경로는 `LLM_MODEL_DIR`, `EMBED_MODEL_DIR`로 지정할 수 있습니다.
AI 모델 실행에는 충분한 메모리가 필요하며, 초기 그래프·분류 데이터 적재는 [AI README](https://github.com/sk-axiom/axiom-ai#readme)를 참고합니다.

### 3. Backend 실행

새 터미널에서 PostgreSQL 데이터베이스와 접속 계정이 준비되어 있는지 확인한 뒤 실행합니다.
서버 시작 시 Flyway가 DB 마이그레이션을 적용합니다.

```bash
cd axiom-backend
./gradlew bootRun --args='--spring.profiles.active=local'
```

### 4. Frontend 실행

새 터미널에서 실행합니다. 아래 명령은 가짜 API를 끄고 로컬 Backend에 연결합니다.

```bash
cd axiom-front
npm ci
VITE_API_MOCK=0 VITE_API_TARGET=http://localhost:8080 npm run dev
```

| 대상 | 로컬 주소 |
| --- | --- |
| 웹 화면 | http://localhost:5173 |
| Backend API | http://localhost:8080/api/v1 |
| AI API 문서 | http://localhost:8000/docs |
| Neo4j Browser | http://localhost:7474 |

화면만 확인하려면 Frontend에서 `npm run dev`를 실행해 기본 가짜 API 모드를 사용할 수 있습니다.
실제 서비스 연동에는 개발용 계정과 데이터가 필요합니다.

### 배포

각 애플리케이션의 `main` 변경은 GitHub Actions를 통해 이미지 빌드 → ECR 업로드 → EKS 배포로 이어집니다.
클러스터 사전 구성과 매니페스트 적용 방법은 [인프라 README](https://github.com/sk-axiom/axiom-infra#readme)를 참고합니다.

## Member

### Team **OX**
<br>

<table>
  <tr>
    <td align="center"><a href="https://github.com/ui108807-rgb"><img src="https://avatars.githubusercontent.com/ui108807-rgb" width="150" alt="이우성 프로필"></a></td>
    <td align="center"><a href="https://github.com/halynyu"><img src="https://avatars.githubusercontent.com/halynyu" width="150" alt="유하린 프로필"></a></td>
    <td align="center"><a href="https://github.com/kwontae3"><img src="https://avatars.githubusercontent.com/kwontae3" width="150" alt="권태현 프로필"></a></td>
    <td align="center"><a href="https://github.com/sang-bun"><img src="https://avatars.githubusercontent.com/sang-bun" width="150" alt="김영준 프로필"></a></td>
    <td align="center"><a href="https://github.com/thanksdooss"><img src="https://avatars.githubusercontent.com/thanksdooss" width="150" alt="김진녕 프로필"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/ui108807-rgb"><b>이우성</b></a></td>
    <td align="center"><a href="https://github.com/halynyu"><b>유하린</b></a></td>
    <td align="center"><a href="https://github.com/kwontae3"><b>권태현</b></a></td>
    <td align="center"><a href="https://github.com/sang-bun"><b>김영준</b></a></td>
    <td align="center"><a href="https://github.com/thanksdooss"><b>김진녕</b></a></td>
  </tr>
  <tr>
    <td align="center"><strong>PM</strong></td>
    <td align="center"><strong>Infra</strong></td>
    <td align="center"><strong>AI/Data</strong></td>
    <td align="center"><strong>BE</strong></td>
    <td align="center"><strong>FE</strong></td>
  </tr>
</table>
