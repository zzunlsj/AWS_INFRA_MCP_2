# 02. MCP 서버 구성 및 배포

## 1. 코드 구조

```
mcp-server/
├── src/
│   ├── index.ts           ← HTTP 서버 엔트리포인트, 세션 관리
│   ├── server.ts          ← McpServer 생성, 도구 등록
│   ├── claude.ts          ← Claude CLI subprocess 실행 유틸리티
│   ├── credentials.ts     ← ~/.claude/.credentials.json watchFile + SSM 동기화
│   └── tools/
│       ├── infrastructure.ts  ← create_infrastructure, run_task, sync_credentials
│       └── status.ts          ← get_server_status
├── infra/
│   ├── main.tf            ← Terraform provider, backend 설정
│   ├── variables.tf       ← 입력 변수 (environment, image_tag 등)
│   ├── locals.tf          ← 환경별 ECS 스펙, 공통 prefix/tags
│   ├── ecr.tf             ← kazel-mcp-ecr ECR 리포지토리
│   ├── vpc.tf             ← kazel-mcp-vpc, 퍼블릭 서브넷 2개
│   ├── alb.tf             ← kazel-mcp-alb (idle timeout 4000s), HTTPS 리스너
│   ├── ecs.tf             ← ECS 클러스터/태스크/서비스, Auto Scaling
│   ├── iam.tf             ← ECS 실행 역할, 태스크 역할 (SSM, ECS Exec)
│   ├── ssm.tf             ← /kazel/mcp/claude-credentials SSM 파라미터
│   └── outputs.tf         ← ECR URL, ALB DNS, 엔드포인트 등
├── Dockerfile             ← 멀티스테이지 빌드 (builder + runtime)
└── .dockerignore
```

---

## 2. 제공 도구 (MCP Tools)

| 도구명 | 설명 |
|--------|------|
| `create_infrastructure` | Claude CLI로 RORR 프로젝트 Terraform 코드 생성, AWS_INFRA_2 PR 생성 |
| `run_task` | 임의 인프라 작업을 Claude CLI로 실행 (plan/gen 모델 선택) |
| `get_server_status` | MCP 서버 상태, Claude 인증 상태, AWS 계정 정보 확인 |
| `sync_credentials` | SSM Parameter Store에서 Claude 인증 정보 수동 동기화 |

---

## 3. Claude 호출 방법 및 인증

### 3-1. 호출 방식

- MCP 서버에서 Claude 호출 시 반드시 **`claude` CLI를 subprocess로 실행**
- `@anthropic-ai/sdk`, `@anthropic-ai/claude-code` SDK를 서버 코드에서 직접 import **금지**

```typescript
// 올바른 방법 - subprocess 호출 (src/claude.ts)
import { spawn } from 'child_process';
spawn('claude', ['--model', model, '-p', prompt], { env: { ...process.env, AWS_PAGER: '' } });

// 금지 - SDK 직접 import
// import Anthropic from '@anthropic-ai/sdk';  ← 금지
```

### 3-2. 인증 파일

| 항목 | 경로 |
|------|------|
| Claude CLI 인증 파일 | `~/.claude/.credentials.json` |
| 인증 방식 | `claude auth login`으로 생성된 파일 사용 |
| API Key 환경 변수 | **사용 금지** |

### 3-3. 인증 파일 관련 규칙

- `watchFile` 폴링 간격: **5초** — `fs.watchFile(path, { interval: 5000 }, callback)` 사용
- 변경 감지 시 gzip 압축 → base64 인코딩 → SSM SecureString Advanced 파라미터로 업로드
- `claude auth login`은 브라우저 인터랙션이 필요하므로 반드시 **사용자가 직접 수행**

---

## 4. Claude 인증 정보 SSM 저장 방식

| 항목 | 규칙 |
|------|------|
| 저장 대상 | `~/.claude/.credentials.json` **전체** |
| 저장 형식 | gzip 압축 → base64 인코딩 (SSM 용량 제한 대응) |
| 복원 방식 | base64 디코딩 → gunzip → `~/.claude/.credentials.json` 전체 덮어쓰기 |
| 업데이트 트리거 | watchFile 감지 → SSM에 자동 업로드 |
| 동기화 시점 | MCP 서버 시작 시 SSM에서 로컬로 자동 동기화 |
| SSM 파라미터명 | `/kazel/mcp/claude-credentials` |

### SSM Parameter Store 용량 제한

| 파라미터 타입 | 최대 용량 |
|---------------|-----------|
| Standard 파라미터 | 4KB |
| Advanced 파라미터 | 8KB (gzip으로 대응) |

---

## 5. 배포 구성

| 항목 | 값 |
|------|----|
| 배포 형태 | Docker 이미지 → ECR → ECS Fargate |
| 외부 URL | `https://mcp-dev-aws.rorr.club/mcp` |
| ALB idle timeout | **4000초** (1시간 이상) |
| Container port | 3000 |
| Health check | `GET /health` |

---

## 6. 환경별 ECS 스펙

| 환경 | CPU | Memory | Desired | Min | Max | Capacity Provider |
|------|-----|--------|---------|-----|-----|-------------------|
| develop | 1 vCPU | 2 GB | 1 | 1 | 2 | FARGATE_SPOT |
| staging | 2 vCPU | 4 GB | 1 | 1 | 3 | FARGATE_SPOT |
| prod | 4 vCPU | 8 GB | 2 | 2 | 10 | FARGATE |

- 아키텍처: **x86_64** (X86_64, linux/amd64)
- prod 환경만 FARGATE (안정성), 나머지는 FARGATE_SPOT (비용 최적화)

---

## 7. Docker 이미지 구성

### 빌더 스테이지
```
FROM node:20-bookworm-slim AS builder
npm install           ← devDependencies 포함 (TypeScript 컴파일 필요)
npm run build         ← tsc → dist/
```

### 런타임 스테이지
```
FROM node:20-bookworm-slim AS runtime
설치: AWS CLI v2 (x86_64), claude CLI (npm global), Terraform 1.9.5, gh CLI
npm install --omit=dev  ← prod 의존성만
ENV AWS_PAGER=""         ← pager 오류 방지
```

> Node.js subprocess로 AWS CLI 호출 시 env에 `AWS_PAGER: ''` **반드시 포함** (`src/claude.ts`에 구현됨)

### GitHub Secret 등록 프로그램 사전 설치

- Docker 이미지 생성 시 GitHub Secrets 등록에 필요한 프로그램(`gh` CLI 등)을 **빌드 시점에 사전 설치**
- 런타임 의존성 문제 방지를 위해 Docker 빌드 시 설치를 완료해야 함
- `gh` CLI는 런타임 스테이지에서 시스템 패키지(`apt-get`)로 설치

---

## 8. MCP 세션 관리

```typescript
// sessions.set()은 반드시 handleRequest() 이후에 호출
await transport.handleRequest(req, res, req.body);
if (transport.sessionId) {
  sessions.set(transport.sessionId, { server, transport });
}
```

- `sessionId`는 `handleRequest()` 실행 중에 할당됨
- 이전에 호출하면 `sessionId`가 `null`이어서 세션이 저장되지 않음

---

## 9. ECS Exec 접속 (connect-mcp.sh)

```bash
./connect-mcp.sh [environment]   # 기본값: develop
```

### 필수 조건

- `session-manager-plugin` PATH에 존재해야 함

### WSL 설치 방법

```bash
curl -fsSL https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb \
  -o /tmp/ssm.deb
dpkg -x /tmp/ssm.deb /tmp/ssm-plugin
mkdir -p ~/bin
cp /tmp/ssm-plugin/usr/local/sessionmanagerplugin/bin/session-manager-plugin ~/bin/
export PATH="$HOME/bin:$PATH"
```

### 접속 후 최초 인증

```bash
# 컨테이너 내부에서 실행 (브라우저 필요 — 사용자가 직접 수행)
claude auth login
```

---

## 10. CI/CD

### 워크플로우 파일

`.github/workflows/deploy-mcp-server.yml`

### Job 순서

```
terraform job  → S3/DynamoDB 백엔드 생성 + ECR + ECS 인프라 생성
docker job     → Docker build → ECR push → ECS 서비스 업데이트
```

### 트리거 브랜치

| 브랜치 | 액션 |
|--------|------|
| `develop` | Terraform plan + apply + Docker build/push |
| `staging` | Terraform plan + apply + Docker build/push |
| `prod` | Terraform plan + apply + Docker build/push |
| PR → `develop` | Terraform plan만 실행 (apply 없음) |
