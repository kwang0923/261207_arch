# 쇼핑몰 주문 웹 서비스 아키텍처 설계 초안

- 리전: AWS 서울 (ap-northeast-2)
- 전제: 사용자 수는 서비스 규모를 나타내며 동시 접속자 수나 RPS를 의미하지 않는다. 초기에는 EC2 1대와 RDS Single-AZ를 사용한다고 가정한다. 인스턴스 크기와 비용은 부하 테스트 및 실제 사용량으로 결정한다.

## 1. 사용자 1명 단계

### 1) 병목과 장애 범위
- EC2 한 대가 웹/API 요청을 처리하므로 CPU, 메모리, 연결 수가 병목이 될 수 있다. EC2 장애 시 전체 웹 서비스가 중단된다.
- RDS 주 DB 한 대의 연결 수, I/O, 주문 트랜잭션이 병목이 될 수 있다. DB 장애 시 주문 조회 및 저장이 중단된다.
- 웹 서버와 DB가 같은 AZ에 있어 AZ 장애 시 전체 서비스가 중단될 수 있다. 두 구성 요소 모두 단일 장애점(SPOF)이다.

### 2) AWS 구성
- VPC 내 AZ A의 퍼블릭 서브넷에 EC2 웹 서버 1대, 프라이빗 DB 서브넷에 RDS Single-AZ 주 DB 1대를 배치한다.
- 인터넷 게이트웨이(IGW)를 연결하고 EC2에서 HTTPS를 처리한다. DB는 외부에 공개하지 않고 웹 서버 보안 그룹에서만 DB 포트 접근을 허용한다.
- RDS DB 서브넷 그룹은 두 AZ의 프라이빗 서브넷을 포함하되 실제 DB는 AZ A에만 배치한다.
- RDS 자동 백업과 CloudWatch 기본 모니터링을 설정한다.

### 3) 개선되는 기둥과 비용·운영 부담
- 비용 최적화: 최소 인스턴스로 초기 고정비를 낮춘다.
- 보안: DB 네트워크 격리 및 최소 권한 접근을 적용한다.
- 운영 우수성 및 신뢰성: 모니터링과 백업으로 장애 탐지 및 복구를 지원하지만 고가용성은 확보하지 못한다.
- 비용: EC2, EBS, RDS, 백업 초과 사용량, 공인 IPv4 및 데이터 전송 비용 등이 발생한다. OS 패치, 인증서 관리, 백업 복구 검증이 필요하다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U["사용자 1명"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷"]
                    WEB["EC2 웹 서버"]
                end
                subgraph DBA["프라이빗 DB 서브넷"]
                    DB["RDS Single-AZ 주 DB"]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph DBB["프라이빗 DB 서브넷"]
                    EMPTY["DB 서브넷 그룹용 · DB 미배치"]
                end
            end
        end
    end
    U -->|HTTPS| IGW
    IGW -->|HTTPS| WEB
    WEB -->|SQL 읽기 및 쓰기| DB
```

### 5) draw.io AWS 아이콘 고도화
경계: 서울 리전 → VPC → AZ A/B → 퍼블릭·프라이빗 DB 서브넷; 구성 요소: 사용자, IGW, EC2, RDS Single-AZ, DB 서브넷 그룹, 보안 그룹, CloudWatch.

## 2. 사용자 1,000명 단계

### 1) 병목과 장애 범위
- 웹 서버 1대의 처리량과 장애 위험을 줄이기 위해 두 AZ에 웹 서버를 분산한다. 한 서버 또는 한 AZ 장애 시 정상 대상 서버로 요청을 전달하되, 남은 서버가 부하를 감당해야 한다.
- DB 주 인스턴스의 CPU, I/O, 연결 수, 주문 트랜잭션 경합은 여전히 병목이 될 수 있다. Multi-AZ 대기 DB는 읽기 확장용이 아니다.
- 주 DB 장애 시 자동 장애 조치가 이루어지지만 전환 중 연결 단절 및 일시적인 주문 실패가 발생할 수 있다. 리전 전체 장애와 공통 애플리케이션 오류는 여전히 서비스 전체에 영향을 준다.

### 2) AWS 구성
- 두 AZ의 퍼블릭 서브넷에 걸쳐 인터넷 연결형 ALB를 배치하고 HTTPS를 종료한다. 대상 그룹의 상태 검사로 정상 EC2에만 요청을 분산한다.
- 각 AZ의 프라이빗 앱 서브넷에 EC2 웹 서버 1대씩 배치한다. 웹 서버는 무상태로 설계하고 필요한 세션 상태는 공유 저장소(이 초안에서는 RDS)에 보관한다.
- 두 AZ의 프라이빗 DB 서브넷에 RDS Multi-AZ DB 인스턴스 배포(주 DB 1대, 동기 복제 대기 DB 1대)를 구성한다. 애플리케이션은 RDS 엔드포인트로 읽기·쓰기를 수행하며 대기 DB에 직접 접속하지 않는다.
- 보안 그룹은 인터넷→ALB HTTPS, ALB→EC2 앱 포트, EC2→RDS DB 포트만 허용한다. 프라이빗 EC2의 외부 통신이 필요하면 AZ별 NAT Gateway 또는 필요한 VPC 엔드포인트를 별도로 검토한다.
- CloudWatch에서 ALB 오류율·응답 시간·정상 대상 수, EC2 CPU, RDS 연결 수·CPU·I/O를 관찰한다. 장애 조치 시 DB 재연결 및 주문 중복 방지(멱등성)를 적용한다.

### 3) 개선되는 기둥과 비용·운영 부담
- 신뢰성: 웹 서버 및 DB의 단일 인스턴스 장애에 대한 복원력을 높인다.
- 성능 효율성: ALB로 웹 요청을 분산한다. DB 읽기 처리량은 대기 DB로 확장되지 않는다.
- 보안: 웹 서버를 프라이빗 서브넷으로 이동하고 ALB를 외부 진입점으로 제한한다.
- 운영 우수성: 상태 검사 및 자동 DB 장애 조치로 복구를 지원한다.
- 비용 최적화와의 절충: EC2 1대 추가, ALB 시간·LCU 요금, RDS Multi-AZ 추가 비용, 교차 AZ 데이터 전송 및 필요 시 NAT/엔드포인트 비용이 늘어난다. 배포 일관성, 상태 검사, 장애 조치 테스트, 모니터링 및 용량 관리 부담도 증가한다.
- 지속 가능성: 실제 부하에 맞춘 인스턴스 크기 선정으로 유휴 자원을 줄인다. 이중화 자체가 자원 사용량을 줄이는 것은 아니다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U["사용자 1,000명"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            ALB["ALB · AZ A/B 퍼블릭 서브넷에 걸쳐 배치"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    LA["ALB 노드 A"]
                end
                subgraph APPA["프라이빗 앱 서브넷 A"]
                    WA["EC2 웹 서버 A"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    PRIMARY["RDS 주 DB"]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph PUBB["퍼블릭 서브넷 B"]
                    LB["ALB 노드 B"]
                end
                subgraph APPB["프라이빗 앱 서브넷 B"]
                    WB["EC2 웹 서버 B"]
                end
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    STANDBY["RDS 대기 DB · 읽기 불가"]
                end
            end
        end
    end
    U -->|HTTPS| IGW
    IGW -->|HTTPS| ALB
    ALB -->|HTTPS 진입점| LA
    ALB -->|HTTPS 진입점| LB
    LA -->|HTTP 앱 요청 및 상태 검사| WA
    LA -->|HTTP 앱 요청 및 상태 검사| WB
    LB -->|HTTP 앱 요청 및 상태 검사| WA
    LB -->|HTTP 앱 요청 및 상태 검사| WB
    WA -->|RDS 엔드포인트 SQL 읽기 및 쓰기| PRIMARY
    WB -->|RDS 엔드포인트 SQL 읽기 및 쓰기| PRIMARY
    PRIMARY -. 동기 복제 .-> STANDBY
```

ALB 노드는 단일 논리 ALB의 AZ별 진입점을 개념적으로 표현한 것이다. DB 연결은 장애 조치 전 정상 상태를 나타내며, 전환 후 동일 RDS 엔드포인트가 새 주 DB를 가리킨다.

### 5) draw.io AWS 아이콘 고도화
경계: 서울 리전 → VPC → AZ A/B → 각 AZ의 퍼블릭·프라이빗 앱·프라이빗 DB 서브넷; 구성 요소: 사용자, IGW, 단일 ALB(두 AZ), 대상 그룹, EC2 2대, RDS Multi-AZ 주/대기 DB, 보안 그룹, CloudWatch.

## 검증 기준
1,000명이라는 사용자 수만으로 처리 용량을 보장하지 않는다. 예상 동시 접속과 주문 RPS를 기준으로 부하 테스트를 수행하고, EC2 한 대 중단 및 RDS 장애 조치 상황에서 오류율, 응답 시간, 주문 데이터 정합성, 복구 시간을 검증한다.
