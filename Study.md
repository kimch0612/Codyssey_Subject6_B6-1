# Study Note — B6-1 (AWS 웹 서비스 배포)

과제(Subject.txt, README.md)를 진행하기 전에 알아둬야 할 개념과 용어 정리.

## 이 과제의 학습 목적

- AWS의 구동 방식을 이해하기 위함
- VPC가 뭔지, AWS에서 인터넷 구성은 어떻게 하는지 이해
- 방화벽 구성(Security Group)과 권한(IAM) 구성 방법 이해
- 돈 안 뜯기게 조심하는 법 (비용 관리)

과제를 마친 뒤 스스로 설명할 수 있어야 하는 것:
- VPC, Subnet, Route Table, Internet Gateway의 역할과 트래픽 흐름
- Security Group과 IAM의 역할 차이, 최소 권한 원칙을 왜/어떻게 적용하는지
- 외부 요청이 EC2 웹 서버까지 도달하기 위해 필요한 설정(라우팅/퍼블릭 IP/보안그룹)
- 로그·증상 기반으로 원인을 가설화하고 검증·조치하는 트러블슈팅 과정
- 클라우드 과금이 발생하는 대표 요인과 리소스 정리 순서/이유

## 최종 산출물

| 산출물 | 최소 규격 |
|---|---|
| 아키텍처 다이어그램 | `docs/architecture.(png\|pdf)` 1개 — VPC/Subnet/IGW/EC2/SG와 트래픽 흐름 표현 |
| 외부 접속 증빙 | README.md에 접속 방식(A/B)·URL 기재 + 스크린샷 1장 이상 |
| 트러블슈팅 보고서 | `docs/troubleshooting.(md\|pdf)` — 증상→가설→검증→조치→결과→재발방지 최소 1건 |
| 리소스 정리 체크리스트 | `docs/cleanup-checklist.md` — 종료/삭제 완료 근거 |

## 핵심 제약 조건

- 모든 리소스는 **ap-northeast-2(서울)** 리전에 생성
- 루트 계정 사용 금지, 별도 IAM 사용자/Role로만 콘솔 접근
- SG 인바운드: HTTP(80)는 `0.0.0.0/0` 허용, SSH(22)는 내 IP만 허용
- `0.0.0.0/0`에 대해 전체 포트(0-65535) 허용 규칙 금지
- IAM은 관리자 권한(AdministratorAccess) 대신 EC2/VPC/SG 범위로 제한
- 프리티어 범위 내에서 진행 (t2.micro/t3.micro, EBS 8~10GiB)
- 실습 종료 후 EC2/EBS/Elastic IP/IGW/VPC 등 전부 정리

---

## 용어 정리

실제로 구성하게 될 순서(네트워크 → 서버 → 보안 → 비용)대로 정리.

### 1. 계정 / 리전

| 용어 | 뜻 | 왜 알아야 하나 |
|---|---|---|
| **리전 (Region)** | AWS가 전 세계에 물리적으로 분리해 운영하는 데이터센터 묶음 (예: 서울=ap-northeast-2) | 리전마다 자원이 독립적으로 관리됨. 과제에서 "모든 리소스를 ap-northeast-2에" 라고 명시한 이유는, 리전을 섞으면 관리가 꼬이고 지연시간도 늘어나기 때문 |
| **루트 계정 (Root Account)** | AWS 가입 시 이메일로 만든, 모든 권한을 가진 최상위 계정 | 유출되면 계정 전체가 뚫림. 그래서 평소 작업은 권한이 제한된 IAM 사용자로 하고, 루트는 결제 정보 변경 같은 최소한의 용도로만 남겨둠 |

### 2. 네트워크

| 용어 | 뜻 | 왜 쓰는가 |
|---|---|---|
| **VPC (Virtual Private Cloud)** | AWS 안에 내가 격리해서 쓰는 가상 사설 네트워크. 사설 IP 대역(예: 10.0.0.0/16)을 통째로 할당받아 그 안에서 서브넷·라우팅을 직접 설계 | 다른 AWS 고객과 네트워크가 완전히 분리돼야 보안이 되고, 회사 내부망처럼 내 맘대로 네트워크 구조를 짤 수 있어야 하기 때문 |
| **Subnet (서브넷)** | VPC의 큰 IP 대역을 잘게 쪼갠 부분망. Public/Private으로 구분 | 외부에 노출돼야 하는 자원(웹서버)과 절대 노출되면 안 되는 자원(DB)을 네트워크 단에서부터 분리하기 위함 |
| **Internet Gateway (IGW)** | VPC와 인터넷을 연결하는 관문. VPC당 1개만 붙일 수 있음 | VPC는 원래 인터넷과 단절된 사설망이라, 인터넷과 주고받으려면 이 출입구가 반드시 필요 |
| **Route Table (라우팅 테이블)** | 서브넷의 트래픽이 "어디로 가야 하는지" 정의한 규칙표 | IGW를 VPC에 붙이기만 해선 부족하고, "이 트래픽은 IGW로 보내라"는 경로 규칙이 있어야 실제로 인터넷이 연결됨. **Public Subnet의 정의 자체가 "IGW로 가는 라우트가 있는 서브넷"** |
| **0.0.0.0/0 (CIDR)** | "모든 IPv4 주소"를 뜻하는 표기법 | Route Table에서 `0.0.0.0/0 → IGW`는 "목적지가 뭐든 다 인터넷으로 보내라", Security Group에서 `0.0.0.0/0`은 "전 세계 누구나"를 의미 — 같은 표기가 문맥에 따라 다르게 쓰이니 헷갈리지 않아야 함 |

### 3. 컴퓨트 / 서버

| 용어 | 뜻 | 왜 알아야 하나 |
|---|---|---|
| **EC2 (Elastic Compute Cloud)** | AWS가 빌려주는 가상 서버(인스턴스) | 물리 서버를 사지 않고 필요한 만큼 CPU/메모리를 빌려서 웹서버를 돌릴 공간을 만드는 것 |
| **인스턴스 타입 (t2.micro/t3.micro)** | EC2의 사양(스펙) 등급 | 이 등급들이 프리티어 무료 범위에 해당 — 다른 타입을 고르면 바로 과금 시작 |
| **키페어 (Key Pair)** | SSH 접속용 공개키/개인키 쌍. AWS가 공개키를 EC2에 심어두고, 개인키(.pem)는 내가 다운로드해서 보관 | 비밀번호 대신 키로 로그인 인증을 하는 방식. **개인키는 재발급이 안 되므로** 잃어버리면 해당 인스턴스에 SSH로 못 들어감 |
| **SSH (Secure Shell)** | 원격 서버에 암호화 통신으로 접속하는 프로토콜, 기본 포트 22 | EC2는 GUI가 없어서, 서버에 로그인해 Nginx를 설치·설정하려면 SSH가 필수 |
| **웹 서버 (Nginx)** | HTTP 요청을 받아 응답해주는 소프트웨어 | "웹사이트를 인터넷에 올린다"는 게 결국 EC2 위에서 이 프로그램을 띄워 요청에 응답하게 만드는 것 |
| **Public IP / Elastic IP** | EC2가 외부에서 접근 가능하도록 받는 공인 IP. Public IP는 인스턴스를 껐다 켜면 바뀔 수 있고, Elastic IP는 고정 할당 | 브라우저로 접속하려면 인터넷상에서 유일하게 식별되는 공인 주소가 필요. 참고로 최근 AWS 정책상 **공인 IPv4는 사용 여부와 무관하게 시간당 과금**되니 정리 체크리스트에서 특히 신경 써야 함 |

### 4. 접근 제어

| 용어 | 뜻 | 왜 쓰는가 |
|---|---|---|
| **Security Group (보안 그룹)** | EC2에 붙는 가상 방화벽. 포트·출발지 IP 기준으로 인바운드/아웃바운드를 허용(화이트리스트 방식, 명시 안 하면 전부 차단) | "80은 누구나, 22는 내 IP만" 처럼 필요한 트래픽만 열고 나머진 원천 차단해야 서버가 뚫리지 않기 때문 |
| **IAM (Identity and Access Management)** | "누가 무엇을 할 수 있는가"를 관리하는 AWS 사용자·권한 시스템 | Security Group이 **네트워크 트래픽**을 통제한다면, IAM은 **사람/프로그램의 AWS 조작 권한**을 통제 — 완전히 다른 레이어의 보안 |
| **최소 권한 원칙 (Least Privilege)** | 작업에 꼭 필요한 권한만 부여하는 설계 원칙 | 권한이 클수록 실수·탈취 시 피해 범위가 커짐. 이 과제에서 IAM에게 EC2/VPC/SG 권한만 주고 S3/RDS 등은 안 주는 이유 |
| **AdministratorAccess** | AWS가 제공하는 "전체 서비스 전체 권한" 관리자 정책 | 이 과제에서 "이건 쓰지 말라"고 명시된 항목 — 최소 권한 원칙의 정반대 사례로 등장 |

### 5. 스토리지 / 비용 주의 리소스

| 용어 | 뜻 | 왜 정리 대상인가 |
|---|---|---|
| **EBS (Elastic Block Store)** | EC2에 붙는 가상 하드디스크 | EC2 인스턴스를 지워도 설정에 따라 EBS 볼륨이 남아 계속 과금될 수 있음 |
| **프리 티어 (Free Tier)** | AWS가 일정 사용량까지 무료 제공하는 정책 | 이 범위(t2.micro 등급, 750시간/월 수준)를 넘으면 바로 과금 시작 |
| **NAT Gateway** | Private Subnet 자원이 "나가는" 인터넷 통신만 하도록 해주는 유료 게이트웨이 | 이번 과제엔 안 만들어도 되지만(Public Subnet만 사용), AWS에서 **가장 흔하게 과금 사고 나는 서비스** 중 하나라 경고성으로 언급됨 |
| **ELB/ALB** | 트래픽을 여러 서버로 분산해주는 로드밸런서 | 서버 1대짜리 이 과제엔 불필요 — 혹시 실습 중 만들었다면 정리 대상 |
| **RDS** | AWS의 관리형 데이터베이스 서비스 | 이번 과제는 DB가 없으므로 IAM 권한에도, 리소스에도 포함되면 안 됨 |
| **Billing Dashboard** | AWS 콘솔의 결제/과금 확인 화면 | 리소스를 다 지운 뒤 "진짜 과금 항목이 안 남았는지" 최종 확인하는 곳 |

### 6. 검증 / 트러블슈팅

| 용어 | 뜻 | 왜 쓰는가 |
|---|---|---|
| **Health Check (헬스 체크)** | `/health` 같은 엔드포인트에 요청을 보내 정상 응답(200)을 확인하는 것 | 실제 서비스에서 로드밸런서·모니터링이 서버 생존 여부를 자동 판단할 때 쓰는 관례적 엔드포인트 |
| **VPC Flow Log** | VPC를 오가는 트래픽 정보(출발지/목적지/허용·차단 여부)를 기록하는 로그 | "SSH가 안 될 때 SG 문제인지 라우팅 문제인지"를 감으로 때려맞추지 않고 로그 근거로 진단하기 위함 (트러블슈팅 보고서의 "검증" 단계에 활용) |

### 7. 보너스 과제 관련

| 용어 | 뜻 | 왜 쓰는가 |
|---|---|---|
| **HTTPS / Let's Encrypt** | HTTP에 TLS 암호화를 더한 프로토콜 / 무료 SSL 인증서 발급 기관 | 평문 HTTP는 중간에서 도청·변조가 가능해서, 실서비스라면 암호화가 사실상 필수 |
| **Docker / 컨테이너** | 앱과 실행 환경을 하나의 격리된 이미지로 패키징해 어디서든 동일하게 실행하는 기술 | EC2에 Nginx를 직접 설치하는 대신 컨테이너로 띄우면 환경 재현성과 배포 편의성이 올라감 |

---

## IAM 심화 학습

### IAM 이름 풀이

**I**dentity **A**nd **A**ccess **M**anagement — "신원(누구인지)"과 "접근 권한(뭘 할 수 있는지)"을 분리해서 관리하는 시스템. 신원을 나타내는 개체(User/Role)와 권한 내용을 정의하는 문서(Policy)가 따로 있고, 이 둘을 연결(attach)해야 비로소 뭔가를 할 수 있게 됨.

### 핵심 구성요소 4가지

```
[신원 (Identity)]                [권한 (Permission)]

  IAM User    ─┐
               ├─ Policy 연결(attach) ──▶  AWS 리소스 접근 허용/거부
  IAM Role    ─┘

  IAM Group (User들을 묶은 것) ── Policy 연결 ──▶ 그룹에 속한 User 전원에게 일괄 적용
```

- **User**: 특정 사람/프로그램을 나타내는 고정 신원. 콘솔 로그인 비밀번호 같은 장기 자격증명을 가짐. 사람이 콘솔에 직접 로그인해서 작업할 때 적합 (이번 과제가 이 케이스).
- **Group**: User를 묶어 정책을 일괄 적용하는 편의 기능. 이번 과제는 사용자 1명이라 필수는 아님.
- **Role**: 고정 자격증명이 없고, 필요할 때 임시로 자격증명을 위임받아 쓰는 신원. 주로 AWS 서비스끼리(예: EC2 → S3) 접근할 때 사용.
- **Policy**: "무엇을 할 수 있는가"를 적은 JSON 문서. User/Group/Role에 연결해야 효력이 생김.

**주의**: "IAM User를 만든다"는 게 **AWS 계정을 새로 만드는 게 아니라**, 하나의 AWS 계정(결제 단위) 안에 로그인 가능한 하위 신원을 추가하는 것. AWS 계정과 IAM User는 서로 다른 레벨의 개념.

### Policy의 구조

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": "*",
      "Condition": { }
    }
  ]
}
```

- **Effect**: `Allow` 또는 `Deny`
- **Action**: 허용/거부할 API 호출 (`서비스:동작` 형태)
- **Resource**: 적용 대상 (특정 리소스 ARN 또는 전체 `*`)
- **Condition**: (선택) 특정 조건에서만 적용

VPC/Subnet 등을 "새로 만드는" 액션은 AWS 정책상 리소스 단위로 제한이 안 돼서 `Resource: "*"`를 쓸 수밖에 없음. 그래서 이번 과제의 최소 권한은 **Resource가 아니라 Action 목록 자체를 좁히는 방식**으로 구현.

### Policy 종류

| 종류 | 설명 | 특징 |
|---|---|---|
| AWS Managed Policy | AWS가 미리 만든 정책 (예: `AmazonEC2FullAccess`) | 빠르지만 필요 이상으로 넓을 수 있음 |
| Customer Managed Policy | 직접 JSON으로 작성 | 정확히 필요한 만큼만, 재사용 가능 |
| Inline Policy | 특정 User/Role 하나에만 직접 박아넣음 | 재사용 불가, 개체 삭제되면 같이 사라짐 |

### 로그인 방식: 루트 vs IAM User

| | 루트 계정 | IAM User |
|---|---|---|
| 식별 정보 | 가입 시 이메일 주소 | AWS 계정 ID(또는 별칭) + 사용자 이름 |
| 로그인 URL | `signin.aws.amazon.com` (루트 사용자 선택) | `https://<계정ID 또는 별칭>.signin.aws.amazon.com/console` |
| 평소 사용 | 결제 정보 변경 등 최소한의 용도로만 | 일상적인 콘솔 작업 전부 |

계정 별칭(Account Alias)을 설정해두면 IAM User 로그인 URL이 숫자 대신 원하는 이름으로 깔끔해짐.

---

### 이번 과제용 최소 권한 정책 설계

#### 단계별 권한 매핑

| 카테고리 | 필요한 Action | 실제로 하는 일 | 어느 단계 |
|---|---|---|---|
| 조회(읽기) | `ec2:Describe*` | VPC/Subnet/SG/인스턴스/AMI 목록 조회 등 콘솔 화면 렌더링에 필요한 모든 읽기 호출 | 전 단계 공통 |
| 네트워크 골격 | `CreateVpc`/`DeleteVpc` | VPC 생성/삭제 | 2단계, 8단계 |
| | `CreateSubnet`/`DeleteSubnet` | 서브넷 생성/삭제 | 2단계, 8단계 |
| | `CreateInternetGateway`/`DeleteInternetGateway` | IGW 객체 생성/삭제 | 2단계, 8단계 |
| | `AttachInternetGateway`/`DetachInternetGateway` | IGW를 VPC에 붙이기/떼기 | 2단계, 8단계 |
| | `CreateRouteTable`/`DeleteRouteTable` | 라우팅 테이블 생성/삭제 | 2단계, 8단계 |
| | `CreateRoute`/`DeleteRoute` | `0.0.0.0/0 → IGW` 경로 추가/삭제 | 2단계, 8단계 |
| | `AssociateRouteTable`/`DisassociateRouteTable` | 라우팅 테이블을 서브넷에 연결/해제 (Subnet이 "Public"이 되는 순간) | 2단계, 8단계 |
| | `ModifySubnetAttribute` | 서브넷 속성 변경 (예: 퍼블릭 IPv4 자동 할당 켜기) | 2단계 |
| 보안 그룹 | `CreateSecurityGroup`/`DeleteSecurityGroup` | SG 생성/삭제 | 3단계, 8단계 |
| | `AuthorizeSecurityGroupIngress`/`RevokeSecurityGroupIngress` | 인바운드 허용 규칙(80, 22) 추가/제거 | 3단계 |
| 인스턴스/키/볼륨 | `RunInstances`/`TerminateInstances` | EC2 생성/종료 | 4단계, 8단계 |
| | `CreateKeyPair`/`DeleteKeyPair` | SSH 키페어 생성/삭제 | 4단계 |
| | `DeleteVolume` | 종료 후 남을 수 있는 EBS 볼륨 정리 | 8단계 |
| 태그 | `CreateTags` | 리소스에 Name 태그 붙이기 | 전 단계 |

(Elastic IP를 쓴다면 `AllocateAddress`/`ReleaseAddress`/`AssociateAddress`/`DisassociateAddress` 추가 — 선택 사항)

#### Action 이름의 동사 패턴

| 동사 쌍 | 의미 | 예시 |
|---|---|---|
| `Create`/`Delete` | 리소스 생성/삭제 (기본 생명주기) | `CreateVpc` |
| `Attach`/`Detach` | 독립된 두 리소스를 붙이고 뗌 | `AttachInternetGateway` |
| `Associate`/`Disassociate` | 매핑 관계를 맺고 끊음 | `AssociateRouteTable` |
| `Authorize`/`Revoke` | 허락하고 취소함 (SG 규칙 전용) | `AuthorizeSecurityGroupIngress` |
| `Allocate`/`Release` | 풀(pool)에서 빌리고 반납함 | `AllocateAddress` |
| `Run`/`Terminate` | 실행하고 완전히 끝냄 (인스턴스 전용) | `RunInstances` |
| `Modify` | 생성/삭제가 아니라 이미 있는 리소스의 속성·설정만 바꿈 | `ModifySubnetAttribute` |
| `Describe` | 조회만, 짝이 없음 (읽기 전용) | `DescribeVpcs` |

#### 최종 커스텀 정책

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyDescribe",
      "Effect": "Allow",
      "Action": "ec2:Describe*",
      "Resource": "*"
    },
    {
      "Sid": "NetworkLifecycle",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateVpc", "ec2:DeleteVpc",
        "ec2:CreateSubnet", "ec2:DeleteSubnet",
        "ec2:CreateInternetGateway", "ec2:DeleteInternetGateway",
        "ec2:AttachInternetGateway", "ec2:DetachInternetGateway",
        "ec2:CreateRouteTable", "ec2:DeleteRouteTable",
        "ec2:CreateRoute", "ec2:DeleteRoute",
        "ec2:AssociateRouteTable", "ec2:DisassociateRouteTable",
        "ec2:ModifySubnetAttribute"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SecurityGroupLifecycle",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSecurityGroup", "ec2:DeleteSecurityGroup",
        "ec2:AuthorizeSecurityGroupIngress", "ec2:RevokeSecurityGroupIngress"
      ],
      "Resource": "*"
    },
    {
      "Sid": "InstanceKeyAndVolumeLifecycle",
      "Effect": "Allow",
      "Action": [
        "ec2:RunInstances", "ec2:TerminateInstances",
        "ec2:CreateKeyPair", "ec2:DeleteKeyPair",
        "ec2:DeleteVolume"
      ],
      "Resource": "*"
    },
    {
      "Sid": "Tagging",
      "Effect": "Allow",
      "Action": "ec2:CreateTags",
      "Resource": "*"
    }
  ]
}
```

#### (심화, 선택) 인스턴스 타입까지 IAM으로 강제하기

`Condition`으로 `t2.micro`/`t3.micro`가 아니면 아예 실행 자체를 막을 수 있음 — 사람이 실수로 큰 인스턴스를 켜는 것을 IAM 레벨에서 원천 차단:

```json
{
  "Sid": "LaunchFreeTierOnly",
  "Effect": "Allow",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:ap-northeast-2:*:instance/*",
  "Condition": {
    "StringEquals": { "ec2:InstanceType": ["t2.micro", "t3.micro"] }
  }
},
{
  "Sid": "LaunchRequiredSupportingResources",
  "Effect": "Allow",
  "Action": "ec2:RunInstances",
  "Resource": [
    "arn:aws:ec2:ap-northeast-2:*:subnet/*",
    "arn:aws:ec2:ap-northeast-2:*:network-interface/*",
    "arn:aws:ec2:ap-northeast-2:*:security-group/*",
    "arn:aws:ec2:ap-northeast-2::image/*",
    "arn:aws:ec2:ap-northeast-2:*:key-pair/*",
    "arn:aws:ec2:ap-northeast-2:*:volume/*"
  ]
}
```

`RunInstances`는 한 번에 여러 리소스(인스턴스/서브넷/이미지/SG/키페어/볼륨)를 동시에 건드리기 때문에, 조건은 `instance` 리소스에만 걸고 나머지는 별도 Statement로 허용해야 전체가 작동함. 과제 필수 요건은 아니고, 최소 권한을 얼마나 깊게 적용할 수 있는지 보여주는 예시.

### 생각해볼 질문

- 왜 Role이 아니라 User가 이번 과제에 더 맞는 선택일까?
- `Resource: "*"`인데도 이걸 "최소 권한"이라고 부를 수 있는 이유는?
- 이 IAM 사용자의 액세스 키가 깃허브에 실수로 올라갔다면, 공격자가 최대로 할 수 있는 피해는 뭘까?

---

## 네트워크 심화 학습

2단계(VPC 네트워크 구성)를 실제로 진행하면서 짚었던 개념 정정·보강 내용.

### VPC는 컴퓨터가 아니라 네트워크

VPC(Virtual Private Cloud)는 "가상 컴퓨터"가 아니라 **가상 네트워크**다. 컴퓨터(가상 서버) 역할은 EC2가 맡고, VPC는 그 EC2가 놓이는 네트워크 공간 자체를 말한다. 비유: VPC = 건물 전체(네트워크), EC2 = 그 건물 안에 놓인 컴퓨터.

### Public Subnet은 사실 두 가지 독립적인 조건

"Public Subnet"이라는 이름 때문에 서브넷 자체가 특별한 속성을 가진 것처럼 느껴지지만, 실제로는 **서로 독립적인 두 설정**이 겹쳐서 만들어내는 결과다:

1. **라우팅**: 라우팅 테이블에 `0.0.0.0/0 → IGW` 경로가 있는가 (이게 진짜 "Public"의 정의)
2. **공개 IP 자동 할당**: 서브넷의 별도 설정(`ec2:ModifySubnetAttribute`로 제어)으로, 인스턴스가 뜰 때 공인 IP를 자동으로 받을지 여부

라우팅은 있는데 자동 할당이 꺼진 서브넷도 만들 수 있다 — 이 경우 인스턴스는 사설 IP만 가지고 태어난다.

### Internet Gateway는 "노출 장치"가 아니라 "번역기"

"IGW가 사설 IP를 외부로 노출시킨다"는 표현은 틀렸다. **사설 IP는 절대 외부에 직접 노출되지 않는다.** IGW가 실제로 하는 일은 NAT(주소 변환)다:
- 나가는 트래픽: 사설 IP → 공인 IP로 변환
- 들어오는 트래픽: 공인 IP → 사설 IP로 변환

외부에서 보이는 건 항상 공인 IP뿐이다.

### Route Table은 포트를 안 본다

라우팅 테이블은 목적지 IP(CIDR 대역)만 보고 "어느 출구로 내보낼지"를 정한다. **포트 단위로 걸러내는 건 Route Table이 아니라 Security Group의 역할**이다 — 완전히 다른 레이어(L3 라우팅 vs L4 접근 제어)를 담당한다.

그래서 `0.0.0.0/0 → IGW`는 "모든 포트를 IGW로"가 아니라 "목적지 IP가 우리 VPC 대역 밖이면 전부 IGW로 내보내라"는 뜻이다. VPC 안에는 자동으로 `우리 VPC 대역 → local`이라는 라우트가 이미 깔려있어서, 내부 통신은 이 규칙이 먼저 처리하고 `0.0.0.0/0`은 진짜 인터넷으로 나가는 트래픽만 담당한다.

### VPC-Subnet CIDR 관계

Subnet의 CIDR은 VPC CIDR의 **부분집합**이어야 한다(AWS가 강제). VPC라는 큰 주소 풀에서 서브넷마다 겹치지 않는 일부를 떼어가는 구조:

```
VPC: 10.0.0.0/16   (65,536개 주소)
├── Public Subnet:  10.0.1.0/24   (256개)   ← ap-northeast-2a (실제 사용)
├── (나중에 추가 가능) 10.0.2.0/24         ← ap-northeast-2a
└── (나중에 추가 가능) 10.0.11.0/24        ← ap-northeast-2b
```

서브넷 하나는 정확히 하나의 가용 영역(AZ)에 속하므로, 여러 AZ에 걸치려면 AZ 개수만큼 서브넷을 따로 만들어야 한다.

### 테넌시(Tenancy)

VPC 생성 시 나오는 옵션으로, EC2가 **하드웨어를 다른 AWS 고객과 공유할지** 결정한다.
- **기본값(Default)**: 공유 하드웨어 — 표준 선택, 이번 과제에서 사용
- **전용(Dedicated)**: 물리 서버 독점, 컴플라이언스 목적, 추가 비용 발생 → 이번 과제엔 불필요

### NAT 심화: IGW의 NAT vs NAT Gateway

AWS는 사설 IP ↔ 공인 IP 변환(NAT)을 두 가지 다른 방식으로 처리한다.

| | IGW의 NAT | NAT Gateway |
|---|---|---|
| 대상 | Public Subnet (공인 IP 있는 인스턴스) | Private Subnet (공인 IP 없는 인스턴스) |
| 방향 | 양방향 (외부에서 먼저 접속 가능) | 나가는 것만 (외부에서 먼저 접속 불가) |
| 매핑 | 1:1 | 여러 개 → 1개로 공유 |
| 비용 | 무료 (IGW에 포함) | 유료 (시간당 + 데이터 처리량당) |

지금 만든 EC2는 Public Subnet에서 자기 몫의 공인 IP를 온전히 혼자 받으므로(1:1) IGW의 기본 NAT만으로 충분하고, NAT Gateway는 필요 없다.

**NAT Gateway의 동작 원리 (SNAT + 커넥션 트래킹)**: Private Subnet 인스턴스가 나가는 요청을 보내면 → NAT Gateway가 `사설IP:포트 ↔ NAT Gateway 공인IP:포트` 매핑을 연결 추적 테이블에 기록 → 출발지를 자기 공인 IP로 바꿔서(SNAT) 내보냄 → 응답이 오면 테이블을 조회해서 원래 사설 IP로 되돌려줌. 이 테이블은 **나가는 요청이 먼저 있을 때만 생성**되므로, 외부에서 먼저 연결을 시도하면 매칭 항목이 없어 그냥 버려진다 — "나가는 문이지 들어오는 문이 아니다"의 정확한 이유.

**Security Group의 Stateful 특성과 같은 메커니즘**: SG도 나가는 요청을 허용했으면 그 응답은 별도 인바운드 규칙 없이 자동으로 통과시키는데, 이것도 같은 커넥션 트래킹 원리다. 적용 계층(주소 변환 vs 방화벽 필터링)만 다를 뿐.

### (참고) Content-Type과 확장자

웹서버는 파일을 서빙할 때 **확장자를 보고** `Content-Type` 헤더를 결정한다. 확장자가 없으면 기본값(`application/octet-stream`, 범용 바이너리)으로 응답하고, 브라우저는 화면에 못 띄우는 파일로 판단해 자동 다운로드시킨다. `/health` 파일에서 실제로 겪은 문제이며 해결 과정은 [docs/troubleshooting.md](docs/troubleshooting.md) 사례 2에 기록됨.

---

## 진행 계획

Subject.txt의 기능 요구사항을 학습 순서에 맞게 재배열한 단계별 계획. "어떻게 클릭하는지"는 일부러 안 적었음 — 콘솔에서 직접 찾아보면서 익히는 게 목적.

### 0단계 — 사전 준비 ✅ 완료
계정 생성, ap-northeast-2 리전 설정, $100 크레딧 등록.

### 1단계 — IAM 최소 권한 사용자 만들기
- **목표**: 앞으로 모든 작업을 루트 계정이 아닌 별도 IAM 사용자로 하기 위한 준비
- **학습 목표**: IAM 사용자/정책의 관계, Managed Policy(예: AmazonEC2FullAccess) vs 직접 작성하는 Custom Policy(JSON)의 차이, "적당한 크기의 최소 권한"을 정하는 감각
- **완료 조건**: 이 IAM 사용자로 로그인해서 EC2/VPC는 다루어지고, S3 같은 무관한 서비스는 막혀 있는지 확인
- **생각해볼 질문**: 이 IAM 계정이 탈취당하면 공격자가 뭘 할 수 있고 뭘 못 하는가?

> 이후 모든 단계는 여기서 만든 IAM 사용자로 로그인해서 진행 (루트 계정은 다시 안 씀)

### 2단계 — VPC 네트워크 골격 구성
- **목표**: VPC, Public Subnet, Internet Gateway, Route Table을 엮어서 "인터넷과 통하는 사설망" 완성
- **학습 목표**: CIDR 블록 설계(예: VPC `10.0.0.0/16`, Subnet `10.0.1.0/24`), IGW를 "만드는 것"과 "VPC에 연결하는 것"이 별개 작업이라는 점, 가용 영역(AZ) 개념
- **완료 조건**: Route Table에 `0.0.0.0/0 → IGW` 경로가 존재하고 Public Subnet에 연결(Associate)되어 있음
- **생각해볼 질문**: IGW만 만들고 Route Table에 경로를 안 넣으면 무슨 일이 벌어지는가?

### 3단계 — Security Group 설계
- **목표**: EC2에 붙일 방화벽 규칙 정의
- **학습 목표**: 인바운드/아웃바운드의 방향성, SG가 Stateful이라 응답 트래픽은 별도 아웃바운드 규칙 없이 자동 허용된다는 점, 내 공인 IP를 확인해서 규칙에 반영하는 법
- **완료 조건**: 인바운드에 80(`0.0.0.0/0`)과 22(내 IP만) 두 규칙만 존재, 전체 포트 허용 규칙 없음
- **생각해볼 질문**: 카페 와이파이 등으로 내 IP가 바뀌면 무슨 문제가 생기고 어떻게 대응해야 하는가?

### 4단계 — EC2 생성 + 웹 서버 배포
- **목표**: Public Subnet에 EC2를 띄우고 Nginx로 응답하게 만들기
- **학습 목표**: 키페어 발급/보관 원칙, EC2 생성 시 VPC/Subnet/SG가 어떻게 연결되는지, SSH 기반 원격 서버 운영 기초
- **완료 조건**: 인스턴스 내부에서 `curl http://localhost` → 200, `curl https://example.com` (아웃바운드) → 성공, `/health` 엔드포인트 준비
- **생각해볼 질문**: 아웃바운드(나가는 통신)와 인바운드(들어오는 통신)는 왜 따로 통제되는가?

**아웃바운드 확인 완료 (2026-08-20)**
```
ubuntu@Codyssey:/var/www/html$ curl -i https://example.com
HTTP/2 200
date: Thu, 20 Aug 2026 07:01:30 GMT
content-type: text/html
server: cloudflare
```
Public Subnet → Route Table(`0.0.0.0/0 → IGW`) → IGW 경로가 실제로 인터넷 아웃바운드까지 정상 작동함을 확인. 이걸로 4단계, 2단계의 "인터넷으로 아웃바운드 통신 가능" 요구사항까지 전부 충족됨.

### 5단계 — 외부 접속 검증 + 증빙 수집
- **목표**: 로컬 PC 등 진짜 외부에서 접속이 되는지 증명
- **학습 목표**: IGW → Route Table → SG → EC2, 이 체인 중 하나라도 빠지면 실패한다는 걸 몸으로 확인
- **완료 조건**: 브라우저 접속(A) 또는 `/health` 호출(B) 중 택1로 정상 응답 확인, 스크린샷 확보, README.md에 방식·URL 기재

### 6단계 — 아키텍처 다이어그램 작성
- **목표**: 지금까지 만든 구조를 그림 1장으로 표현 (`docs/architecture.png`)
- **학습 목표**: 머릿속 구조를 그림으로 옮기면서 빠뜨린 개념이 없는지 스스로 점검 — 일종의 "설명 가능성 테스트"
- **생각해볼 질문**: 이 그림만 보고 모르는 사람이 트래픽 흐름을 이해할 수 있는가?

### 7단계 — 트러블슈팅 최소 1건 기록
- **목표**: 문제 상황을 증상→가설→검증→조치→결과→재발방지 형식으로 정리
- **학습 목표**: 로그/에러 메시지를 근거로 원인을 좁혀가는 디버깅 사고방식
- **할 일**: 실습 중 실제로 겪은 문제(SSH 안 됨, 80 안 열림 등)를 기록. 만약 한 번에 다 잘 됐다면 일부러 SG에서 80 포트를 잠깐 막아보고 "왜 안 되는지"를 재현해보는 것도 좋은 학습 방법
- **완료 조건**: `docs/troubleshooting.md` 최소 1건

### 8단계 — 리소스 정리 + 비용 확인 ✅ 완료 (2026-08-24)
- **목표**: 과금 위험 리소스 전부 제거
- **학습 목표**: 리소스 간 삭제 순서/의존관계 (예: IGW는 VPC에서 detach 후 삭제 가능, EC2를 먼저 지워야 SG/Subnet/VPC 삭제 가능해짐)
- **완료 조건**: `docs/cleanup-checklist.md` 작성 + Billing Dashboard에서 과금 항목 없음 확인
- **생각해볼 질문**: 왜 EC2를 가장 먼저 지워야 나머지 리소스들을 지울 수 있는가?

### 보너스 (선택) — HTTPS 또는 Docker
- HTTPS: 서브도메인 연결 + Let's Encrypt 인증서 발급
- Docker: EC2에 Docker 설치 후 Nginx를 컨테이너로 실행, `docker ps` + 외부 접속 스크린샷 2장
