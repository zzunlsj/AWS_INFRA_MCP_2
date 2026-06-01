# RORR AWS Infra MCP 프로젝트 - 통합 가이드 문서 v2

> 이 문서는 `user_init1.md` 를 기반으로 항목별 상세 정리한 참조 문서입니다.
> `user_init.md`, `user_init1.md`, `user_init2.md` 는 어떤 경우에도 삭제 및 수정하지 않습니다.
> **v2 변경사항**: GitHub Environments 구성 규칙 추가, Docker secret 등록 프로그램 사전 설치 규칙 추가, 브랜치 사전 생성 규칙 명확화

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [명칭 및 네이밍 규칙](#2-명칭-및-네이밍-규칙)
3. [문서 관리 규칙](#3-문서-관리-규칙)
4. [AWS 설정 기본값](#4-aws-설정-기본값)
5. [Claude 자율 실행 권한](#5-claude-자율-실행-권한)
6. [Claude 호출 방법 및 인증](#6-claude-호출-방법-및-인증)
7. [Claude 인증 정보 SSM 저장 방식](#7-claude-인증-정보-ssm-저장-방식)
8. [SSM Parameter Store 용량 제한](#8-ssm-parameter-store-용량-제한)
9. [인프라 사이즈 정책](#9-인프라-사이즈-정책)
10. [MCP 서버 구성 및 배포](#10-mcp-서버-구성-및-배포)
11. [MCP 세션 관리](#11-mcp-세션-관리)
12. [ECS Exec 접속 (connect-mcp.sh)](#12-ecs-exec-접속-connect-mcpsh)
13. [Git 관리 - MCP 서버 프로젝트 (AWS_INFRA_MCP_2)](#13-git-관리---mcp-서버-프로젝트-aws_infra_mcp_2)
14. [Git 관리 - AWS 인프라 코드 (AWS_INFRA_2)](#14-git-관리---aws-인프라-코드-aws_infra_2)
15. [GIT 공통 안전 규칙](#15-git-공통-안전-규칙)
16. [Docker 생성 규칙](#16-docker-생성-규칙)
17. [AWS 리소스 description 필드 작성 규칙](#17-aws-리소스-description-필드-작성-규칙)
18. [작업 기록 (workspaces)](#18-작업-기록-workspaces)
19. [프로젝트 서비스 아키텍처 가이드](#19-프로젝트-서비스-아키텍처-가이드)
20. [GitHub Environments 구성 규칙](#20-github-environments-구성-규칙)

---

## 1. 프로젝트 개요

- **목적**: RORR 프로젝트를 서비스하기 위한 전용 AWS 인프라를 생성하는 MCP 서버를 만드는 프로젝트
- **외부 DNS 관련 작업**: 사용자가 직접 관리 (Claude 자동 처리 대상 아님)

---

## 2. 명칭 및 네이밍 규칙

| 대상 | 규칙 | 예시 |
|------|------|------|
| MCP 서버 자체 및 내부에서 생성한 RORR 프로젝트 인프라 | 이름 앞에 `kazel` prefix 필수 | `kazel-mcp-server`, `kazel-vpc` |
| MCP 서버 구동을 위해 생성한 인프라 | 이름에 `mcp` 포함 | `kazel-mcp-ecr`, `kazel-mcp-alb` |

---

## 3. 문서 관리 규칙

### 3-1. docs/ 폴더 구조

- 생성되는 모든 문서는 `docs/` 폴더 아래에 주제별로 분리하여 파일로 저장
- 예시:
  ```
  docs/
  ├── 01-project-overview.md
  ├── 02-mcp-server.md
  ├── 03-infrastructure.md
  └── ...
  ```

### 3-2. CLAUDE.md / README.md 동기화

- `docs/` 문서를 생성하거나 수정할 때는 루트의 `CLAUDE.md` 와 `README.md` 를 반드시 함께 생성 또는 업데이트
- 상세 내용은 `docs/` 하위 파일로 분리
- `CLAUDE.md` / `README.md` 에서는 `docs/` 문서 목록을 **링크 형태로** 제공

### 3-3. user_init 파일 보호 규칙

- `user_init.md` (모든 버전 포함) 는 **어떤 경우에도, 어떤 지시가 있더라도 절대 삭제 및 수정 금지**
- `user_init.md` 를 참고해 문서를 만들 때는 반드시 `docs/` 폴더에 별도 신규 파일로 생성
- `user_init.md` 자체에 내용을 추가하거나 정리하지 않음

### 3-4. MCP 서버 관련 문서

- MCP 서버 관련 정보는 **별도의 MD 파일로 항상 정리**

---

## 4. AWS 설정 기본값

| 항목 | 값 |
|------|----|
| AWS 리전 | `us-east-1` (반드시 고정) |
| AWS 접속 정보 | `.env` 파일의 자격증명 사용 |
| .env git 동기화 | 금지 (`.gitignore` 에 반드시 포함) |
| SSL 인증서 | `rorr.club` 인증서 사용 |

---

## 5. Claude 자율 실행 권한

### 5-1. 자동 실행 대상 (사용자 확인 없이 끝까지 완료)

이 프로젝트의 규칙을 따르는 작업은 사용자의 별도 확인 없이 자동으로 완료한다.

| 번호 | 작업 | 비고 |
|------|------|------|
| 1 | AWS CLI 명령 실행 | `.env` 자격증명 사용 |
| 2 | GitHub API / gh CLI 실행 | `GH_PAT` 사용 |
| 3 | git push, 브랜치 생성, PR 생성 | PR 생성까지만 자동 |
| 4 | Terraform 명령 실행 | init / plan / apply |
| 5 | Docker 빌드 및 ECR push | |
| 6 | GitHub Actions Secrets 등록 (`gh secret set`) | `.env` 값을 소스로 사용 |

### 5-2. 자동 실행 제외 대상

- **Git 머지(merge)는 자동 실행 금지** — 담당자가 직접 수행
- **최종 단계는 PR 생성까지만 자동 승인** — PR 이후 단계는 자동 승인 하지 않음
- **PR 머지는 자동으로 하지 않음**

### 5-3. GitHub Actions Secrets 등록 규칙

- GitHub Actions workflow를 생성하거나 수정할 때는 해당 workflow에서 참조하는 **모든 secrets를 즉시** `gh secret set` 으로 등록 (`.env` 참고)
- 배포에 필요한 전제 조건(버킷, secrets, 파라미터 등)은 확인 없이 한 번에 완료

### 5-4. CI/CD 전제 조건 자동화

- Terraform state backend (S3 버킷, DynamoDB 테이블 등) 포함, CI/CD 실행에 필요한 **모든 전제 조건은 GitHub Actions workflow 안에서 자동으로 생성**
- 별도로 수동 실행해야 하는 사전 스크립트(`bootstrap.sh` 등) 생성 금지

---

## 6. Claude 호출 방법 및 인증

### 6-1. 호출 방식

- MCP 서버에서 Claude 호출 시 반드시 **`claude` CLI를 subprocess로 실행**
- `@anthropic-ai/sdk`, `@anthropic-ai/claude-code` SDK를 서버 코드에서 직접 import **금지**

### 6-2. 인증 파일

| 항목 | 경로 |
|------|------|
| Claude CLI 인증 파일 | `~/.claude/.credentials.json` |
| 인증 방식 | `claude auth login` 으로 생성된 파일 사용 |
| API Key 환경 변수 | **사용 금지** |

### 6-3. 인증 파일 대상 작업 규칙

- `watchFile`, 백업/복원 로직 모두 `~/.claude/.credentials.json` 을 대상으로 작성
- `watchFile` 폴링 간격: **5초** (10초는 너무 느림)

---

## 7. Claude 인증 정보 SSM 저장 방식

| 항목 | 규칙 |
|------|------|
| 저장 대상 | `~/.claude/.credentials.json` **전체** |
| 복원 방식 | `~/.claude/.credentials.json` 전체 덮어쓰기 |
| 업데이트 트리거 | claude.ai 인증 정보가 업데이트되면 SSM Parameter Store에 업로드 |
| 동기화 시점 | MCP 서버 재배포 시 SSM에서 로컬로 동기화 |

---

## 8. SSM Parameter Store 용량 제한

| 파라미터 타입 | 최대 용량 |
|---------------|-----------|
| Standard 파라미터 | 4KB |
| Advanced 파라미터 | 8KB |

- 대용량 데이터는 반드시 **압축 후 저장** 하거나 **S3를 사용**

---

## 9. 인프라 사이즈 정책

### 9-1. 환경별 스펙 정의 원칙

- `develop` / `staging` / `prod` 환경에 따라 스펙 구분 정의
- `develop`: 테스트에 필요한 최소 사항으로 정의
- 스펙은 명시적으로 구성

### 9-2. 하드웨어 선택 기준

| 기준 | 규칙 |
|------|------|
| 프로세서 | x86 아키텍처 사용 |
| 비용 최적화 | 동일한 스펙일 경우 비용이 낮은 타입 선택 |
| 예시 | `t3.small` 보다 `t3a.small` 선택 |

---

## 10. MCP 서버 구성 및 배포

### 10-1. 코드 구조

```
<project-root>/
├── mcp-server/
│   ├── src/            ← MCP 서버 코드
│   └── infra/          ← ECS 배포용 Terraform 코드
```

### 10-2. 핵심 규칙

| 항목 | 규칙 |
|------|------|
| Claude 사용 방식 | 반드시 `claude` CLI 사용, SDK/API 직접 사용 금지 |
| 인증 초기화 | 사용자가 터미널로 접속 후 최초 1회 `claude auth login` 수행 |
| 인증 유지 | claude.ai 인증 정보 업데이트 시 SSM Parameter Store에 업로드 |
| 재배포 시 | SSM에서 claude.ai 인증 정보를 로컬에 동기화 |
| 배포 형태 | Docker 이미지 → ECR → ECS |
| 외부 URL | `https://mcp-dev-aws.rorr.club/mcp` |
| ALB timeout | 1시간 이상 최대치 설정 |
| 인프라 코드 처리 범위 | MCP connector 호출 시 AWS_INFRA_MCP 프로젝트는 수정하지 않고, MCP Server가 생성한 AWS 인프라 코드만 핸들링 |

### 10-3. Docker 이미지 요구사항

- Docker 컨테이너 내부에 AWS CLI 및 claude CLI 설치 포함
- `claude cli` 를 충분히 실행할 수 있는 스펙으로 설정

### 10-4. 접속 스크립트

- MCP 서버에 접속 가능한 **접속용 쉘 스크립트** 별도 생성 필요

### 10-5. CI/CD

- 담당자가 PR 머지 시 자동으로 AWS에 MCP Server 인프라가 생성되도록 CI/CD 구성

---

## 11. MCP 세션 관리

- `StreamableHTTPServerTransport` 의 `sessionId` 는 `handleRequest` 실행 중에 할당됨
- `sessions.set()` 은 반드시 `handleRequest` **이후에** 호출
  - 이전에 호출하면 `sessionId` 가 `null` 이어서 세션이 저장되지 않음

---

## 12. ECS Exec 접속 (connect-mcp.sh)

### 12-1. 필수 조건

- `aws ecs execute-command` 실행 시 `session-manager-plugin` 필수

### 12-2. WSL 설치 방법

```bash
curl -fsSL https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb \
  -o /tmp/ssm.deb
dpkg -x /tmp/ssm.deb /tmp/ssm-plugin
cp /tmp/ssm-plugin/usr/local/sessionmanagerplugin/bin/session-manager-plugin ~/bin/
```

### 12-3. PATH 설정

```bash
export PATH="$HOME/bin:$PATH"
```

### 12-4. 주의사항

- `claude auth login` 은 브라우저 인터랙션이 필요하므로 반드시 **사용자가 직접 수행**

---

## 13. Git 관리 - MCP 서버 프로젝트 (AWS_INFRA_MCP_2)

### 13-1. 저장소 정보

| 항목 | 값 |
|------|----|
| 저장소 URL | `https://github.com/kazel-piepie/AWS_INFRA_MCP_2.git` |
| git user.email | `kazel@piepie.co` |
| git user.name | `kazel-piepie` |

### 13-2. 브랜치 전략

| 브랜치 | 역할 | 직접 push |
|--------|------|-----------|
| `develop` | 개발 환경, PR 머지 대상 | 가능 (feature/* 에서만) |
| `staging` | 스테이징 환경 | **직접 push 금지** → merge로만 코드 이동 |
| `prod` | 운영 환경 | **직접 push 금지** → merge로만 코드 이동 |

> **브랜치 사전 생성 필수**: `staging` / `prod` 는 직접 push 금지이지만, 빈 커밋(또는 develop에서 분기)으로 브랜치 자체는 반드시 먼저 생성해야 한다.
> **이유**: GitHub Environments에서 "해당 브랜치에서만 배포 허용" 규칙을 설정하려면 대상 브랜치가 GitHub에 존재해야만 선택 가능.

- 각 브랜치마다 시크릿 설정 변수, 일반 설정 변수 구성 (`.env` 참고)
- AWS 접속 정보는 `.env` 를 참고해 GitHub Actions secrets에 등록
- `git push` 실행 전 대상 브랜치가 `feature/*` 인지 반드시 확인

### 13-3. PR 생성 순서

```
1. 신규 파일 작성
2. git add . (user_init.md 포함 전체 스테이징)
3. git commit (현재 브랜치에서)
4. git push origin <feature-branch>
5. GitHub API 또는 gh CLI로 PR 생성 (develop 대상)
```

> 기존 파일이 있는 상태에서 `git checkout -f` 는 **절대 사용 금지**

### 13-4. CI/CD

- 담당자 머지 시 자동으로 MCP_SERVER 관련 인프라가 생성되도록 CI/CD 구성
- `develop` → `staging` → (담당자 수동 머지) → `prod` 흐름
- 3가지 환경 형태(develop/staging/prod)에 따라 스펙이 변경되도록 구성

### 13-5. GitHub Environments 생성

- `repository-level secrets` (`gh secret set`) 는 모든 브랜치에서 공유되므로 환경 격리 불가
- 브랜치별 격리를 위해 GitHub repo **Settings → Environments** 에서 `develop`, `staging`, `prod` 를 각각 Environment로 생성
- 각 Environment에 브랜치 배포 규칙 설정:
  - `develop` Environment → `develop` 브랜치에서만 배포 허용
  - `staging` Environment → `staging` 브랜치에서만 배포 허용
  - `prod` Environment → `prod` 브랜치에서만 배포 허용

### 13-6. GitHub Actions workflow에 environment 키 필수화

- workflow의 각 job에 `environment:` 키가 없으면 **Environment secrets를 참조하지 않음**
- 반드시 아래 형태로 구성:

```yaml
jobs:
  terraform:
    environment: ${{ needs.setup.outputs.environment }}  # ← 이 줄 필수
```

### 13-7. GitHub Environments 구성 규칙

1. GitHub repo Settings → Environments에서 `develop`, `staging`, `prod` 를 각각 생성
2. `staging` / `prod` 브랜치 선행 생성 필수 (빈 커밋이라도 push) — Environments 배포 규칙 설정 시 브랜치가 존재해야 함
3. 환경별 secrets는 `--env <environment>` 옵션을 붙여 Environment secrets로 등록 (repository-level secrets 사용 금지)
4. workflow job에 `environment:` 키 반드시 포함
5. `prod` Environment에는 **Required reviewer** 설정 권장 (담당자 승인 없이 배포 차단)

---

## 14. Git 관리 - AWS 인프라 코드 (AWS_INFRA_2)

### 14-1. 저장소 정보

| 항목 | 값 |
|------|----|
| 저장소 URL | `https://github.com/kazel-piepie/AWS_INFRA_2.git` |

### 14-2. 브랜치 전략

MCP 서버 프로젝트와 동일한 방식 적용:

| 브랜치 | 직접 push |
|--------|-----------|
| `develop` | 가능 (feature/* 에서만) |
| `staging` | **직접 push 금지** → merge로만 코드 이동 |
| `prod` | **직접 push 금지** → merge로만 코드 이동 |

### 14-3. 인프라 생성 기준

- 생성되는 인프라는 [19. 프로젝트 서비스 아키텍처 가이드](#19-프로젝트-서비스-아키텍처-가이드) 를 참고

### 14-4. CI/CD 및 배포 후 문서화

- 담당자 머지 시 자동으로 프로젝트 관련 AWS 인프라가 생성되도록 CI/CD 구성
- `develop` → `staging` → (담당자 수동 머지) → `prod` 흐름
- 실제 배포가 끝나면 **생성 정보에 대한 내용을 별도의 문서로 정리**

---

## 15. GIT 공통 안전 규칙

1. git 브랜치 작업 전 반드시 **모든 파일을 먼저 커밋**
2. `user_init.md` 파일은 **최초 커밋에 반드시 포함**
3. `.env` 는 git에 동기화하지 않음 (`.gitignore` 에 포함 필수)
4. 이 프로젝트의 내용이 추가, 변경, 삭제되면 **항상 PR까지 생성**
5. MCP 서버 코드 생성 시 **PR까지 자동 생성**

---

## 16. Docker 생성 규칙

### 16-1. 기본 규칙

| 항목 | 규칙 |
|------|------|
| `package.json` 없을 때 | 빌드 되도록 처리 |
| npm 설치 명령 | `npm install` 사용 (`npm ci` 는 `package-lock.json` 없으면 실패하므로 사용 금지) |
| 빌더 스테이지 | `npm install` (devDependencies 포함 — TypeScript 컴파일에 필요) |
| 런타임 스테이지 | `npm install --omit=dev` (prod 의존성만) |
| 스테이지 분리 | 빌더 스테이지 / 런타임 스테이지 **반드시 분리** |

### 16-2. GitHub Actions workflow 내 Job 순서

```
terraform job  → ECR 생성
docker job     → ECR에 이미지 push
```

### 16-3. Docker 컨테이너 AWS CLI Pager 오류 대응

**원인**: 컨테이너에 `less` 가 없으면 AWS CLI 출력 시 pager를 찾지 못해 실패

**해결 방법 (택일)**:

| 방법 | 처리 |
|------|------|
| 방법 1 | Dockerfile에 `less` 설치 추가 |
| 방법 2 | AWS CLI 호출 시 `--no-cli-pager` 옵션 추가 |
| 방법 3 | 환경변수 `AWS_PAGER=""` 설정 |

> Node.js subprocess로 AWS CLI를 호출할 때는 env에 `AWS_PAGER: ''` 를 **반드시 포함**할 것

### 16-4. GitHub Secret 등록 프로그램 사전 설치

- Docker 이미지 생성 시 GitHub Secrets 등록에 필요한 프로그램(`gh` CLI 등)을 **사전에 설치**
- Docker 빌드 시점에 설치를 완료해 런타임 의존성 문제 방지

---

## 17. AWS 리소스 description 필드 작성 규칙

### 17-1. 원칙

AWS 리소스의 `description` 필드에는 반드시 **영문(ASCII)만 사용**
- 한글 입력 시 Terraform apply 오류 발생

### 17-2. 허용 문자

```
0-9  A-Z  a-z  _  .  :  /  (  )  #  ,  @  [  ]  +  =  &  ;  {  }  !  $  *  -
```

### 17-3. 금지 문자

- 한글, 일본어, 중국어 등 **멀티바이트 문자 전체 금지**

### 17-4. 적용 범위

| AWS 리소스 | description 속성 |
|-----------|-----------------|
| `aws_security_group` | description |
| `aws_iam_policy` | description |
| `aws_iam_role` | description |
| `aws_lb_target_group` | description |
| 기타 모든 AWS 리소스 | description 속성 전체 |

---

## 18. 작업 기록 (workspaces)

- 매번 실행될 때마다 `workspaces/` 폴더에 아래 내용을 문서로 정리 (버전 관리)
  - 이번 작업 내용
  - 실제 작업한 내용
  - 테스트 사항
- **기존 문서에 추가하지 않고 매번 새로 생성**

---

## 19. 프로젝트 서비스 아키텍처 가이드

### 19-1. Client (유저)

| 항목 | 내용 |
|------|------|
| 접속 방법 | Chrome Extension, Web, Mobile |
| 주요 기능 | 경기 일정 / 팀 / 선수 정보 확인, e-sports 실시간 경기 stat 확인, AI 컴패니언 채팅 및 경기 응원, 스트릭 방식 퀴즈 |
| 통신 방식 | 스케줄 등 정보: REST API / 실시간 stat: WebSocket |
| 인프라 | S3 + CloudFront |

---

### 19-2. DataCenter Collector

| 항목 | 내용 |
|------|------|
| 역할 | LoL API에서 스케줄 정보, 팀, 선수 등 기초 정보 수집 |
| 접속 정보 | LoL API URL 및 인증 키 필요 |
| 데이터 저장 | Raw Data 원본 그대로 DB에 저장 |
| DB | EC2 - PostgreSQL + TimescaleDB |
| 인프라 | EC2 |
| 확장성 | 추후 다른 게임, 다른 스포츠 장르도 수집 가능 |

---

### 19-3. LOL Data Collector

| 항목 | 내용 |
|------|------|
| 역할 | DataCenter에서 LoL 데이터만 수집, 가공하여 필요한 데이터만 저장 |
| DB | EC2 - PostgreSQL + TimescaleDB |

---

### 19-4. DataCenter Live Events

| 항목 | 내용 |
|------|------|
| 역할 | 실시간 경기 정보 수집 |
| 데이터 저장 | Raw Data 원본 그대로 DB에 저장 |
| 시스템 간 데이터 전달 | 내부적으로 MSK (Managed Streaming for Kafka) 이용 |
| DB | EC2 - PostgreSQL + TimescaleDB |
| 인프라 | EC2 |
| 확장성 | 추후 다른 게임, 다른 스포츠 장르도 수집 가능 |

---

### 19-5. LOL Live Events

| 항목 | 내용 |
|------|------|
| 역할 | DataCenter Live Events에서 LoL live events 데이터만 수집 / 가공 후 Client에 제공 |
| DB | EC2 - PostgreSQL + TimescaleDB |
| 인프라 | EC2 |

---

### 19-6. LoL AI

| 항목 | 내용 |
|------|------|
| 역할 | 경기 맥락을 읽어 고객에게 제공 |
| 응답 방식 | 토큰 비용 고려 → 개인 맞춤 응답보다 경기 흐름 관련 정보 제공, 모든 클라이언트가 동일한 정보 수신 |
| 캐시 | Redis 등 캐시 이용 |
| AI 모델 | AWS Bedrock Sonnet 4.6 |
| 인프라 | EC2 |

---

### 19-7. Kafka UI

| 항목 | 내용 |
|------|------|
| 역할 | Kafka 정보를 확인할 수 있는 UI가 설치된 서버 |
| 인프라 | EC2 |

---

### 19-8. 메인 DB 서버

| 항목 | 내용 |
|------|------|
| 구성 | PostgreSQL + TimescaleDB 설치 |
| 인프라 | EC2 |

---

### 19-9. 서비스 간 데이터 흐름 요약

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

## 20. GitHub Environments 구성 규칙

> **v2 신규 섹션** — `user_init1.md` 항목 24.13~24.15 기반

### 20-1. Environment 격리 원칙

- `repository-level secrets` (`gh secret set` 기본값) 는 모든 브랜치에서 공유 → 환경 격리 불가
- 브랜치별 환경을 격리하려면 반드시 **GitHub Environments** 를 사용해야 함

### 20-2. Environments 생성 절차

1. GitHub repo → **Settings → Environments** 에서 `develop`, `staging`, `prod` 각각 생성
2. `staging` / `prod` 브랜치는 반드시 선행 생성 (빈 커밋이라도 push) — 배포 규칙 설정 시 브랜치 존재 필요
3. 각 Environment에 **브랜치 배포 규칙** 설정 (`develop` → `develop` 브랜치, `staging` → `staging` 브랜치, `prod` → `prod` 브랜치)

### 20-3. Secrets 등록 방법

```bash
# Environment secrets 등록 (--env 옵션 필수)
gh secret set SECRET_NAME --env develop --body "value"
gh secret set SECRET_NAME --env staging --body "value"
gh secret set SECRET_NAME --env prod    --body "value"
```

- `--env` 없이 등록하면 repository-level secret → 환경 격리 불가
- **repository-level secrets 사용 금지**, 반드시 Environment secrets로 등록

### 20-4. workflow job에 environment 키 필수화

```yaml
jobs:
  terraform:
    environment: ${{ needs.setup.outputs.environment }}  # ← 반드시 포함
    steps:
      - ...
```

- `environment:` 키가 없으면 Environment secrets를 참조하지 않으므로 **반드시 포함**

### 20-5. prod Environment 보호 설정

- `prod` Environment에는 **Required reviewer** 설정 권장
- 담당자 승인 없이 prod 배포가 실행되지 않도록 차단

---

*최종 정리: user_init1.md 기반 상세 정리본 v2 (수정 금지)*
