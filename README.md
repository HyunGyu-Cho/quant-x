
# Quant-X

AI Agent 기반 금융 데이터 분석 및 안전한 업무 실행 플랫폼

## Overview

Quant-X는 금융 데이터를 수집하고 분석하여 근거 기반의
리서치 보고서를 생성하는 AI Agent 시스템입니다.

보고서 생성에서 나아가 모의 주문서 작성, 사용자 승인,
주문 실행 및 실행 결과 검증까지 지원하는 시스템을 목표로 합니다.

본 프로젝트는 실제 금융 거래를 수행하지 않는 학습용 시스템입니다.

## Project Goals

- Backend Engineering
- AI Agent Engineering
- System Engineering
- Security & Reliability
- Performance Optimization

## Tech Stack

| Category | Technology |
|---|---|
| Frontend | React |
| Backend | Java 21, Spring Boot |
| AI Server | Python, FastAPI, LangGraph |
| Database | MariaDB |
| Infrastructure | Linux, Docker, Docker Compose, Nginx |
| Observability | Actuator, Micrometer, Prometheus, Grafana |

기술 스택은 프로젝트 진행 과정에서 요구사항과
실제 측정 결과를 바탕으로 확정합니다.

## Architecture

- Frontend: 사용자 인터페이스 및 승인 화면
- Backend: 인증, 인가, 업무 상태 및 실행 제어
- AI Server: 금융 분석, RAG, Agent 및 Tool Calling
- Mock Core: 모의 계좌, 주문 및 체결 처리

## Repository Structure

    quant-x/
    ├── backend/
    ├── ai-server/
    ├── frontend/
    ├── mock-core-service/
    ├── docs/
    ├── scripts/
    ├── .env.example
    ├── .gitignore
    └── README.md

## Development Roadmap

### Phase 0. Development Environment
- [ ] 프로젝트 초기 환경 구축

### Phase 1. Core Implementation
- [ ] 서비스 요구사항 및 API 설계
- [ ] Backend 및 AI Server 구현
- [ ] 금융 데이터 수집 및 분석
- [ ] RAG 및 Agent 구현
- [ ] Human-in-the-loop 기반 모의 주문

### Phase 2. Infrastructure
- [ ] Docker 및 Docker Compose
- [ ] Nginx Reverse Proxy
- [ ] Health Check 및 Graceful Shutdown

### Phase 3. Observability
- [ ] Metrics, Logs, Traces
- [ ] AI Agent Monitoring
- [ ] Agent Evaluation

### Phase 4. Load Testing & Failure Analysis
- [ ] 부하 테스트
- [ ] 장애 재현 및 원인 분석
- [ ] 시스템 자원 사용량 측정

### Phase 5. Optimization
- [ ] 성능 개선
- [ ] 장애 격리 및 복구
- [ ] 개선 전후 정량적 비교

## Design Principles

- AI의 판단 권한과 시스템의 실행 권한을 분리합니다.
- 중요한 업무 실행에는 사용자 승인을 요구합니다.
- 실제 시스템 상태를 기준으로 실행 성공 여부를 검증합니다.
- 최소 권한 원칙과 데이터 정합성을 고려합니다.
- 기술 도입은 실제 문제와 측정 결과를 기반으로 판단합니다.
