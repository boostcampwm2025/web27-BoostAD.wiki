# Naver Cloud Platform Natgateway적용 네트워크 아키텍처

## 1. NAT Gateway 구성

### 기본 정보
- **NAT Gateway명**: `web27-natgateway`
- **Private IP**: `10.0.1.6`
- **Public IP**: `xxx.xxx.xxx.xxx`
- **연결 Subnet**: `boostad-natgateway`

### NAT Gateway 전용 Subnet
- **Subnet명**: `boostad-natgateway`
- **IP 범위**: `10.0.1.0/24`
- **VPC**: `web27`
- **가용 Zone**: `KR-1`


> ### Network ACL 설정 불필요
> 
> **NCP의 NAT Gateway의 subnet에 설정된 Network ACL을 우회하여 작동**
> 
> 
> **NAT Gateway에 NACL 설정이 불필요한 이유**:
> 1. **NCP 아키텍처 특성**: NAT Gateway 트래픽은 NACL 검사를 생략하고 라우팅 테이블만 참조
> 2. **내장 보안 메커니즘**: 
>    - Inbound: 인터넷에서의 직접 접근 차단 (응답 트래픽만 허용)
>    - Outbound: Private Subnet의 요청만 처리 (소스 IP 검증)
> 3. **전용 Subnet 격리**: NAT Gateway 전용 Subnet을 별도 할당하여 트래픽 격리
>
> **결론**: NAT Gateway 전용 Subnet(`boostad-natgateway`)은 생성만 하면 되며, NACL 설정은 불필요

---

## 2. Private Subnet 구성

### 기본 정보
- **Subnet명**: `boostad-private`
- **IP 범위**: `10.0.3.0/24`
- **VPC**: `web27`
- **가용 Zone**: `KR-1`

### Route Table 설정

**Route Table명**: `web27-natgateway-private-table`

**연결된 Subnet**:
| Subnet명 | IP 주소 범위 |
|----------|--------------|
| boostad-private | 10.0.3.0/24 |

**Routes**:
| 목적지 | Target 유형 | Target 이름 | 설명 |
|--------|-------------|-------------|------|
| 0.0.0.0/0 | NATGW | web27-natgateway | 모든 외부 요청은 NAT Gateway 경유 |
| 10.0.0.0/16 | LOCAL | LOCAL | VPC 내부 통신은 직접 라우팅 |

### Network ACL 설정 (현재 미사용)
**NACL명**: `web27-private-network-acl`

**Inbound Rules**:
| 우선순위 | 프로토콜 | 접근 소스 | 포트 | 허용 여부 | 설명 |
|----------|----------|-----------|------|-----------|------|
| 10 | TCP | 10.0.0.0/16 | 1-65535 | Allow | VPC 내부 TCP 트래픽 허용 |
| 20 | UDP | 10.0.0.0/16 | 1-65535 | Allow | VPC 내부 UDP 트래픽 허용 |
| 30 | ICMP | 10.0.0.0/16 | - | Allow | VPC 내부 ICMP 트래픽 허용 |
| 100 | TCP | 0.0.0.0/0 | 1-65535 | Deny | 외부 TCP 트래픽 차단 |
| 101 | UDP | 0.0.0.0/0 | 1-65535 | Deny | 외부 UDP 트래픽 차단 |
| 102 | ICMP | 0.0.0.0/0 | - | Deny | 외부 ICMP 트래픽 차단 |

**Outbound Rules**:
| 우선순위 | 프로토콜 | 목적지 | 포트 | 허용 여부 | 설명 |
|----------|----------|--------|------|-----------|------|
| 10 | TCP | 10.0.0.0/16 | 1-65535 | Allow | VPC 내부로의 TCP 트래픽 허용 |
| 20 | UDP | 10.0.0.0/16 | 1-65535 | Allow | VPC 내부로의 UDP 트래픽 허용 |
| 30 | ICMP | 10.0.0.0/16 | - | Allow | VPC 내부로의 ICMP 트래픽 허용 |

**⚠️ 현재 상태**: Route Table 설정과 충돌하여 사용 보류 중
- NACL Outbound 규칙이 VPC 내부(10.0.0.0/16)만 허용하고 있어, NAT Gateway를 통한 외부 통신(0.0.0.0/0)이 차단됨
- Route Table이 정상 작동하려면 NACL Outbound에 `0.0.0.0/0 Allow` 규칙 추가 필요

---

## 3. Server Instance 구성

### Database Server
**인스턴스명**: `boostad-db`

**ACG (Access Control Group) 설정**:
| 포트 | 프로토콜 | 접근 허용 범위 | 용도 |
|------|----------|----------------|------|
| 22 | TCP | VPC 내부 IP만 | SSH 접속 |
| 3306 | TCP | VPC 내부 IP만 | MySQL 접속 |

### Redis Server
**인스턴스명**: `boostad-redis`

**ACG (Access Control Group) 설정**:
| 포트 | 프로토콜 | 접근 허용 범위 | 용도 |
|------|----------|----------------|------|
| 22 | TCP | VPC 내부 IP만 | SSH 접속 |
| 6379 | TCP | VPC 내부 IP만 | Redis 기본 포트 |
| 6380 | TCP | VPC 내부 IP만 | Redis 보조 포트 |

---

## 4. Natgateway 네트워크 아키텍처 요약

```
인터넷
    ↕
NAT Gateway (10.0.1.6)
    ↕
Private Subnet (10.0.3.0/24)
    ├─ boostad-db (MySQL)
    └─ boostad-redis (Redis)
```

**트래픽 흐름**:
1. **Outbound**: Private 인스턴스 → Route Table → NAT Gateway → 인터넷
2. **Inbound**: Private 인스턴스는 외부에서 직접 접근 불가 (VPC 내부 통신만 가능)
3. **VPC 내부**: LOCAL 라우팅으로 직접 통신