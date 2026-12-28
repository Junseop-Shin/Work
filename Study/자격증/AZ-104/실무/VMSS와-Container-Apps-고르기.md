# VMSS와 Container Apps 고르기

실무 질문이다. 보안과 관리가 더 쉬운 Container Apps가 있는데 가상 머신 확장 집합(VMSS)을 쓰는 이유를 정리했다. App Service와 Container Instances까지 비교한 표는 [컴퓨팅 2](../컴퓨팅-2.md#앱을-올리는-서비스-고르기)에 있다.

## 고르는 순서

```mermaid
flowchart TD
    A{"Linux 컨테이너로 만들 수 있나"}
    A -->|"아니다"| V["VMSS"]
    A -->|"그렇다"| B{"OS나 호스트를 직접 다뤄야 하나"}
    B -->|"그렇다"| V
    B -->|"아니다"| C{"쿠버네티스 API가 필요한가"}
    C -->|"그렇다"| K["AKS"]
    C -->|"아니다"| P["Container Apps"]
```

웹·API 앱은 대부분 Container Apps로 충분하다. AKS의 노드 풀은 내부에서 VMSS로 돌아가므로 AKS를 쓰면 VMSS도 간접적으로 쓰게 된다.

## 맡는 일의 차이

| | VMSS | Container Apps |
|---|---|---|
| OS 패치 | 직접 하거나 자동 업그레이드를 설정한다 | Azure가 한다. 컨테이너 이미지 안의 패키지는 직접 올린다 |
| 배포 | VM 이미지나 확장으로 바꾸고 롤링 방식을 정한다 | 새 리비전(revision)을 만들고 트래픽 비율을 나눈다 |
| 트래픽 분산 | 부하 분산 장치를 따로 붙인다 | 인그레스가 들어 있다 |
| 요청이 없을 때 | 떠 있는 VM만큼 요금이 나간다 | 0개까지 줄일 수 있다. 다시 뜰 때 첫 요청이 느리다 |
| OS와 호스트 접근 | 된다 | 안 된다 |

## VMSS를 쓰는 경우

| 상황 | 이유 |
|---|---|
| Windows 앱 | Container Apps는 Linux(x86-64) 컨테이너만 받는다 |
| 커널 설정, 드라이버, 호스트 접근 | Container Apps는 특권 컨테이너(privileged container)를 허용하지 않는다 |
| 컨테이너로 만들기 어려운 앱 | 설치형 상용 소프트웨어나 오래된 앱은 VM 이미지로 찍어내기가 쉽다 |
| 더 큰 사양이나 특수 VM | Container Apps의 일반 전용 프로필은 32 vCPU, 256GiB까지다. HPC용이나 로컬 NVMe 디스크가 큰 VM은 VMSS에서 고른다 |
| 끊겨도 되는 대량 작업 | 렌더링, 배치, CI 러너를 스폿 VM으로 싸게 돌린다 |
| 부하가 늘 높은 서비스 | 같은 사양을 쉬지 않고 쓰면 VM이 싸다. [비용 비교](#비용-비교)에 계산해 두었다 |
| 네트워크 가상 어플라이언스 | 방화벽 제품은 VM 이미지로 나온다 |

GPU가 필요하다는 이유만으로 VMSS를 고르지는 않는다. Container Apps에도 일부 리전에 GPU 프로필이 있다.

## 서브넷과 트래픽 분산

| | VMSS | Container Apps |
|---|---|---|
| 서브넷 | 전용일 필요가 없다. 최대 대수만큼 IP가 남아 있으면 된다 | 기존 VNet에 넣으려면 환경만 쓰는 빈 서브넷이 필요하다 |
| 트래픽 분산 | 부하 분산 장치나 App Gateway를 붙인다 | 인그레스를 켠다 |

VMSS는 설정에 백엔드 풀을 한 번 지정하면 VM이 늘고 줄 때 풀에 자동으로 들어가고 빠진다. 돌고 있는 VMSS에 나중에 붙였고 업그레이드 정책이 수동(Manual)이면 기존 인스턴스를 직접 업그레이드해야 연결된다. App Gateway는 VMSS와 다른 서브넷에 둔다.

### 인그레스

인그레스(ingress)는 밖에서 들어오는 요청을 받아 앱의 복제본에 나눠 주는 입구다. Container Apps에서는 앱마다 켜고 끄는 설정이고, 켜면 접속 주소와 HTTPS, 복제본 사이의 분산, 리비전별 트래픽 비율이 함께 제공된다. 부하 분산 장치나 공용 IP를 따로 만들지 않는다.

### 인그레스 앞에 더 붙이는 경우

| 필요한 것 | 붙이는 것 |
|---|---|
| 웹 공격 차단(WAF) | App Gateway나 Front Door |
| 여러 리전으로 분산 | Front Door |
| API 키, 호출량 제한 | API Management |

App Gateway를 붙일 때는 환경을 내부(internal)로 만들어 인터넷에서 바로 들어오지 못하게 한다. 내부 환경인지는 만든 뒤에 바꾸지 못한다.

## 비용 비교

VMSS 자체는 무료이고 안에 든 VM과 디스크, 부하 분산 장치에 요금이 나간다. 아래는 2 vCPU, 4GiB 하나를 한 달(730시간) 켜 둔 금액이다. 2026-12-28에 조회한 Korea Central 정가(달러)로 계산했다.

| 방식 | 월 금액 |
|---|---|
| Container Apps 소비 요금제, 계속 요청을 처리함 | 약 152달러 |
| Container Apps 소비 요금제, 켜져 있지만 계속 유휴 상태 | 약 46달러 |
| VM(B2ls v2, Linux) 종량제 | 약 38달러 |
| VM(B2ls v2, Linux) 1년 예약 | 약 21달러 |

Container Apps 금액은 구독마다 주는 월 무료 사용량을 뺀 값이고 요청 건수 요금은 넣지 않았다. VM 금액에는 OS 디스크와 부하 분산 장치(규칙 5개까지 월 약 18달러)가 빠져 있다. B 시리즈는 CPU를 계속 높게 쓰는 앱에는 맞지 않아서 그런 앱은 D 시리즈로 다시 계산한다.

시간당 단가는 Container Apps가 이 VM의 약 4배다. 하루 중 일부만 바쁘고 나머지는 0개로 줄일 수 있으면 Container Apps가 싸고, 하루 종일 바쁘면 VM이 싸다. 패치와 배포에 드는 사람 시간은 이 표에 없다.

## VM에서 Container Apps로 옮길 때 확인할 것

앱이 이미 VM 안에서 Linux 컨테이너로 돌고 있으면 옮기기 쉽다. OS 업그레이드와 패치 일정, 부하 분산 장치에서 VM을 빼고 넣는 일이 없어진다.

| 확인할 것 | 이유 |
|---|---|
| 앱 안의 스케줄러 | 복제본 수만큼 실행되고, 0개로 줄면 아예 돌지 않는다. Container Apps 작업(Jobs)으로 뺀다 |
| 로컬 파일 | 복제본이 바뀌면 사라진다. Blob이나 Azure Files로 옮긴다 |
| VNet 연결 | 환경만 쓰는 [빈 서브넷](../컴퓨팅-2.md#container-apps-환경-서브넷)이 필요하고, 환경의 네트워크는 만든 뒤 바꾸지 못한다 |
| 요청 없이 도는 워커 | 최소 복제본을 1로 두거나 큐 길이 같은 확장 규칙을 넣는다. 인그레스도 규칙도 없으면 0개로 줄어든 뒤 다시 뜨지 않는다 |

## 참고

- [Container Apps의 컨테이너](https://learn.microsoft.com/en-us/azure/container-apps/containers)
- [Container Apps와 다른 서비스 비교](https://learn.microsoft.com/en-us/azure/container-apps/compare-options)
- [워크로드 프로필](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview)
- [확장 규칙](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [Container Apps 인그레스](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview)
- [Container Apps 요금 계산 방식](https://learn.microsoft.com/en-us/azure/container-apps/billing)
- [VMSS 네트워킹](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-networking)
- [Azure 소매 가격 API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices)
