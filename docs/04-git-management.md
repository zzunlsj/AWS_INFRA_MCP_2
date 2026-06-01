# 04. Git 관리 규칙

## 1. MCP 서버 프로젝트 (AWS_INFRA_MCP_2)

### 1-1. 저장소 정보

| 항목 | 값 |
|------|----|
| 저장소 URL | `https://github.com/kazel-piepie/AWS_INFRA_MCP_2.git` |
| git user.email | `kazel@piepie.co` |
| git user.name | `kazel-piepie` |

### 1-2. 브랜치 전략

| 브랜치 | 역할 | 직접 push |
|--------|------|-----------|
| `feature/*` | 기능 개발 | 가능 |
| `develop` | 개발 환경, PR 머지 대상 | feature/* 에서 PR → merge만 허용 |
| `staging` | 스테이징 환경 | **직접 push 금지** → merge로만 코드 이동 |
| `prod` | 운영 환경 | **직접 push 금지** → merge로만 코드 이동 |

> **브랜치 사전 생성 필수**: `staging` / `prod` 는 직접 push 금지이지만, 빈 커밋(또는 develop에서 분기)으로 브랜치 자체는 반드시 먼저 생성해야 한다.
> **이유**: GitHub Environments에서 "해당 브랜치에서만 배포 허용" 규칙을 설정하려면 대상 브랜치가 GitHub에 존재해야만 선택 가능.

- 각 브랜치마다 시크릿 설정 변수, 일반 설정 변수 구성 (`.env` 참고)
- AWS 접속 정보는 `.env`를 참고해 GitHub Actions secrets에 등록
- **`git push` 실행 전 대상 브랜치가 `feature/*`인지 반드시 확인**

### 1-3. PR 생성 순서

```
1. 신규 파일 작성
2. git add . (user_init.md 포함 전체 스테이징)
3. git commit (현재 브랜치에서)
4. git push origin <feature-branch>
5. GitHub API 또는 gh CLI로 PR 생성 (develop 대상)
```

> 기존 파일이 있는 상태에서 `git checkout -f`는 **절대 사용 금지**

### 1-4. GitHub Environments 생성

- `repository-level secrets` (`gh secret set` 기본값)는 모든 브랜치에서 공유되므로 환경 격리 불가
- 브랜치별 격리를 위해 GitHub repo **Settings → Environments** 에서 `develop`, `staging`, `prod` 를 각각 Environment로 생성
- 각 Environment에 브랜치 배포 규칙 설정:
  - `develop` Environment → `develop` 브랜치에서만 배포 허용
  - `staging` Environment → `staging` 브랜치에서만 배포 허용
  - `prod` Environment → `prod` 브랜치에서만 배포 허용

### 1-5. GitHub Actions workflow에 environment 키 필수화

- workflow의 각 job에 `environment:` 키가 없으면 **Environment secrets를 참조하지 않음**
- 반드시 아래 형태로 구성:

```yaml
jobs:
  terraform:
    environment: ${{ needs.setup.outputs.environment }}  # ← 이 줄 필수
    steps:
      - ...
```

### 1-6. GitHub Environments 구성 규칙 (체크리스트)

1. GitHub repo → **Settings → Environments** 에서 `develop`, `staging`, `prod` 각각 생성
2. `staging` / `prod` 브랜치 선행 생성 필수 (빈 커밋이라도 push) — 배포 규칙 설정 시 브랜치 존재 필요
3. 환경별 secrets는 `--env <environment>` 옵션을 붙여 Environment secrets로 등록 (repository-level secrets 사용 금지)
4. workflow job에 `environment:` 키 반드시 포함
5. `prod` Environment에는 **Required reviewer** 설정 권장 (담당자 승인 없이 배포 차단)

### 1-7. CI/CD 흐름

```
feature/* → (PR) → develop → (담당자 수동 머지) → staging → (담당자 수동 머지) → prod
```

- 담당자 머지 시 자동으로 MCP_SERVER 관련 인프라가 생성되도록 CI/CD 구성
- 3가지 환경(develop / staging / prod)에 따라 스펙이 변경되도록 구성

---

## 2. AWS 인프라 코드 (AWS_INFRA_2)

### 2-1. 저장소 정보

| 항목 | 값 |
|------|----|
| 저장소 URL | `https://github.com/kazel-piepie/AWS_INFRA_2.git` |

### 2-2. 브랜치 전략

MCP 서버 프로젝트와 동일한 방식 적용:

| 브랜치 | 직접 push |
|--------|-----------|
| `feature/*` | 가능 |
| `develop` | feature/* 에서 PR → merge만 허용 |
| `staging` | **직접 push 금지** → merge로만 코드 이동 |
| `prod` | **직접 push 금지** → merge로만 코드 이동 |

### 2-3. CI/CD 흐름

```
feature/* → (PR) → develop → (담당자 수동 머지) → staging → (담당자 수동 머지) → prod
```

---

## 3. GIT 공통 안전 규칙

1. git 브랜치 작업 전 반드시 **모든 파일을 먼저 커밋**
2. `user_init.md` 파일은 **최초 커밋에 반드시 포함**
3. `.env`는 git에 동기화하지 않음 (`.gitignore`에 포함 필수)
4. 이 프로젝트의 내용이 추가, 변경, 삭제되면 **항상 PR까지 생성**
5. MCP 서버 코드 생성 시 **PR까지 자동 생성**
6. 기존 파일이 있는 상태에서 `git checkout -f` **절대 사용 금지**

---

## 4. GitHub Actions Secrets 등록 규칙

- GitHub Actions workflow를 생성하거나 수정할 때는 해당 workflow에서 참조하는 **모든 secrets를 즉시** `gh secret set`으로 등록 (`.env` 참고)
- 배포에 필요한 전제 조건(버킷, secrets, 파라미터 등)은 확인 없이 한 번에 완료
- **repository-level secrets 사용 금지** — 반드시 Environment secrets(`--env` 옵션)로 등록

### 등록 명령 예시

```bash
# Environment secrets 등록 (--env 옵션 필수 — repository-level 등록 금지)
gh secret set AWS_ACCESS_KEY_ID --env develop --body "$AWS_ACCESS_KEY_ID"
gh secret set AWS_SECRET_ACCESS_KEY --env develop --body "$AWS_SECRET_ACCESS_KEY"

gh secret set AWS_ACCESS_KEY_ID --env staging --body "$AWS_ACCESS_KEY_ID"
gh secret set AWS_SECRET_ACCESS_KEY --env staging --body "$AWS_SECRET_ACCESS_KEY"

gh secret set AWS_ACCESS_KEY_ID --env prod --body "$AWS_ACCESS_KEY_ID"
gh secret set AWS_SECRET_ACCESS_KEY --env prod --body "$AWS_SECRET_ACCESS_KEY"
```

> `--env` 없이 등록하면 repository-level secret이 되어 환경 격리가 불가능하다.
