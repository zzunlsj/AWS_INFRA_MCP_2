# 06. 프로젝트 서비스 아키텍처 가이드

RORR 프로젝트의 전체 서비스 아키텍처 및 각 컴포넌트 상세 설명입니다.

---

## 1. 서비스 구성 요약

| 컴포넌트 | 역할 | 인프라 |
|----------|------|--------|
| Client | 사용자 접속 (Web / Mobile / Chrome Extension) | S3 + CloudFront |
| DataCenter Collector | LoL API 기초 정보 수집 | EC2 |
| LOL Data Collector | 기초 데이터 가공 및 저장 | EC2 |
| DataCenter Live Events | 실시간 경기 정보 수집 | EC2 |
| LOL Live Events | 실시간 데이터 가공 및 Client 제공 | EC2 |
| LoL AI | 경기 맥락 분석 및 AI 응답 | EC2 + AWS Bedrock |
| Kafka UI | MSK(Kafka) 모니터링 UI | EC2 |
| 메인 DB 서버 | PostgreSQL + TimescaleDB | EC2 |

---

## 2. 컴포넌트 상세

### 2-1. Client (유저)

| 항목 | 내용 |
|------|------|
| 접속 방법 | Chrome Extension, Web, Mobile |
| 주요 기능 | 경기 일정 / 팀 / 선수 정보 확인 |
| | e-sports 실시간 경기 stat 확인 |
| | AI 컴패니언 채팅 및 경기 응원 |
| | 스트릭 방식 퀴즈 |
| 통신 방식 - 정보 | REST API (스케줄, 팀, 선수 등 정적 정보) |
| 통신 방식 - 실시간 | WebSocket (실시간 stat, AI 응답) |
| 인프라 | S3 + CloudFront |

---

### 2-2. DataCenter Collector

| 항목 | 내용 |
|------|------|
| 역할 | LoL API에서 스케줄 정보, 팀, 선수 등 기초 정보 수집 |
| 접속 정보 | LoL API URL 및 인증 키 필요 |
| 데이터 저장 | Raw Data 원본 그대로 DB에 저장 |
| DB | EC2 - PostgreSQL + TimescaleDB |
| 인프라 | EC2 |
| 확장성 | 추후 다른 게임, 다른 스포츠 장르도 수집 가능 |

---

### 2-3. LOL Data Collector

| 항목 | 내용 |
|------|------|
| 역할 | DataCenter에서 LoL 데이터만 수집, 가공하여 필요한 데이터만 저장 |
| DB | EC2 - PostgreSQL + TimescaleDB |

---

### 2-4. DataCenter Live Events

| 항목 | 내용 |
|------|------|
| 역할 | 실시간 경기 정보 수집 |
| 데이터 저장 | Raw Data 원본 그대로 DB에 저장 |
| 시스템 간 데이터 전달 | 내부적으로 MSK (Managed Streaming for Kafka) 이용 |
| DB | EC2 - PostgreSQL + TimescaleDB |
| 인프라 | EC2 |
| 확장성 | 추후 다른 게임, 다른 스포츠 장르도 수집 가능 |

---

### 2-5. LOL Live Events

| 항목 | 내용 |
|------|------|
| 역할 | DataCenter Live Events에서 LoL live events 데이터만 수집 / 가공 후 Client에 제공 |
| DB | EC2 - PostgreSQL + TimescaleDB |
| 인프라 | EC2 |

---

### 2-6. LoL AI

| 항목 | 내용 |
|------|------|
| 역할 | 경기 맥락을 읽어 고객에게 제공 |
| 응답 방식 | 토큰 비용 고려 → 개인 맞춤 응답보다 경기 흐름 관련 정보 제공 |
| 수신 방식 | 모든 클라이언트가 동일한 정보 수신 |
| 캐시 | Redis 등 캐시 이용 |
| AI 모델 | **AWS Bedrock Sonnet 4.6** |
| 인프라 | EC2 |

---

### 2-7. Kafka UI

| 항목 | 내용 |
|------|------|
| 역할 | Kafka(MSK) 정보를 확인할 수 있는 UI가 설치된 서버 |
| 인프라 | EC2 |

---

### 2-8. 메인 DB 서버

| 항목 | 내용 |
|------|------|
| 구성 | PostgreSQL + TimescaleDB 설치 |
| 인프라 | EC2 |

---

## 3. 서비스 간 데이터 흐름

```
LoL API
  └─→ DataCenter Collector        (기초 정보 수집 → DB 저장)
        └─→ LOL Data Collector    (가공 후 필요 데이터만 저장)

LoL API (실시간)
  └─→ DataCenter Live Events      (실시간 수집 → MSK → DB 저장)
        └─→ LOL Live Events       (가공 후 Client에 제공)

LoL AI ←─ DB / Cache (Redis)
  └─→ Client (WebSocket)

Client
  ├─ REST API  (스케줄/팀/선수 정보)
  └─ WebSocket (실시간 stat / AI 응답)

모든 프로그램 ←─ Kafka(MSK) or 메인 DB (데이터 저장 및 전달)
```

---

## 4. 인프라 구성 다이어그램

```
                    ┌─────────────────────────────────────────────────────┐
                    │                   AWS (us-east-1)                    │
                    │                                                       │
  ┌─────────┐       │  ┌──────────────┐     ┌──────────────────────────┐  │
  │ Browser │──────►│  │  CloudFront  │────►│   S3 (Client Static)     │  │
  │ Mobile  │       │  └──────────────┘     └──────────────────────────┘  │
  │ Ext.    │       │                                                       │
  └─────────┘       │  ┌──────────────────────────────────────────────┐   │
       │            │  │              VPC (kazel-vpc)                  │   │
       │            │  │                                               │   │
       │            │  │  ┌──────────┐  REST/WS  ┌────────────────┐  │   │
       └───────────►│  │  │   ALB    │──────────►│  API Server    │  │   │
                    │  │  └──────────┘            └────────────────┘  │   │
                    │  │                                               │   │
                    │  │  ┌────────────────┐  ┌────────────────────┐  │   │
                    │  │  │ DataCenter     │  │ DataCenter Live    │  │   │
                    │  │  │ Collector (EC2)│  │ Events (EC2)       │  │   │
                    │  │  └───────┬────────┘  └──────────┬─────────┘  │   │
                    │  │         │                        │MSK         │   │
                    │  │  ┌──────▼────────┐  ┌──────────▼─────────┐  │   │
                    │  │  │ LOL Data      │  │ LOL Live Events    │  │   │
                    │  │  │ Collector(EC2)│  │ (EC2)              │  │   │
                    │  │  └───────┬────────┘  └──────────┬─────────┘  │   │
                    │  │         │                        │            │   │
                    │  │  ┌──────▼────────────────────────▼─────────┐ │   │
                    │  │  │           Main DB (EC2)                  │ │   │
                    │  │  │      PostgreSQL + TimescaleDB            │ │   │
                    │  │  └──────────────────────────────────────────┘ │   │
                    │  │                                               │   │
                    │  │  ┌──────────────┐  ┌────────────────────┐   │   │
                    │  │  │  LoL AI (EC2)│  │  Kafka UI (EC2)    │   │   │
                    │  │  │  Bedrock 4.6 │  │                    │   │   │
                    │  │  │  Redis Cache │  │                    │   │   │
                    │  │  └──────────────┘  └────────────────────┘   │   │
                    │  │                                               │   │
                    │  │  ┌──────────────────────────────────────┐   │   │
                    │  │  │  MCP Server (ECS)                    │   │   │
                    │  │  │  kazel-mcp-server                    │   │   │
                    │  │  │  https://mcp-dev-aws.rorr.club/mcp   │   │   │
                    │  │  └──────────────────────────────────────┘   │   │
                    │  └───────────────────────────────────────────────┘  │
                    └─────────────────────────────────────────────────────┘
```
