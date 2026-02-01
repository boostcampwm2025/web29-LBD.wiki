# CloudCraft API 명세서
> CloudCraft 백엔드 API 명세서입니다. 모든 API는 `/api` prefix가 붙습니다.

**Base URL**: `http://localhost:3001/api` (개발 환경)


## 목차

- [Problems API](#problems-api)
  - [문제 목록 조회](#문제-목록-조회)
  - [문제 상세 조회](#문제-상세-조회)
  - [문제 답안 제출](#문제-답안-제출)
- [Cookbooks API](#cookbooks-api)
  - [Cookbook 상세 조회](#cookbook-상세-조회)
- [공통 응답](#공통-응답)
- [에러 코드](#에러-코드)

---

## Problems API

### 문제 목록 조회

문제 유형별로 문제 목록을 조회합니다.

#### Endpoint

```
GET /api/problems
```

#### Query Parameters

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| type | string | Yes | 문제 유형 (`unit` 또는 `cookbook`) |

#### Request Example

```bash
GET /api/problems?type=unit
```

#### Response

**Status Code**: `200 OK`

**Unit 문제 목록**
```json
[
  {
    "id": 1,
    "title": "EC2 인스턴스 생성하기",
    "description": "기본 EC2 인스턴스를 생성하는 문제입니다.",
    "tags": ["EC2", "Compute"]
  },
  {
    "id": 2,
    "title": "S3 버킷 생성하기",
    "description": "S3 버킷을 생성하고 설정하는 문제입니다.",
    "tags": ["S3", "Storage"]
  }
]
```

**Cookbook 문제 목록**
```json
[
  {
    "id": 1,
    "title": "S3 + CloudFront 정적 웹사이트",
    "description": "S3와 CloudFront를 연동하여 정적 웹사이트를 배포합니다.",
    "tags": ["S3", "CloudFront", "CDN"],
    "problems": [
      {
        "id": 10,
        "title": "S3 버킷 생성",
        "description": "정적 웹사이트 호스팅용 S3 버킷 생성"
      },
      {
        "id": 11,
        "title": "CloudFront 배포",
        "description": "S3를 Origin으로 하는 CloudFront 배포 생성"
      }
    ]
  }
]
```

---

### 문제 상세 조회

특정 문제의 상세 정보를 조회합니다.

#### Endpoint

```
GET /api/problems/:problemId
```

#### Path Parameters

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| problemId | number | 문제 ID |

#### Request Example

```bash
GET /api/problems/1
```

#### Response

**Status Code**: `200 OK`

```json
{
  "id": 1,
  "problemType": "unit",
  "title": "EC2 인스턴스 생성하기",
  "description": "기본 EC2 인스턴스를 생성하는 문제입니다.",
  "descDetail": "## 목표\n\n기본 VPC에서 EC2 인스턴스를 생성하고 구성합니다.\n\n## 요구사항\n\n1. t2.micro 인스턴스 타입 사용\n2. Amazon Linux 2 AMI 사용\n3. 퍼블릭 IP 자동 할당",
  "requiredFields": [
    {
      "serviceType": "ec2",
      "fields": ["instanceType", "ami", "publicIp"]
    }
  ],
  "fixedOptions": {
    "region": "us-east-1"
  },
  "tags": ["EC2", "Compute", "Beginner"]
}
```

---

### 문제 답안 제출

문제에 대한 답안을 제출하고 검증 결과를 받습니다.

#### Endpoint

```
POST /api/problems/:problemId/submit
```

#### Path Parameters

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| problemId | number | 문제 ID |

#### Request Body

```json
{
  "submitConfig": {
    "vpc": [
      {
        "name": "my-vpc",
        "cidrBlock": "10.0.0.0/16",
        "enableDnsHostnames": true,
        "enableDnsSupport": true
      }
    ],
    "ec2": [
      {
        "name": "my-instance",
        "instanceType": "t2.micro",
        "ami": "ami-0c55b159cbfafe1f0",
        "vpcId": "vpc-xxx",
        "subnetId": "subnet-xxx",
        "publicIp": true
      }
    ],
    "subnet": [
      {
        "name": "public-subnet",
        "vpcId": "vpc-xxx",
        "cidrBlock": "10.0.1.0/24",
        "availabilityZone": "us-east-1a"
      }
    ],
    "routeTable": [
      {
        "name": "public-rt",
        "vpcId": "vpc-xxx",
        "routes": [
          {
            "destinationCidrBlock": "0.0.0.0/0",
            "gatewayId": "igw-xxx"
          }
        ]
      }
    ],
    "securityGroups": [
      {
        "name": "web-sg",
        "vpcId": "vpc-xxx",
        "description": "Security group for web server",
        "inboundRules": [
          {
            "protocol": "tcp",
            "port": 80,
            "source": "0.0.0.0/0"
          }
        ]
      }
    ],
    "s3": [
      {
        "name": "my-static-website",
        "region": "us-east-1",
        "versioning": false,
        "publicAccess": true
      }
    ],
    "cloudFront": [
      {
        "name": "my-distribution",
        "originDomainName": "my-static-website.s3.amazonaws.com",
        "enabled": true,
        "priceClass": "PriceClass_All"
      }
    ],
    "internetGateway": [
      {
        "name": "my-igw",
        "vpcId": "vpc-xxx"
      }
    ],
    "natGateway": [
      {
        "name": "my-nat",
        "subnetId": "subnet-xxx",
        "allocationId": "eipalloc-xxx"
      }
    ],
    "nacl": [
      {
        "name": "my-nacl",
        "vpcId": "vpc-xxx",
        "inboundRules": [
          {
            "ruleNumber": 100,
            "protocol": "tcp",
            "portRange": "80",
            "cidrBlock": "0.0.0.0/0",
            "action": "allow"
          }
        ],
        "outboundRules": [
          {
            "ruleNumber": 100,
            "protocol": "tcp",
            "portRange": "80",
            "cidrBlock": "0.0.0.0/0",
            "action": "allow"
          }
        ]
      }
    ]
  },
  "networkTask": {
    "source": "ec2-instance-1",
    "destination": "s3-bucket-1",
    "protocol": "https"
  }
}
```

#### Request Body Schema

| 필드 | 타입 | 필수 | 설명 |
|-----|------|------|------|
| submitConfig | object | Yes | 서비스 설정 객체 |
| submitConfig.vpc | array | No | VPC 설정 배열 |
| submitConfig.ec2 | array | No | EC2 설정 배열 |
| submitConfig.subnet | array | No | Subnet 설정 배열 |
| submitConfig.routeTable | array | No | Route Table 설정 배열 |
| submitConfig.securityGroups | array | No | Security Group 설정 배열 |
| submitConfig.s3 | array | No | S3 설정 배열 |
| submitConfig.cloudFront | array | No | CloudFront 설정 배열 |
| submitConfig.internetGateway | array | No | Internet Gateway 설정 배열 |
| submitConfig.natGateway | array | No | NAT Gateway 설정 배열 |
| submitConfig.nacl | array | No | Network ACL 설정 배열 |
| networkTask | object | No | 네트워크 작업 검증용 (그래프 검증시 사용) |

#### Response

**Status Code**: `200 OK`

**성공 케이스**
```json
{
  "result": "PASS",
  "feedback": []
}
```

**실패 케이스**
```json
{
  "result": "FAIL",
  "feedback": [
    {
      "serviceType": "ec2",
      "service": "my-instance",
      "field": "instanceType",
      "code": "EC2_WRONG_INSTANCE_TYPE",
      "message": "제출한 ec2 설정에 올바르지 않은 값이 있습니다."
    },
  ]
}
```

#### Feedback Response Schema

| 필드 | 타입 | 설명 |
|-----|------|------|
| result | string | `PASS` 또는 `FAIL` |
| feedback | array | 피드백 배열 (실패시에만) |
| feedback[].serviceType | string | 서비스 타입 (vpc, ec2, s3 등) |
| feedback[].service | string | 서비스 이름 (선택사항) |
| feedback[].field | string | 잘못된 필드명 (선택사항) |
| feedback[].code | string | 에러 코드 |
| feedback[].message | string | 피드백 메시지 |

#### Feedback Error Codes

**기본 피드백 타입**

| 코드 | 설명 | 예시 |
|-----|------|------|
| SERVICE_MISSING | 필수 서비스가 누락됨 | 제출한 EC2 설정에 누락된 서비스가 있습니다 |
| FIELD_MISSING | 필수 필드가 누락됨 | 제출한 VPC 설정에 누락된 필드가 있습니다 |
| UNNECESSARY | 불필요한 필드가 포함됨 | 제출한 S3 설정에 불필요한 필드가 있습니다 |
| INCORRECT | 올바르지 않은 값 | 제출한 EC2 설정에 올바르지 않은 값이 있습니다 |
| INVALID | 유효하지 않은 값 | 제출한 VPC 설정에 유효하지 않은 값이 있습니다 |

**네트워크 검증 시나리오**

| 코드 | 설명 |
|-----|------|
| IGW_NOT_ATTACHED | Internet Gateway가 VPC에 연결되지 않음 |
| ROUTES_TO_IGW_MISSING | Route Table에 IGW로 향하는 라우트 누락 |
| SUBNET_RT_ASSOCIATION_MISSING | Subnet과 Route Table 연결 누락 |
| PRIVATE_SUBNET_HAS_IGW_ROUTE | Private Subnet이 IGW 라우트를 가지고 있음 |
| NAT_GW_MISSING_IN_ROUTE | NAT Gateway로 향하는 라우트 누락 |
| NAT_GW_IN_WRONG_SUBNET | NAT Gateway가 잘못된 Subnet에 위치 |
| NACL_DENY_TRAFFIC | Network ACL이 트래픽을 차단함 |

**EC2 검증 시나리오**

| 코드 | 설명 |
|-----|------|
| EC2_WRONG_INSTANCE_TYPE | 인스턴스 타입이 요구사항과 다름 |
| EC2_WRONG_OS_TYPE | OS/AMI 타입이 요구사항과 다름 |
| EC2_KEY_PAIR_MISSING | Key Pair가 누락됨 |
| EC2_WRONG_KEY_NAME | 잘못된 Key Pair 이름 |
| EC2_VPC_MISSING | VPC 설정 누락 |
| EC2_WRONG_VPC | 잘못된 VPC 선택 |
| EC2_SUBNET_MISSING | Subnet 설정 누락 |
| EC2_WRONG_SUBNET | 잘못된 Subnet 선택 |
| EC2_IN_WRONG_SUBNET | EC2가 잘못된 Subnet에 위치 |
| EC2_SUBNET_NOT_IN_VPC | Subnet이 해당 VPC에 속하지 않음 |
| EC2_PUBLIC_IP_MISSING | Public IP 자동 할당이 비활성화됨 |
| EC2_PUBLIC_IP_SHOULD_BE_DISABLED | Public IP를 비활성화해야 함 |
| EC2_SSH_NOT_ALLOWED | SSH 접근이 허용되지 않음 |
| EC2_SSH_SHOULD_BE_BLOCKED | SSH 접근을 차단해야 함 |
| EC2_HTTP_NOT_ALLOWED | HTTP 접근이 허용되지 않음 |
| EC2_HTTP_SHOULD_BE_BLOCKED | HTTP 접근을 차단해야 함 |
| EC2_HTTPS_NOT_ALLOWED | HTTPS 접근이 허용되지 않음 |
| EC2_HTTPS_SHOULD_BE_BLOCKED | HTTPS 접근을 차단해야 함 |
| EC2_STORAGE_TOO_SMALL | 스토리지 용량이 너무 작음 |
| EC2_STORAGE_TOO_LARGE | 스토리지 용량이 너무 큼 |
| EC2_WRONG_VOLUME_TYPE | 잘못된 볼륨 타입 |
| EC2_USER_DATA_MISSING | User Data가 누락됨 |
| EC2_USER_DATA_INCOMPLETE | User Data가 불완전함 |

**Security Group 검증 시나리오**

| 코드 | 설명 |
|-----|------|
| SG_INBOUND_PORT_CLOSED | 필요한 인바운드 포트가 닫혀있음 |
| SG_SSH_OPEN_TO_WORLD | SSH 포트가 전체 인터넷에 열려있음 (보안 위험) |
| SG_WRONG_SOURCE | 잘못된 소스 IP/CIDR 설정 |
| EC2_WRONG_SG_ATTACHED | EC2에 잘못된 Security Group이 연결됨 |

**S3 검증 시나리오**

| 코드 | 설명 |
|-----|------|
| BUCKET_NOT_ENCRYPTED | 버킷 암호화가 활성화되지 않음 |
| BUCKET_PUBLIC_ACCESS_BLOCK_MISSING | 퍼블릭 액세스 차단 설정 누락 |
| BUCKET_VERSIONING_DISABLED | 버전 관리가 비활성화됨 |

---
## Cookbooks API

### Cookbook 상세 조회

Cookbook 문제의 상세 정보와 포함된 Unit 문제 목록을 조회합니다.

#### Endpoint

```
GET /api/cookbooks/:cookbookId
```

#### Path Parameters

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| cookbookId | number | Cookbook ID |

#### Request Example

```bash
GET /api/cookbooks/1
```

#### Response

**Status Code**: `200 OK`

```json
{
  "id": 1,
  "title": "S3 + CloudFront 정적 웹사이트 배포",
  "description": "S3와 CloudFront를 사용하여 정적 웹사이트를 배포하는 실습입니다.",
  "descDetail": "## 개요\n\n이 Cookbook에서는 S3 버킷에 정적 웹사이트를 업로드하고, CloudFront를 통해 전 세계에 배포하는 방법을 학습합니다.\n\n## 학습 목표\n\n1. S3 정적 웹사이트 호스팅 설정\n2. CloudFront 배포 생성 및 구성\n3. S3와 CloudFront 연동",
  "tags": ["S3", "CloudFront", "CDN", "Static Website"],
  "problems": [
    {
      "id": 10,
      "title": "S3 버킷 생성 및 설정",
      "orderNumber": 1
    },
    {
      "id": 11,
      "title": "CloudFront 배포 생성",
      "orderNumber": 2
    }
  ]
}
```

#### Response Schema

| 필드 | 타입 | 설명 |
|-----|------|------|
| id | number | Cookbook ID |
| title | string | Cookbook 제목 |
| description | string | 간단한 설명 |
| descDetail | string | 상세 설명 (Markdown) |
| tags | array | 태그 목록 |
| problems | array | 포함된 문제 목록 |
| problems[].id | number | 문제 ID |
| problems[].title | string | 문제 제목 |
| problems[].orderNumber | number | 문제 순서 |

---

## 공통 응답

### Success Response

모든 성공 응답은 HTTP 200 상태 코드와 함께 JSON 형식으로 반환됩니다.

### Error Response

에러 발생시 다음 형식으로 응답됩니다:

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request"
}
```

---

## 에러 코드

### HTTP Status Codes

| 코드 | 설명 |
|-----|------|
| 200 | 성공 |
| 400 | 잘못된 요청 (유효성 검증 실패) |
| 404 | 리소스를 찾을 수 없음 |
| 500 | 서버 내부 오류 |

### Validation Errors

요청 데이터 유효성 검증 실패시:

```json
{
  "statusCode": 400,
  "message": [
    "submitConfig must be an object",
    "problemId must be a number"
  ],
  "error": "Bad Request"
}
```

---

## 참고사항

### CORS

개발 환경에서는 다음 Origin이 허용됩니다:
- `http://localhost:3000` (Next.js)
- `http://localhost:5173` (Vite)

### Content-Type

모든 요청과 응답은 `application/json` 형식입니다.

