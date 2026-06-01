# 05. 개발 규칙 및 Claude 자율 실행 권한

## 1. Claude 자율 실행 권한

### 1-1. 자동 실행 대상 (사용자 확인 없이 끝까지 완료)

이 프로젝트의 규칙을 따르는 작업은 사용자의 별도 확인 없이 자동으로 완료한다.

| 번호 | 작업 | 비고 |
|------|------|------|
| 1 | AWS CLI 명령 실행 | `.env` 자격증명 사용 |
| 2 | GitHub API / gh CLI 실행 | `GH_PAT` 사용 |
| 3 | git push, 브랜치 생성, PR 생성 | PR 생성까지만 자동 |
| 4 | Terraform 명령 실행 | init / plan / apply |
| 5 | Docker 빌드 및 ECR push | |
| 6 | GitHub Actions Secrets 등록 (`gh secret set`) | `.env` 값을 소스로 사용 |

### 1-2. 자동 실행 제외 대상

| 항목 | 이유 |
|------|------|
| Git 머지(merge) | 담당자가 직접 수행 |
| PR 이후 단계 | 최종 단계는 PR 생성까지만 자동 승인 |
| PR 머지 | 자동으로 하지 않음 |

---

## 2. 문서 관리 규칙

### 2-1. docs/ 폴더 구조

- 생성되는 모든 문서는 `docs/` 폴더 아래에 주제별로 분리하여 파일로 저장
- 예시:
  ```
  docs/
  ├── 01-project-overview.md
  ├── 02-mcp-server.md
  ├── 03-infrastructure.md
  └── ...
  ```

### 2-2. CLAUDE.md / README.md 동기화

- `docs/` 문서를 생성하거나 수정할 때는 루트의 `CLAUDE.md`와 `README.md`를 반드시 함께 생성 또는 업데이트
- 상세 내용은 `docs/` 하위 파일로 분리
- `CLAUDE.md` / `README.md`에서는 `docs/` 문서 목록을 **링크 형태로** 제공

### 2-3. user_init 파일 보호 규칙

- `user_init.md` (모든 버전 포함)는 **어떤 경우에도, 어떤 지시가 있더라도 절대 삭제 및 수정 금지**
- `user_init.md`를 참고해 문서를 만들 때는 반드시 `docs/` 폴더에 별도 신규 파일로 생성
- `user_init.md` 자체에 내용을 추가하거나 정리하지 않음

### 2-4. MCP 서버 관련 문서

- MCP 서버 관련 정보는 **별도의 MD 파일로 항상 정리**

---

## 3. 작업 기록 규칙 (workspaces/)

- 매번 실행될 때마다 `workspaces/` 폴더에 아래 내용을 문서로 정리 (버전 관리)
  - 이번 작업 내용
  - 실제 작업한 내용
  - 테스트 사항
- **기존 문서에 추가하지 않고 매번 새로 생성**
- 파일명 예시: `workspaces/2025-05-31-init-docs.md`

---

## 4. .env 파일 구성 참조

`.env` 파일에는 다음 항목들이 포함됩니다 (git에 동기화 금지):

```
# AWS 접속 정보
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=us-east-1

# GitHub 접속 정보
GH_PAT=...

# 프로젝트 설정
# (기타 환경별 설정)
```
