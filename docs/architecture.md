# 참조 아키텍처 도식

AWS EKS 기반 Kubernetes 설계

```mermaid
flowchart LR
    User["사용자"]
    Route53["Route 53"]
    CloudFront["CloudFront"]
    S3["S3 버킷"]
    ControlPlane["Amazon EKS 관리형 Control Plane"]

    subgraph VPC["VPC"]
        subgraph Public["퍼블릭 서브넷 A·B"]
            ALB["ALB"]
        end
        subgraph Private["프라이빗 애플리케이션 서브넷 A·B"]
            subgraph EKS["EKS 워크로드"]
                Ingress["Ingress"]
                Controller["AWS Load Balancer Controller"]
                Service["Service (ClusterIP)"]
                Deployment["Deployment"]
                HPA["Horizontal Pod Autoscaler"]
                Metrics["Metrics Server"]
                subgraph NodeA["Worker Node A · AZ A"]
                    PodA["Web Pod A"]
                end
                subgraph NodeB["Worker Node B · AZ B"]
                    PodB["Web Pod B"]
                end
            end
        end
        subgraph DB["프라이빗 DB 서브넷 A·B"]
            Primary["RDS 주 DB · AZ A"]
            Standby["RDS 대기 DB · AZ B"]
        end
    end

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|HTTPS 오리진 요청| S3
    User -->|HTTPS 요청| ALB
    Ingress -.->|백엔드 정의| Service
    Controller -.->|Ingress 감시| Ingress
    Controller -.->|ALB 및 IP 타깃 구성| ALB
    ALB -->|HTTPS 요청 전달| PodA
    ALB -->|HTTPS 요청 전달| PodB
    Service -->|클러스터 내부 요청| PodA
    Service -->|클러스터 내부 요청| PodB
    ControlPlane -.->|노드 관리| NodeA
    ControlPlane -.->|노드 관리| NodeB
    Deployment -.->|Pod 복제본 관리| PodA
    Deployment -.->|Pod 복제본 관리| PodB
    Metrics -.->|리소스 지표 제공| HPA
    HPA -.->|복제본 수 조정| Deployment
    PodA -->|읽기·쓰기| Primary
    PodB -->|읽기·쓰기| Primary
    Primary -.->|동기 복제| Standby
```

- ALB는 AWS Load Balancer Controller가 Ingress를 기반으로 구성하며, IP 타깃 모드로 Pod에 직접 HTTPS 요청을 전달합니다. Service는 백엔드 정의 및 내부 접근에 사용합니다.
- EKS 관리형 Control Plane은 고객 VPC 외부에 위치합니다. 워커 노드와 RDS는 서로 다른 가용 영역의 프라이빗 서브넷에 배치합니다.
- Deployment와 HPA는 Pod 복제본을 관리합니다. Metrics Server 설치, Pod 리소스 요청 설정, 백엔드 TLS 설정 및 AZ 분산 스케줄링 정책이 필요합니다. HPA는 노드 자체를 확장하지 않습니다.
- 실선은 요청 경로, 점선은 제어 관계 또는 DB 복제를 나타냅니다.
