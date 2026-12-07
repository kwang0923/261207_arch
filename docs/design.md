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


## 3. 사용자 1만~10만명 단계

### 1) 병목과 장애 범위
- 상품 목록·상세 등 반복 읽기와 정적 파일 요청이 EC2 및 주 DB의 CPU, I/O, 네트워크를 소모한다. 주문 쓰기와 읽기 경합이 증가한다.
- 읽기 복제본 장애는 읽기 기능에 영향을 주며 주 DB로 제한적으로 우회할 수 있다. 복제 지연 때문에 최신 주문 조회는 주 DB를 사용한다.
- 캐시 장애나 대량 만료는 DB 부하 급증을 유발할 수 있다. CDN 캐시 미스와 S3 장애는 정적 파일 제공에 영향을 준다. 주 DB 쓰기 병목과 리전 장애는 남는다.

### 2) AWS 구성
- 기존 ALB, 두 AZ의 EC2 및 RDS Multi-AZ를 유지하고 별도 RDS 읽기 복제본을 추가한다. 주 DB에서 비동기 복제하며 지연 허용 조회만 복제본으로 분리한다. 대기 DB는 동기 복제 전용이다.
- CloudFront와 서울 리전의 비공개 S3 원본을 사용해 정적 파일을 제공한다. OAC로 S3 직접 공개를 막고 버전이 포함된 파일명과 TTL을 적용한다. 동적 API는 기존 ALB로 연결한다.
- ElastiCache for Valkey를 프라이빗 캐시 서브넷에 배치하고 두 AZ의 주/복제 노드 및 자동 장애 조치를 구성한다. Cache-aside 방식으로 반복 상품 조회를 캐싱하고 TTL, 무효화, 동시 캐시 미스 제어를 적용한다. 주문 확정·재고 차감은 DB 트랜잭션으로 처리한다.
- Route 53 공개 DNS를 사용한다고 가정한다. 복제 지연, 캐시 적중률·메모리·축출, CDN 적중률 및 원본 오류를 모니터링한다.

### 3) 개선되는 기둥과 비용·운영 부담
- 성능 효율성: 읽기 분산, 캐싱, CDN으로 응답 시간과 원본 부하를 줄인다.
- 신뢰성: 캐시 장애 조치와 읽기 경로 분리로 장애 영향을 줄이되 DB 우회 시 과부하를 제한한다.
- 보안: S3 비공개 원본과 OAC, 캐시 네트워크 격리 및 암호화를 적용한다.
- 비용 최적화: 원본 처리량을 줄일 수 있지만 읽기 복제본, 캐시 노드, CloudFront 요청·전송, S3 저장·요청 비용이 추가된다.
- 운영 부담: 읽기/쓰기 라우팅, 복제 지연, 캐시 정합성, TTL 및 CDN 무효화 관리가 필요하다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U["사용자 1만~10만명"]
    R53["Route 53 · 글로벌 DNS"]
    CF["CloudFront · 글로벌 CDN"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        S3["S3 · 비공개 정적 파일 원본"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            ALB["ALB · 두 AZ 퍼블릭 서브넷"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    LA["ALB 노드 A"]
                end
                subgraph APPA["프라이빗 앱 서브넷 A"]
                    WA["EC2 웹 서버 A"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    P[("RDS 주 DB")]
                end
                subgraph CA["프라이빗 캐시 서브넷 A"]
                    C["ElastiCache Valkey · 주 노드"]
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
                    S[("RDS 대기 DB · 읽기 불가")]
                    RR[("RDS 읽기 복제본")]
                end
                subgraph CB["프라이빗 캐시 서브넷 B"]
                    CR["ElastiCache · 복제 노드"]
                end
            end
        end
    end
    U -->|DNS 조회| R53
    U -->|정적 파일 HTTPS| CF
    CF -->|캐시 미스 시 OAC 인증 HTTPS| S3
    U -->|동적 API HTTPS| IGW
    IGW -->|HTTPS| ALB
    ALB -->|AZ별 진입점| LA
    ALB -->|AZ별 진입점| LB
    LA -->|앱 요청 및 상태 검사| WA
    LA -->|앱 요청 및 상태 검사| WB
    LB -->|앱 요청 및 상태 검사| WA
    LB -->|앱 요청 및 상태 검사| WB
    WA -->|쓰기 및 최신 읽기 SQL| P
    WB -->|쓰기 및 최신 읽기 SQL| P
    WA -->|지연 허용 읽기 SQL| RR
    WB -->|지연 허용 읽기 SQL| RR
    WA -->|캐시 조회 및 갱신| C
    WB -->|캐시 조회 및 갱신| C
    P -.->|동기 복제| S
    P -.->|비동기 복제| RR
    C -.->|비동기 캐시 복제| CR
```

### 5) draw.io AWS 아이콘 고도화
경계: AWS 클라우드 → 서울 리전 → VPC → AZ A/B → 퍼블릭·프라이빗 앱·DB·캐시 서브넷; 구성 요소: 사용자, Route 53, CloudFront(글로벌), S3(리전), IGW, ALB, EC2, RDS 주/대기/읽기 복제본, ElastiCache 주/복제 노드.

## 4. 사용자 50만명 단계

### 1) 병목과 장애 범위
- 고정 EC2 2대로는 피크 트래픽을 감당하지 못하거나 비피크 시간에 유휴 비용이 발생할 수 있다.
- EC2 또는 AZ 장애 시 남은 용량이 부족할 수 있으며 인스턴스 시작 시간, 서비스 준비 시간, 계정 할당량이 확장 속도를 제한한다.
- 웹 서버 증가에 따른 DB 연결 수와 캐시 부하, 주 DB 쓰기 경합은 여전히 병목이다.

### 2) AWS 구성
- 두 AZ의 프라이빗 앱 서브넷에 단일 EC2 Auto Scaling Group을 구성하고 ALB 대상 그룹과 연결한다.
- 시작 템플릿과 무상태 웹 서버를 사용하며 최소 용량은 두 AZ에 분산할 수 있도록 2대 이상으로 설정한다. 최대 및 희망 용량은 부하 테스트로 결정한다.
- ALB RequestCountPerTarget 또는 CPU 기반 목표 추적 정책, 인스턴스 워밍업, 상태 검사, 연결 드레이닝을 설정한다. AZ별 용량 및 DB 연결 풀 총량을 관리한다.
- 앞 단계의 RDS Multi-AZ, 읽기 복제본, CloudFront, S3, ElastiCache를 유지한다.

### 3) 개선되는 기둥과 비용·운영 부담
- 성능 효율성: 부하에 맞춰 웹 처리 용량을 수평 확장한다.
- 신뢰성: 비정상 인스턴스 교체 및 AZ 분산으로 복원력을 높인다.
- 비용 최적화 및 지속 가능성: 비피크 시간에 불필요한 EC2 용량을 줄인다. 피크에는 EC2/EBS 및 ALB 사용량 비용이 증가한다.
- 운영 우수성: 용량 조절을 자동화하지만 시작 템플릿, 배포, 확장 정책, 워밍업 및 축소 안전성 검증이 필요하다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U["사용자 50만명"]
    R53["Route 53 · 글로벌 DNS"]
    CF["CloudFront · 글로벌 CDN"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        S3["S3 · 비공개 정적 파일 원본"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            ALB["ALB · 두 AZ 퍼블릭 서브넷"]
            ASG["EC2 Auto Scaling · 두 AZ 공통 그룹"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    LA["ALB 노드 A"]
                end
                subgraph APPA["프라이빗 앱 서브넷 A"]
                    WA["EC2 웹 서버 A · 가변 수량"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    P[("RDS 주 DB")]
                end
                subgraph CA["프라이빗 캐시 서브넷 A"]
                    C["ElastiCache Valkey · 주 노드"]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph PUBB["퍼블릭 서브넷 B"]
                    LB["ALB 노드 B"]
                end
                subgraph APPB["프라이빗 앱 서브넷 B"]
                    WB["EC2 웹 서버 B · 가변 수량"]
                end
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    S[("RDS 대기 DB · 읽기 불가")]
                    RR[("RDS 읽기 복제본")]
                end
                subgraph CB["프라이빗 캐시 서브넷 B"]
                    CR["ElastiCache · 복제 노드"]
                end
            end
        end
    end
    U -->|DNS 조회| R53
    U -->|정적 파일 HTTPS| CF
    CF -->|캐시 미스 시 OAC 인증 HTTPS| S3
    U -->|동적 API HTTPS| IGW
    IGW -->|HTTPS| ALB
    ALB -->|AZ별 진입점| LA
    ALB -->|AZ별 진입점| LB
    LA -->|앱 요청 및 상태 검사| WA
    LA -->|앱 요청 및 상태 검사| WB
    LB -->|앱 요청 및 상태 검사| WA
    LB -->|앱 요청 및 상태 검사| WB
    ASG -->|인스턴스 증감 관리| WA
    ASG -->|인스턴스 증감 관리| WB
    WA -->|쓰기 및 최신 읽기 SQL| P
    WB -->|쓰기 및 최신 읽기 SQL| P
    WA -->|지연 허용 읽기 SQL| RR
    WB -->|지연 허용 읽기 SQL| RR
    WA -->|캐시 조회 및 갱신| C
    WB -->|캐시 조회 및 갱신| C
    P -.->|동기 복제| S
    P -.->|비동기 복제| RR
    C -.->|비동기 캐시 복제| CR
```

### 5) draw.io AWS 아이콘 고도화
경계: AWS 클라우드 → 서울 리전 → VPC → AZ A/B → 퍼블릭·프라이빗 앱·DB·캐시 서브넷; 구성 요소: 이전 단계 전체, 두 AZ를 아우르는 EC2 Auto Scaling Group, 시작 템플릿, ALB 대상 그룹, CloudWatch 확장 지표.

## 5. 사용자 100만명 단계

### 1) 병목과 장애 범위
- 주문 응답 경로에서 알림·후속 이벤트 처리까지 동기 실행하면 응답 지연과 외부 시스템 장애 전파가 발생한다.
- 대기열과 Lambda로 분리하면 후속 작업 장애 시 주문 저장 자체는 유지할 수 있으나 처리 지연, 중복 실행, 실패 메시지 누적이 발생할 수 있다.
- 주 DB 쓰기 처리량, 트랜잭션 경합, SQS 적체, Lambda 동시성 및 외부 서비스 한도는 여전히 병목이며 단일 리전 장애는 해결되지 않는다.

### 2) AWS 구성
- 주문 확정과 재고 변경은 주 DB 트랜잭션에서 처리한다. 동일 트랜잭션에 후속 이벤트를 아웃박스 테이블에 기록하고 커밋 후 EC2의 별도 발행 루프가 SQS Standard 대기열로 전달한다. 발행 실패는 재시도하며 중복 발행을 허용한다.
- SQS 이벤트 소스 매핑으로 Lambda를 호출해 주문 알림 등 후속 작업을 비동기 처리한다. 주문 ID와 이벤트 ID를 활용해 멱등성을 보장하고 외부 알림 서비스의 멱등 키 또는 별도 처리 상태 저장소를 사용한다. 이 초안의 Lambda는 VPC 외부에서 실행하며 DB 직접 접근은 하지 않는다.
- 가시성 제한 시간, 배치 크기, 부분 배치 실패 응답, 최대 수신 횟수 및 DLQ를 설정한다. 처리 실패 시 재시도하고 DLQ 원인 분석 후 안전하게 재처리한다.
- 프라이빗 EC2에서 SQS로 접근하도록 두 AZ의 인터페이스 VPC 엔드포인트와 최소 권한 IAM을 적용한다. SQS 및 Lambda 동시성, 대기열 최장 메시지 나이, DLQ 메시지 수, 아웃박스 적체를 모니터링한다.
- 앞 단계의 모든 구성을 유지한다. 주문 응답은 DB 커밋 성공을 기준으로 반환하며 후속 작업 완료를 기다리지 않는다.

### 3) 개선되는 기둥과 비용·운영 부담
- 성능 효율성: 후속 작업을 응답 경로에서 분리해 주문 응답 지연을 줄인다.
- 신뢰성: 대기열이 일시적 부하와 후속 작업 장애를 흡수한다. 멱등성과 재시도로 중복 및 일시 실패를 처리한다.
- 운영 우수성: 실패 메시지 격리 및 재처리가 가능하지만 이벤트 스키마, 아웃박스, 재시도, DLQ 운영과 분산 추적이 필요하다.
- 비용 최적화: Lambda는 실행량 기반 과금으로 유휴 작업 서버 비용을 줄일 수 있으나 SQS 요청, Lambda 호출·실행 시간, VPC 엔드포인트, 로그 및 외부 서비스 비용이 추가된다.
- 보안: IAM 최소 권한, 메시지 암호화 및 민감정보 최소화를 적용한다.

### 4) Mermaid 도식

아래 문서 마지막의 100만명 전체 구성 도식을 참조한다.

### 5) draw.io AWS 아이콘 고도화
경계: AWS 클라우드 → 서울 리전 → VPC → AZ A/B → 퍼블릭·프라이빗 앱·DB·캐시 서브넷; 구성 요소: 이전 단계 전체, SQS VPC 엔드포인트, SQS Standard, DLQ, Lambda(리전 내 VPC 외부), 주문 아웃박스(주 DB 내부), CloudWatch.

## 검증 기준
사용자 수만으로 처리 용량을 보장하지 않는다. 예상 동시 접속과 주문 RPS를 기준으로 부하 테스트를 수행하고, EC2 한 대 중단 및 RDS 장애 조치 상황에서 오류율, 응답 시간, 주문 데이터 정합성, 복구 시간을 검증한다. 추가로 복제 지연, 캐시 장애·대량 만료, CDN 원본 부하, Auto Scaling 확장 지연, DB 연결 한도, SQS 적체, 중복 이벤트 및 DLQ 재처리를 검증한다.

## 6. 사용자 100만명 전체 구성

ALB 노드는 단일 논리 ALB의 AZ별 진입점이며 Auto Scaling 화살표는 관리 관계를 나타낸다. RDS 연결은 정상 상태 기준이다. 대기 DB에는 동기 복제만 연결하고 읽기 복제본에는 비동기 복제 및 지연 허용 읽기만 연결한다. SQS에서 Lambda로 향하는 화살표는 이벤트 소스 매핑의 논리적 전달을 나타낸다.

```mermaid
flowchart LR
    U["사용자 100만명"]
    R53["Route 53 · 글로벌 DNS"]
    CF["CloudFront · 글로벌 CDN"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        S3["S3 · 비공개 정적 파일 원본"]
        Q["SQS Standard · 주문 후속 작업"]
        DLQ["SQS DLQ"]
        L["Lambda · 후속 작업"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            ALB["ALB · 두 AZ 퍼블릭 서브넷"]
            ASG["EC2 Auto Scaling · 두 AZ 공통 그룹"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    LA["ALB 노드 A"]
                end
                subgraph APPA["프라이빗 앱 서브넷 A"]
                    WA["EC2 웹 서버 A · 가변 수량"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    P[("RDS 주 DB")]
                end
                subgraph CA["프라이빗 캐시 서브넷 A"]
                    C["ElastiCache Valkey · 주 노드"]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph PUBB["퍼블릭 서브넷 B"]
                    LB["ALB 노드 B"]
                end
                subgraph APPB["프라이빗 앱 서브넷 B"]
                    WB["EC2 웹 서버 B · 가변 수량"]
                end
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    S[("RDS 대기 DB · 읽기 불가")]
                    RR[("RDS 읽기 복제본")]
                end
                subgraph CB["프라이빗 캐시 서브넷 B"]
                    CR["ElastiCache · 복제 노드"]
                end
            end
            EP["SQS 인터페이스 VPC 엔드포인트 · 두 AZ"]
        end
    end
    U -->|DNS 조회| R53
    U -->|정적 파일 HTTPS| CF
    CF -->|캐시 미스 시 OAC 인증 HTTPS| S3
    U -->|동적 API HTTPS| IGW
    IGW -->|HTTPS| ALB
    ALB -->|AZ별 진입점| LA
    ALB -->|AZ별 진입점| LB
    LA -->|앱 요청 및 상태 검사| WA
    LA -->|앱 요청 및 상태 검사| WB
    LB -->|앱 요청 및 상태 검사| WA
    LB -->|앱 요청 및 상태 검사| WB
    ASG -->|인스턴스 증감 관리| WA
    ASG -->|인스턴스 증감 관리| WB
    WA -->|쓰기 및 최신 읽기 SQL| P
    WB -->|쓰기 및 최신 읽기 SQL| P
    WA -->|지연 허용 읽기 SQL| RR
    WB -->|지연 허용 읽기 SQL| RR
    WA -->|캐시 조회 및 갱신| C
    WB -->|캐시 조회 및 갱신| C
    P -.->|동기 복제| S
    P -.->|비동기 복제| RR
    C -.->|비동기 캐시 복제| CR
    WA -->|커밋된 아웃박스 이벤트 발행| EP
    WB -->|커밋된 아웃박스 이벤트 발행| EP
    EP -->|SendMessage HTTPS| Q
    Q -->|이벤트 소스 매핑 배치 전달| L
    Q -->|최대 수신 횟수 초과| DLQ
```
