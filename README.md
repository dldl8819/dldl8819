# Server / Full-Stack Engineer

금융·기업 시스템에서 기능 개발, 고객 시스템 연동, 실시간 데이터 처리와 운영 장애 대응을 경험했습니다.

Java/Spring Boot와 React/TypeScript를 중심으로 개발하며, Kafka 데이터 변환, WebSocket 메시징, API 문서화와 Linux/Docker 운영 경험을 보유하고 있습니다.

I build reliable backend and full-stack systems across APIs, real-time data flows, databases, and Linux/Docker operations.

---

## What I Build

- **Backend & API** - Java, Spring Boot, REST API, PostgREST, enterprise system integration
- **Real-time Data** - Kafka Single Message Transform, WebSocket and CTI message flows
- **Full-stack** - React, TypeScript, Vue.js, Next.js, JSP
- **Data & Infrastructure** - Oracle, MySQL, MongoDB, PostgreSQL, Linux, Docker
- **Operations** - log, packet and routing analysis, incident response, customer coordination

---

## Selected Experience

- 금융권 오픈소스 취약점 관리 시스템에서 인증·결재·인사·형상관리 시스템 연동과 운영을 수행했습니다.
- Oracle 변경 데이터를 처리하는 Kafka Single Message Transform을 Java로 구현했습니다.
- AICC 상담·CRM 시스템에서 WebSocket 메시지 흐름, PostgreSQL 기반 서비스와 Linux 운영을 경험했습니다.
- Docker 네트워크 대역 충돌로 발생한 접속 장애를 패킷과 라우팅 관점에서 분석하고 해결했습니다.
- Spring REST Docs와 JUnit을 활용해 API 문서화와 테스트 체계를 보완했습니다.

---

## Featured Projects

### [flashield-lite](../flashield-lite)

Flashield 논문의 핵심 아이디어를 작은 Rust 기반 trace-driven cache simulator로 재구성한 프로젝트입니다.

- DRAM-only LRU, naive flash-backed, rule-based and online logistic admission 정책 비교
- hit rate, flash write, write amplification, segment flush 등 지표 측정
- deterministic workload generator, JSON/CSV/Markdown 실험 결과와 단위 테스트 제공
- 실제 구현 범위와 단순화한 부분을 README에 명확히 기록

### [heifam](../heifam)

게임 커뮤니티를 위한 자동 팀 밸런싱 및 ELO 기반 리그 관리 풀스택 프로젝트입니다.

- Next.js, TypeScript, Spring Boot, Java, PostgreSQL 기반 모노레포
- 인증·권한, API 프록시, 데이터베이스와 배포 구성
- Docker Compose 기반 로컬 개발 환경과 운영 문서 정리

### [impactproof](../impactproof)

운영 기록을 구조화된 성과 데이터로 변환하기 위한 초기 풀스택 프로젝트입니다.

- Vue 3, FastAPI, PostgreSQL, Redis, Celery 기반 모노레포
- 비동기 작업과 ingest-to-extract 흐름의 초기 구조 구현
- 미구현 기능과 확장 범위를 README에 구분해 기록

### [kind-sql-tuning-lab](../kind-sql-tuning-lab)

Oracle 실행계획과 SQL 처리 과정을 재현 가능한 실습으로 검증하는 학습 프로젝트입니다.

- 옵티마이저, 접근 경로, I/O와 실행계획 분석
- 통계와 힌트 변화가 실행계획에 미치는 영향 비교
- 이론 요약보다 직접 실행하고 결과를 해석하는 방식으로 기록

---

## Technical Writing

기술 블로그에 구현 과정과 장애 분석, 데이터베이스 내부 동작을 기록하고 있습니다.

- SSD 캐시와 write amplification을 다룬 Flashield-lite 구현 기록
- Docker bridge 네트워크 대역 충돌 장애 분석
- Oracle MVCC, 실행계획과 SQL 튜닝 학습 기록
- 오픈소스 취약점과 SBOM·CVE 관리 경험 정리
- Rust, FastAPI, 분산 데이터 처리 학습 기록

---

## Technology

| Area | Technologies |
| --- | --- |
| Backend | Java, Spring Boot, REST API, JSP, FastAPI |
| Frontend | React, TypeScript, Vue.js, Next.js, JavaScript |
| Data | Kafka, Oracle, MySQL, MongoDB, PostgreSQL |
| Infrastructure | Linux, Docker, OpenResty, Nginx |
| Quality & Collaboration | JUnit, Spring REST Docs, Git, Jira |

---

## Currently Learning

- 자본시장 데이터의 수집·가공·배포 구조
- Python/Node.js 기반 비동기 API 처리
- Redis와 Elasticsearch를 활용한 실시간 조회·검색 구조
- 분산 시스템의 성능, 안정성, 관측 가능성
