# Kubernetes 기반 참조 아키텍처 도식

이 설계는 웹 애플리케이션 실행 계층을 EC2 개별 서버에서 **Amazon EKS 기반 Kubernetes 클러스터**로 전환합니다. EKS 컨트롤 플레인은 AWS 관리 영역에서 운영하고, 워커 노드는 VPC의 프라이빗 서브넷에 배치합니다. 퍼블릭 ALB는 Kubernetes Ingress 구성을 바탕으로 애플리케이션 트래픽을 각 서비스와 Pod로 전달합니다.

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[(S3 버킷<br/>정적 파일)]

    User -->|DNS 조회| Route53
    User -->|정적 콘텐츠 요청| CloudFront
    CloudFront -->|정적 파일 조회·전달| S3

    subgraph AWS[AWS]
        direction LR

        subgraph EKSManaged[AWS 관리 영역]
            EKSControl[EKS 컨트롤 플레인]
        end

        subgraph VPC[VPC]
            direction LR

            subgraph PublicSubnet[퍼블릭 서브넷]
                ALB[Application Load Balancer]
            end

            subgraph PrivateSubnet[프라이빗 서브넷]
                subgraph EKSCluster[Amazon EKS 클러스터]
                    direction TB

                    subgraph WorkerNodes[Kubernetes 워커 노드 그룹]
                        direction LR
                        NodeA[EC2 워커 노드 A]
                        NodeB[EC2 워커 노드 B]
                    end

                    Ingress[Ingress 리소스]
                    Service[Kubernetes Service]
                    Pods[웹 애플리케이션 Pods]
                end
            end

            subgraph PrivateDBSubnet[프라이빗 서브넷 - 데이터베이스 계층]
                Primary[(RDS 주 DB)]
                Standby[(RDS 대기 DB)]
            end
        end
    end

    User -->|HTTPS 요청| ALB
    ALB -->|Ingress 규칙에 따른 트래픽 전달| Ingress
    Ingress -->|요청 전달| Service
    Service -->|레이블 기반 Pod 선택·분산| Pods
    EKSControl -.->|Kubernetes API·클러스터 제어| NodeA
    EKSControl -.->|Kubernetes API·클러스터 제어| NodeB
    Pods -->|읽기·쓰기| Primary
    Primary -.->|동기 복제| Standby
```

## 구성 및 트래픽 흐름

- **DNS 및 정적 콘텐츠:** Route 53이 DNS 조회를 처리하고, CloudFront가 S3 버킷의 정적 파일을 사용자에게 전달합니다.
- **애플리케이션 진입:** 퍼블릭 서브넷의 ALB가 HTTPS 요청을 수신하고 Ingress 규칙에 따라 클러스터 내부로 전달합니다.
- **Kubernetes 실행 계층:** EKS 컨트롤 플레인은 AWS가 관리합니다. 프라이빗 서브넷의 EC2 워커 노드에서 애플리케이션 Pod를 실행하며, Kubernetes Service가 Pod를 선택하고 트래픽을 분산합니다.
- **데이터베이스:** 애플리케이션 Pod는 프라이빗 서브넷의 RDS 주 DB에 읽기·쓰기 작업을 수행하고, 주 DB는 대기 DB로 동기 복제합니다.
- **선택적 운영 구성:** 실제 배포에서는 AWS Load Balancer Controller가 Ingress 리소스를 감시해 ALB 및 대상 그룹 구성을 관리하도록 구성할 수 있습니다.