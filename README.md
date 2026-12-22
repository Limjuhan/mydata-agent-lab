<div align="center">

# 🏦 mydata-agent-lab

**AI 코딩 에이전트와 하네스로 프로젝트의 생성, 수정, 오류 수정, 검수까지 해보는 금융 백엔드 실험**

![Java](https://img.shields.io/badge/Java-21-007396?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4.2-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-8.4-FF4438?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

> [!NOTE]
> 현재 **M0(프로젝트 골격)** 까지 완료했습니다. 아래 구조에는 앞으로 만들 기능도 포함되어 있습니다.
> 모든 데이터는 가짜이며 실제 금융 정보나 개인정보를 사용하지 않습니다.

## 무엇을 만드나

가상 은행 여러 곳의 거래내역을 비동기로 모아 한곳에서 조회하고, 월별 소비를 요약하는 백엔드입니다.
서비스를 만드는 과정 자체도 실험 대상입니다. 구현 에이전트와 리뷰어 에이전트의 역할을 나누고, 검수를 단계적으로 자동화합니다.

## 에이전트 작업 흐름

```mermaid
flowchart LR
    Plan["계획 제시"] --> Approve{"사람 승인"}
    Approve --> Impl["구현 에이전트"]
    Impl --> Test["테스트 실행"]
    Test --> Review["리뷰어 에이전트<br/>읽기 전용"]
    Review -->|"지적 반영"| Impl
    Review --> Human{"사람이 diff 확인"}
    Human --> Merge["PR 병합"]
```

- **읽기 전용은 도구로 보장합니다.** 리뷰어에게는 파일 수정과 명령 실행 도구를 주지 않습니다.
- **에이전트끼리의 동의는 검증이 아닙니다.** 테스트 통과와 사람의 최종 확인이 기준입니다.
- **실패도 기록합니다.** 에이전트가 틀린 부분과 리뷰어가 놓친 부분을 [작업 기록](docs/agent-log.md)에 남깁니다.

자세한 구조와 오류 수정 절차는 [하네스 구성](docs/harness.md)에 있습니다. 에이전트 정의: [implementer](.claude/agents/implementer.md) · [reviewer](.claude/agents/reviewer.md)

## 목표 구조

```mermaid
flowchart LR
    User["사용자"] -->|"동기화 요청 / 조회"| App["app :8080"]
    App -->|"메시지 발행"| MQ["RabbitMQ"]
    MQ -->|"메시지 처리"| App
    MQ -->|"계속 실패"| DLQ["DLQ"]
    App -->|"거래 조회"| Bank["mock-bank :8081"]
    App --> DB[("PostgreSQL")]
    App --> Cache[("Redis")]
```

| 모듈 | 역할 |
|---|---|
| `app` | 거래 수집, 조회, 소비 요약을 맡는 메인 서비스 |
| `mock-bank` | 지연, 오류, 중복 응답을 재현할 가상 은행 API |

## 진행 상황

| 단계 | 서비스 | 하네스 | 상태 |
|---|---|---|:---:|
| M0 | 프로젝트 골격, 로컬 인프라 | 구현/리뷰어 에이전트 정의 | ✅ |
| M1 | 도메인 모델과 JPA | 리뷰어 수동 호출, 검토 기준 보완 | ⏳ |
| M2 | 가상 은행, 동기화 로직 | 리뷰어 수동 호출, 검토 기준 보완 | ⏳ |
| M3 | RabbitMQ 비동기화, 재시도/DLQ | 테스트와 리뷰 호출 자동화 | ⏳ |
| M4 | Redis 캐시와 무효화 | 자동화 보완 | ⏳ |
| M5 | Docker, CI | 자동화 보완 | ⏳ |
| M6 | - | 구현↔리뷰 자동 루프, 검수 성능 측정 | ⏳ |
| M7 | - | 회고 | ⏳ |

## 실행 방법

JDK 21과 Docker가 필요합니다. Windows에서는 Git Bash 기준입니다.

```bash
# 1. 환경변수 파일을 만들고 비밀번호를 바꿉니다
cp .env.example .env

# 2. PostgreSQL, RabbitMQ, Redis를 띄웁니다
docker compose up -d

# 3. 테스트
./gradlew clean test

# 4. 실행 (각각 다른 터미널에서)
./gradlew :app:bootRun
./gradlew :mock-bank:bootRun
```

| 확인할 곳 | 주소 |
|---|---|
| app 상태 | http://localhost:8080/actuator/health |
| mock-bank 상태 | http://localhost:8081/actuator/health |
| RabbitMQ 관리 화면 | http://localhost:15672 (`.env`의 계정) |

## 문서

- [PROJECT.md](PROJECT.md): 목표, 범위, 마일스톤
- [CLAUDE.md](CLAUDE.md): 에이전트가 지키는 작업 규칙
- [docs/harness.md](docs/harness.md): 하네스 구성 요소와 작업별 절차
- [docs/decisions.md](docs/decisions.md): 기술과 구조를 선택한 이유
- [docs/agent-log.md](docs/agent-log.md): 마일스톤별 에이전트 작업 기록
