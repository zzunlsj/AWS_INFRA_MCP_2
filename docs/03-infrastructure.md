# 03. AWS 인프라 구성 규칙

## 1. 인프라 사이즈 정책

### 1-1. 환경별 스펙 정의 원칙

| 환경 | 정의 원칙 |
|------|-----------|
| `develop` | 테스트에 필요한 최소 사항으로 정의 |
| `staging` | 스테이징 환경에 적합한 중간 스펙 |
| `prod` | 운영 환경에 적합한 안정적 스펙 |

- 스펙은 명시적으로 구성 (모호한 설정 금지)
- 환경에 따라 스펙이 동적으로 변경되도록 Terraform 변수로 구성

### 1-2. 하드웨어 선택 기준

| 기준 | 규칙 |
|------|------|
| 프로세서 | x86 아키텍처 사용 |
| 비용 최적화 | 동일한 스펙일 경우 비용이 낮은 타입 선택 |
| 예시 | `t3.small` 보다 `t3a.small` 선택 |

---

## 2. AWS 리소스 description 필드 작성 규칙

### 2-1. 원칙

AWS 리소스의 `description` 필드에는 반드시 **영문(ASCII)만 사용**
- 한글 입력 시 Terraform apply 오류 발생

### 2-2. 허용 문자

```
0-9  A-Z  a-z  _  .  :  /  (  )  #  ,  @  [  ]  +  =  &  ;  {  }  !  $  *  -
```

### 2-3. 금지 문자

- 한글, 일본어, 중국어 등 **멀티바이트 문자 전체 금지**

### 2-4. 적용 범위

| AWS 리소스 | description 속성 |
|-----------|-----------------|
| `aws_security_group` | description |
| `aws_iam_policy` | description |
| `aws_iam_role` | description |
| `aws_lb_target_group` | description |
| 기타 모든 AWS 리소스 | description 속성 전체 |

---

## 3. CI/CD 전제 조건 자동화 규칙

- Terraform state backend (S3 버킷, DynamoDB 테이블 등) 포함, CI/CD 실행에 필요한 **모든 전제 조건은 GitHub Actions workflow 안에서 자동으로 생성**
- 별도로 수동 실행해야 하는 사전 스크립트(`bootstrap.sh` 등) 생성 **금지**

---

## 4. AWS 인프라 저장소 (AWS_INFRA_2)

MCP 서버가 생성하는 RORR 프로젝트 인프라 코드는 별도 저장소에서 관리합니다.

| 항목 | 값 |
|------|----|
| 저장소 URL | `https://github.com/kazel-piepie/AWS_INFRA_2.git` |

- 생성되는 인프라는 [06-service-architecture.md](./06-service-architecture.md) 참고
- 실제 배포가 끝나면 **생성 정보에 대한 내용을 별도의 문서로 정리**
- 담당자 머지 시 자동으로 프로젝트 관련 AWS 인프라가 생성되도록 CI/CD 구성
