# 01. 프로젝트 개요 및 네이밍 규칙

## 1. 프로젝트 목적

RORR 프로젝트를 서비스하기 위한 **전용 AWS 인프라를 생성하는 MCP 서버**를 만드는 프로젝트입니다.

- MCP 서버는 Claude AI를 통해 AWS 인프라 생성을 자동화합니다.
- 외부 DNS 관련 작업은 사용자가 직접 관리합니다 (Claude 자동 처리 대상 아님).

---

## 2. 프로젝트 구성 저장소

| 저장소 | 역할 | URL |
|--------|------|-----|
| AWS_INFRA_MCP_2 | MCP 서버 코드 + 인프라 Terraform | https://github.com/kazel-piepie/AWS_INFRA_MCP_2.git |
| AWS_INFRA_2 | MCP 서버가 생성한 RORR 프로젝트 인프라 코드 | https://github.com/kazel-piepie/AWS_INFRA_2.git |

---

## 3. 네이밍 규칙

| 대상 | 규칙 | 예시 |
|------|------|------|
| MCP 서버 자체 및 내부에서 생성한 RORR 프로젝트 인프라 | 이름 앞에 `kazel` prefix 필수 | `kazel-mcp-server`, `kazel-vpc` |
| MCP 서버 구동을 위해 생성한 인프라 | 이름에 `mcp` 포함 | `kazel-mcp-ecr`, `kazel-mcp-alb` |

---

## 4. AWS 설정 기본값

| 항목 | 값 |
|------|----|
| AWS 리전 | `us-east-1` (변경 불가) |
| AWS 접속 정보 | 프로젝트 루트 `.env` 파일의 자격증명 사용 |
| .env git 동기화 | **금지** (`.gitignore`에 반드시 포함) |
| SSL 인증서 | `rorr.club` 인증서 사용 |

---

## 5. 프로젝트 디렉토리 구조

```
<project-root>/
├── .env                    ← AWS/GitHub 접속 정보 (git 동기화 금지)
├── CLAUDE.md               ← Claude 작업 지침 + docs 링크
├── README.md               ← 프로젝트 소개 + docs 링크
├── docs/                   ← 주제별 상세 문서
│   ├── 01-project-overview.md
│   ├── 02-mcp-server.md
│   ├── 03-infrastructure.md
│   ├── 04-git-management.md
│   ├── 05-development-rules.md
│   ├── 06-service-architecture.md
│   └── 07-workspace-log.md
├── mcp-server/
│   ├── src/                ← MCP 서버 소스 코드
│   └── infra/              ← ECS 배포용 Terraform 코드
├── user_inits/             ← 원본 초기화 문서 (절대 수정/삭제 금지)
│   ├── user_init.md
│   └── user_init1.md
└── workspaces/             ← 작업 기록 (매 실행마다 신규 생성)
```
