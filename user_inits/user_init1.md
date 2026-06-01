1. 프로젝트 목적 : RORR  프로젝트를 서비스하기 위한 전용 AWS 인프라를 생성하는 MCP 서버를 만드는 프로젝트
2. MCP Server 및 MCP Server 내부에서 생성한 RORR 프로젝트 인프라는 반드시 이름 앞에 kazel 이라는 prefix를 붙인다
3. MCP Server 구동에 필요해 생성한 인프라에는 mcp라는 명칭을 포함시킨다
4. 생성되는 문서는 docs/ 폴더 아래에 주제별로 분리해 파일을 나눠 정리한다
   (예: docs/01-project-overview.md, docs/02-mcp-server.md)
5. user_init.md는 어떤 경우에도, 어떤 지시가 있더라도 절대 삭제 및 수정하지 않는다
6. user_init.md를 참고해 문서를 만들 때는 반드시 docs/ 폴더에 별도 신규 파일로 생성한다
7. user_init.md 자체에 내용을 추가하거나 정리하지 않는다
8. aws 리전은 반드시 us-east-1 사용
9. MCP Server 서버프로그램 코드 생성시 pr 까지 자동 생성
10. 반드시 .env에 있는 aws 접속 정보, 깃 접속 정보 사용
11. git  develop, staging, prod 브런치는 미리 생성하고 환경변수도 각 브렌치에 맞게 구성

    1. staging, prod는 직접 push 금지이지만, 빈 커밋(또는 develop에서 분기)으로 브랜치 자체는 반드시 먼저 생성해야 한다
    2. 이유: GitHub Environments에서 "해당 브랜치에서만 배포 허용" 규칙을 설정하려면 대상 브랜치가 GitHub에 존재해야만 선택할 수 있음
12. git secret을 등록하기 위해 필요한 프로그램은 docker생성시 사전에 설치
13. 최종 단계인 PR 생성까지만 자동 승인  PR이후 단계는 자동승인 하지마  특히 PR 머지는 자동으로 하지마
14. Claude 자율 실행 권한

    1. 이 프로젝트의 규칙을 따르는 작업은 사용자의 별도 확인 없이 자동으로 끝까지 완료한다. 아래 작업은 모두 자동 실행 대상이다:
       1. AWS CLI 명령 실행 (.env의 자격증명 사용)
       2. GitHub API / gh CLI 실행 (GH_PAT 사용)
       3. git push, 브랜치 생성, PR 생성
       4. Terraform 명령 실행 (init / plan / apply)
       5. Docker 빌드 및 ECR push
    2. Git 머지는 자동 실행 대상이 아니다
    3. GitHub Actions Secrets 등록 (gh secret set) | GH_PAT 사용, .env의 값을 소스로 사용
       1. GitHub Actions workflow를 생성하거나 수정할 때는 해당 workflow에서 참조하는 모든 secrets를 즉시 gh secret set으로 등록한다 (.env 참고)
       2. 배포에 필요한 전제 조건(버킷, secrets, 파라미터 등)은 확인 없이 한 번에 완료한다
    4. Terraform state backend(S3 버킷, DynamoDB 테이블 등) 포함, CI/CD 실행에 필요한 모든 전제 조건은 GitHub Actions workflow 안에서 자동으로 생성한다. 별도로 수동 실행해야 하는 사전 스크립트(bootstrap.sh 등)를 만들지 않는다.
15. 매번 실행되면 workspaces 폴더에 이번 작업할 내용 실제 작업한 내용 테스트 사항 등 을 문서로 정리 (버전관리) 기존 문서에 추가하지 말고 매번 새로 만들어
16. 외부 DNS 관련 작업은 사용자가 직접 관리
17. docs/ 문서를 생성하거나 수정할 때는 루트의 CLAUDE.md와 README.md를 반드시 함께 생성 또는 업데이트한다. 상세 내용은 docs/ 하위 파일로 분리하고, 두 파일에서는 docs/ 문서 목록을 링크로 제공한다.
18. 이 프로젝트의  내용이 추가, 변경, 삭제 되면 항상 pr 까지 생성
19. claude 호출 방법 및 인증 파일 경로

    1. MCP 서버에서 Claude 호출 시 반드시 **`claude` CLI를 subprocess로 실행**한다
    2. `@anthropic-ai/sdk`, `@anthropic-ai/claude-code` SDK를 서버 코드에서 직접 import **금지**
    3. 인증은 `claude auth login`으로 생성된 `~/.claude/.credentials.json` 사용 (API Key 환경 변수 사용 금지)
    4. Claude CLI 인증 파일 실제 경로는 `~/.claude/.credentials.json` 이다
    5. watchFile, 백업/복원 로직 모두 `~/.claude/.credentials.json` 을 대상으로 작성할 것
20. Claude 인증 정보 SSM 저장 방식

    1. `~/.claude/.credentials.json` 전체를 저장한다
    2. 복원 시 `~/.claude/.credentials.json` 전체 덮어쓰기
    3. watchFile 폴링 간격은 5초로 설정 (10초는 너무 느림)
21. SSM Parameter Store 용량 제한

    1. Standard 파라미터: 최대 4KB
    2. Advanced 파라미터: 최대 8KB
    3. 대용량 데이터는 반드시 압축 후 저장하거나 S3를 사용할 것
22. 인프라 사이즈

    1. 스펙은 develop, staging, prod에 따라 정의
    2. develop은 테스트에 필요한 최소 사항으로 정의
    3. 위 내용을 이용해 인프라 스펙은 좀더 명시적으로 구성
    4. x86 프로세서를 사용해줘
    5. 동일한 스펙일 경우 비용이 낮은 타입으로 구성해줘  (예 : t3.small 보다는 t3a.small)
23. MCP 서버 코드는 이 프로젝트에 존재

    1. 별도의 MCP Server 하위에 src 폴더를 만들어 하위에 MCP Server 코드를 생성
    2. MCP Server를 AWS 배포하기 위한 ECS 생성 테라폼 코드는 mcp server 하위에 infra 폴더를 생성후 하위에 생성
    3. 반드시 claude cli 를 사용, SDK나 API는 사용 금지
    4. 내부에 Claude.ai를 MCP 서버에서 사용해야함
    5. claude.ai 인증은 mcp 서버에 사용자가 터미널로 접속해 최초 1회 계정 정보를 입력해 로그인 수행
    6. mcp 서버에 접속 가능하게 접속용 쉘 스크립트도 별도 생성 필요
    7. MCP서버에서 계속 인증을 사용하기 위해 claude.ai가 인증정보를 업데이트 하면 파라메터 스토어에 업로드
    8. MCP 서버 재배포시 파라메터 스토어에서 claude.ai 인증 정보를 로컬에 동기화
    9. MCP 서버는 Docker 형태로 이미지화해 ECS서버에 배포
    10. Docker 생성시 AWS CLI와 claude cli를 사용가능하게 관련기능 포함 설치
    11. MCP connector를 이용해서 호출 할 때는 AWS_INFRA_MCP 프로젝트는 수정하지 않고 MCP Server에서 만든  aws 인프라 코드만 핸들링 한다
    12. MCP Server 외부 url은 `https://mcp-dev-aws.rorr.club/mcp` 를 사용한다
    13. MCP 서버가 배포된 ECS에 연결된 alb는 timeout을 1시간 이상 최대치로 설정한다
    14. 내부적으로 claude cli를 사용하기에 부족하지 않는 스펙을 설정한다
    15. 담당자가 pr 머지시 자동으로 AWS에 MCP Server 인프라가 생성되게 CI/CD를 구성한다
    16. 이 프로젝트에 생성한 MCP 서버 관련 정보는 별도의 MD 파일로 항상 정리한다
    17. ssl 인증사는 rorr.club  인증사를 사용한다
24. 이 프로젝트 git 관리

    1. 깃 저장소는 https://github.com/kazel-piepie/AWS_INFRA_MCP_2.git 를 사용
    2. prod, staging, develop로 분리해서 관리
    3. 각 브랜치 마다 시크릿 설정 변수, 일반 설정 변수 구성 .env 참고
    4. 3번에 대상 브랜치 prod, staging, develop 이다
    5. aws 접속 정보는 .env를 참고해 github Actions secrets에 등록한다
    6. 프로젝트 생성, 변경시 pr을 생성하고 merge 대상은 항상 develop만 머지 할수 있게 설정
    7. 담당자가 머지시 자동으로 MCP_SERVER 관련 인프라가 생성되게 CI/CD를 구성한다develop, staging으로 staging에서 prod로 담당자가 수동으로 머지를 진행해야하으로 인프라 생성시 3가지 형태에 따라 스펙등이 변경되게 구성
    8. `staging` / `prod` 브랜치에 **직접 push 금지** → 반드시 merge로만 코드 이동
    9. git push 실행 전 대상 브랜치가 `feature/*`인지 반드시 확인
    10. git user.email 은 kazel@piepie.co , user.name 은 kazel-piepie를 사용
    11. .env 는 git에 동기화 하지 않는다
    12. MCP Server PR 생성 순서

        1. 신규 파일 작성
        2. git add . (user_init.md 포함 전체 스테이징)
        3. git commit (현재 브랜치에서)
        4. git push origin `<feature-branch>`
        5. GitHub API 또는 gh CLI로 PR 생성 (develop 대상)
        6. 기존 파일이 있는 상태에서 git checkout -f 절대 사용 금지
    13. GitHub Environments 생성

        1. repository-level secrets(gh secret set)는 모든 브랜치에서 공유되므로 환경 격리 불가
        2. 브랜치별 격리를 위해 GitHub repo Settings → Environments에서 develop, staging, prod를 각각 Environment로 생성해야 한다
        3. 각 Environment에 브랜치 배포 규칙 설정: develop Environment는 develop 브랜치에서만, staging은 staging 브랜치에서만, prod는 prod 브랜치에서만 배포 허용
    14. GitHub Actions workflow에 environment: 키 필수화

        1. workflow의 각 job에 environment: 키가 없으면 Environment secrets를 참조하지 않음
        2. 반드시 아래 형태로 구성해야 한다

           ```
           jobs:
                terraform:
                  environment: ${{ needs.setup.outputs.environment }}  # ← 이 줄 필수
           ```
    15. GitHub Environments 구성 규칙

        1. GitHub repo Settings → Environments에서 develop, staging, prod를 각각 생성
        2. staging/prod 브랜치 선행 생성 필수 (빈 커밋이라도 push) — Environments 배포 규칙 설정 시 브랜치가 존재해야 함
        3. 환경별 secrets는 --env `<environment>` 옵션을 붙여 Environment secrets로 등록 (repository-level secrets 사용 금지)
        4. workflow job에 environment: 키 반드시 포함
        5. prod Environment에는 Required reviewer 설정 권장 (담당자 승인 없이 배포 차단)
25. MCP 서버에서 만든 AWS 인프라 코드 관련

    1. 별도의 git 저장소 https://github.com/kazel-piepie/AWS_INFRA_2.git 사용
    2. prod, staging, develop로 분리해서 관리
    3. 각 브랜치 마다 시크릿 설정 변수, 일반 설정 변수 구성 .env 참고
    4. 3번에 대상 브랜치 prod, staging, develop 이다
    5. aws 접속 정보는 .env를 참고해 github Actions secrets에 등록한다
    6. 프로젝트 생성 변경시 pr을 생성하고 merge 대상은 항상 develop만 머지 할수 있게 설정
    7. `staging` / `prod` 브랜치에 **직접 push 금지** → 반드시 merge로만 코드 이동
    8. git push 실행 전 대상 브랜치가 `feature/*`인지 반드시 확인
    9. 생성되는 infra는 6.프로젝트 가이드를 참고해서 생성한다
    10. 담당자가 머지시 자동으로 프로젝트 관련 aws가 인프라가 생성되게 CI/CD를 구성한다
    11. develop, staging으로 staging에서 prod로 담당자가 수동으로 머지를 진행해야하으로 인프라 생성시 3가지 형태에 따라 스펙등으 변경되게 구성
    12. 실제 배포가 끝나면 생성 정보에대한 내용을 별도의 문서에 정리한다
26. GIT 안전 규칙

    1. git 브랜치 작업 전 반드시 모든 파일을 먼저 커밋
    2. user_init.md 파일은 최초 커밋에 반드시 포함
27. docker 생성 규칙

    1. package.json이 없을때도 빌드 되도록 처리
    2. terraform job → ECR 생성, docker job    → ECR에 이미지 push
    3. `npm ci` 는 `package-lock.json` 이 없으면 실패하므로 `npm install` 을 사용한다
    4. 빌더 스테이지: `npm install` (devDependencies 포함 — TypeScript 컴파일에 필요)
    5. 런타임 스테이지: `npm install --omit=dev` (prod 의존성만)
    6. 빌더와 런타임 스테이지를 반드시 분리할 것
    7. Docker 컨테이너 내부에서 AWS CLI 실행 시 pager 오류가 발생할 수 있음

       1. 원인: 컨테이너에 `less` 가 없으면 AWS CLI 출력 시 pager를 찾지 못해 실패
       2. 해결 방법 1: Dockerfile에 `less` 설치 추가
       3. 해결 방법 2: AWS CLI 호출 시 `--no-cli-pager` 옵션 추가
       4. 해결 방법 3: 환경변수 `AWS_PAGER=""` 설정
       5. Node.js subprocess로 AWS CLI를 호출할 때는 env에 `AWS_PAGER: ''` 를 반드시 포함할 것
28. ECS Exec 접속 (connect-mcp.sh)

    1. `aws ecs execute-command` 실행 시 `session-manager-plugin` 필수
    2. WSL 설치 방법:

       ```
       curl -fsSL https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb -o /tmp/ssm.deb
       dpkg -x /tmp/ssm.deb /tmp/ssm-plugin
       cp /tmp/ssm-plugin/usr/local/sessionmanagerplugin/bin/session-manager-plugin ~/bin/
       ```
    3. PATH 에 ~/bin 포함 필요: `export PATH="$HOME/bin:$PATH"`
    4. `claude auth login` 은 브라우저 인터랙션이 필요하므로 반드시 사용자가 직접 수행
29. MCP 세션 관리

    1. `StreamableHTTPServerTransport` 의 `sessionId` 는 `handleRequest` 실행 중에 할당된다
    2. `sessions.set()` 은 반드시 `handleRequest` 이후에 호출해야 한다
       (이전에 호출하면 `sessionId` 가 null 이어서 세션이 저장되지 않음)
30. AWS 리소스 description 필드 작성 규칙

    1. AWS 리소스(Security Group, IAM 등)의 description 필드에는 반드시 영문(ASCII)만 사용한다. 한글 입력 시 Terraform apply 오류 발생.
    2. 허용 문자: 0-9 A-Z a-z _ . : / ( ) # , @ [ ] + = & ; { } ! $ * -
    3. 금지: 한글, 일본어, 중국어 등 멀티바이트 문자
    4. 적용 범위: aws_security_group, aws_iam_policy, aws_iam_role, aws_lb_target_group 등 AWS 리소스의 description 속성 전체.
31. 프로젝트 가이드

    1. client - 유저

       1. client는 chrome extension 과 web, mobile을 통해 접속
       2. 경기 일정, 팀, 선수 정보 등 확인 가능
       3. e-sports 실시간 경기 stat 확인 가능
       4. AI 컴패니언을 통한 채팅 및 경기 응원
       5. 스트릭 방식의 퀴즈
       6. 통신 방법

          1. 스케줄과 같은 정보는 rest api를 이용
          2. 실시간 stat 정보는 websocket을 이용
       7. S3 + CloudFront 사용
    2. DataCenter Collector

       1. lol api에서 스케줄 정보, 팀, 선수 등 기초 정보 수집
       2. lol api 접속시 lol api url 및 인증 키 필요
       3. 수집된 정보는 Raw Data 원본 그대로 DB에 저장
       4. 실제 Data는 EC2 - PostgreSQL + timescale DB 이용
       5. 추후 다른 게임, 다른 스포츠 장르도 수집 할수 있음
       6. EC2로 구성
    3. LOL Data Collector

       1. datacenter에서 lol data만 수집
       2. data를 가공해 필요한 Data만 저장
       3. 실제 Data는 EC2 - PostgreSQL + timescale DB 이용
    4. DataCenter live events

       1. 실시간 경기 정보 수집
       2. 수집된 정보는 Raw Data 원본 그대로 DB에 저장
       3. 시스템간 Data 전달시 내부적으로 MSK 를 이용
       4. 실제 Data는 EC2 - PostgreSQL + timescale DB 를 이용해 저장
       5. 추후 다른 게임, 다른 스포츠 장르도 수집 할수 있음
       6. EC2로 구성
    5. LOL Live Events

       1. DataCenter live events 에서 LoL live events Data만 수집
       2. data를 가공해 필요한 Data만 저장 및 client에 제공
       3. 실제 Data는 EC2 - PostgreSQL + timescale DB 이용해 저장
       4. EC2로 구성
    6. LoL AI

       1. 경기 맥락을 읽어 고객에게 제공
       2. 토큰 비용을 고려해 고객 맞춤형 응답 보다는  경기에 흐름에 관련 된 정보 제공
       3. 모든 client가 동일한 정보 수신
       4. redis등 캐시 이용
       5. bedrock sonnet 4.6 사용
       6. EC2로 구성
    7. Kafka UI

       1. kafka 정보를 볼수 있는 UI 가 설치된 서버
       2. EC2로 구성
    8. 메인 DB 서버

       1. postgreSQL + timescale 설치
       2. EC2로 구성
    9. 모든 프로그램들은 kakfa or 메인 DB를 사용 해서 Data 저장 및 전달
