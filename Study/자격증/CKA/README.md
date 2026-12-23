# CKA (Certified Kubernetes Administrator) 준비 계획

> 상태: 바우처 구매 완료(2026-12-02, 1년 유효). 공부는 아직 시작하지 않았고 시작일도 정하지 않았다
> 목표 시험일: 2027년, 바우처가 끝나기 전
> 대비 기간: 시작하면 8주
> 바우처에 재응시 1회와 killer.sh 모의시험 2회가 들어 있다

---

## 1. 왜 CKA인가

쿠버네티스 운영 경험, 보안 설정, 대규모 오토스케일링을 보강하려고 한다. CKAD는 앱 배포 쪽이고 CKA는 클러스터 운영과 장애 대응 쪽이다. 보강할 쪽은 CKA다. 보안 심화인 CKS도 CKA가 있어야 볼 수 있다.

시험은 객관식이 없다. 2시간 동안 실제 클러스터 터미널에서 과제 15~20개를 풀고 66%를 넘으면 붙는다. 시험 중에 kubernetes.io 문서를 열어볼 수 있다. 외워야 할 것보다 손이 빨라야 하는 시험이다.

## 2. 출발점

쓰는 쪽 경험은 있다. Docker와 Compose로 서비스를 운영하고 있고, 회사 v2 이벤트 파이프라인에서 KEDA 기반 오토스케일을 설계했다. 클러스터를 직접 세우거나 고쳐본 적은 없다. kubectl도 손에 붙어 있지 않다고 보고 처음부터 시작한다.

## 3. 출제 범위

| 영역 | 비중 | 다루는 것 |
|---|---|---|
| 트러블슈팅 | 30% | 노드 NotReady, 파드 CrashLoopBackOff, 서비스 연결 실패, 컨트롤 플레인 장애, 로그 확인 |
| 클러스터 구조·설치·설정 | 25% | kubeadm 설치·업그레이드, etcd 백업·복구, RBAC, Helm, Kustomize, CRD·오퍼레이터, CNI·CSI·CRI |
| 서비스·네트워킹 | 20% | Service 종류, CoreDNS, NetworkPolicy, Ingress, Gateway API |
| 워크로드·스케줄링 | 15% | Deployment 롤링 업데이트·롤백, ConfigMap·Secret, 리소스 제한, 오토스케일링, 노드 어피니티·테인트 |
| 스토리지 | 10% | PV·PVC, StorageClass, 접근 모드, 반환 정책 |

시험 버전은 쿠버네티스 v1.34~1.35다. 시험 직전에 CNCF 응시자 안내서에서 다시 확인한다.

## 4. 진행 순서

```mermaid
flowchart LR
    subgraph A["기초"]
        W1["1주<br/>kubectl과 워크로드"] --> W2["2주<br/>스케줄링과 설정"]
    end
    subgraph B["운영"]
        W3["3주<br/>보안"] --> W4["4주<br/>스토리지와 네트워킹"] --> W5["5주<br/>클러스터 설치와 유지"]
    end
    subgraph C["실전"]
        W6["6주<br/>트러블슈팅"] --> W7["7주<br/>모의 문제"] --> W8["8주<br/>killer.sh 2회"]
    end
    W2 --> W3
    W5 --> W6
    W8 --> E["CKA 응시"]
```

### 시간 배분

시작할 때 다시 정한다. 처음 세운 기준은 온톨로지 강의와 같이 가는 것이다. 평일 저녁은 CKA에 1~1.5시간을 쓴다. 주말은 하루를 CKA 실습, 하루를 온톨로지 한 회차에 쓴다.

### 실습 환경

| 용도 | 환경 |
|---|---|
| 1~4주 일상 연습 | Mac에 kind로 띄운 로컬 클러스터 |
| 5주 kubeadm 설치·업그레이드·etcd | Mac에서 Multipass VM 세 대(컨트롤 플레인 1, 워커 2) |
| 6~7주 장애 시나리오 | Killercoda 무료 CKA 시나리오 |
| 8주 실전 모의 | killer.sh 2회 (바우처에 포함, 회당 36시간 열림) |

### 주차별 내용

#### 1주 kubectl과 워크로드
- Pod, ReplicaSet, Deployment, Service, Namespace
- 명령형 kubectl: `run`, `create`, `expose`, `scale`, `set image`
- `--dry-run=client -o yaml`로 YAML 뼈대 뽑기, `kubectl explain`
- 이 주의 목표는 YAML을 처음부터 치지 않는 습관이다

#### 2주 스케줄링과 설정
- 라벨·셀렉터, 테인트·톨러레이션, 노드 어피니티, nodeName
- 리소스 요청·제한, LimitRange, ResourceQuota
- DaemonSet, 정적 파드, 멀티 컨테이너 파드, init 컨테이너
- ConfigMap·Secret 주입, 롤링 업데이트·롤백, HPA

#### 3주 보안
- 인증서와 kubeconfig, 컨텍스트 전환
- RBAC: Role·ClusterRole·바인딩, `kubectl auth can-i`
- ServiceAccount와 토큰
- SecurityContext, Pod Security Standards
- NetworkPolicy. 보강하려는 보안 설정이 여기다

#### 4주 스토리지와 네트워킹
- PV·PVC·StorageClass, 동적 프로비저닝, 접근 모드
- 클러스터 네트워킹과 CNI, kube-proxy, CoreDNS로 이름 풀기
- Service 종류별 동작, Ingress, Gateway API(HTTPRoute)

#### 5주 클러스터 설치와 유지
- Multipass VM 세 대에 kubeadm으로 클러스터 직접 설치
- 버전 업그레이드 (컨트롤 플레인 다음 워커, drain·uncordon)
- etcd 스냅샷 백업과 복구
- Helm 차트 설치·값 덮어쓰기, Kustomize 오버레이
- CRD와 오퍼레이터가 무엇인지, 설치된 CRD 다루기

#### 6주 트러블슈팅
- 비중이 가장 크다. 5주에 만든 VM 클러스터를 일부러 망가뜨리고 고친다
- kubelet 중지, 정적 파드 매니페스트 오타, 잘못된 인증서 경로, CNI 누락
- 앱 장애: 이미지 이름, 셀렉터 불일치, 포트 불일치, 리소스 부족
- `journalctl -u kubelet`, `crictl`, 이벤트·로그 읽는 순서를 몸에 붙인다

#### 7주 모의 문제
- Killercoda CKA 시나리오를 시간 재고 푼다
- 약한 영역 다시 보기

#### 8주 killer.sh 2회
- killer.sh는 실제 시험보다 어렵게 나온다. 점수보다 풀이를 다시 따라 치는 데 시간을 쓴다
- 1회차 직후 틀린 것을 정리하고, 며칠 뒤 2회차를 본다
- 시험 예약. 감독관 프로그램(PSI) 사전 점검을 미리 해 둔다

## 5. 시험 요령

- 문제마다 컨텍스트가 다르다. 문제 첫 줄의 `kubectl config use-context` 명령을 반드시 먼저 친다
- `alias k=kubectl`과 자동완성을 시작하자마자 설정한다
- 배점이 낮고 오래 걸리는 문제는 표시해 두고 넘긴다
- 원격 데스크톱이라 복사·붙여넣기가 느리다. 문서에서 YAML을 통째로 가져오기보다 dry-run으로 뽑는 게 빠르다

## 6. 시험 뒤에 이어갈 것

쿠버네티스 보강 계획의 나머지다. 시험과 별도로 진행한다.
- 집 Windows 서버에 k3s 클러스터를 올리고 Cloudflare 터널로 공개 중인 서비스 하나를 옮긴다
- KEDA를 직접 붙여 오토스케일링을 운영 수준에서 돌려본다

## 7. 진행 기록

| 주차 | 한 일 | 막힌 것 |
|---|---|---|
| 1주 | | |
| 2주 | | |
| 3주 | | |
| 4주 | | |
| 5주 | | |
| 6주 | | |
| 7주 | | |
| 8주 | | |
