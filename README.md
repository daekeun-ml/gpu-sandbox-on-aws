**한국어** | [English](README.en.md)

# GPU Sandbox on AWS

모델이 작성한 GPU 커널을 학습 노드와 분리된 샌드박스에서 실행하는 AWS 실습입니다. GRPO 학습에서는 커널의 실행 결과가 정확한지, 기준 구현보다 얼마나 빠른지를 보상에 반영합니다.

[빠른 시작](#시작하기) | [가이드북](https://daekeun-ml.github.io/gpu-sandbox-on-aws/) | [리플레이 데모](https://dohbsn4kn34ya.cloudfront.net/) | [스크립트](SCRIPTS.md) | [문제 해결](TROUBLESHOOTING.md)

<a href="docs/images/figures/index--aws-architecture.ko.svg">
  <picture>
    <source media="(max-width: 544px)" srcset="docs/images/figures/index--aws-architecture-compact.ko.svg">
    <img src="docs/images/figures/index--aws-architecture.ko.svg" alt="A는 EC2에서 학습과 채점을 하고, B1은 HyperPod에서 학습하고 EC2에서 채점합니다. B2는 시스템 CPU와 학습용 및 채점용 GPU를 모두 HyperPod에 배치합니다.">
  </picture>
</a>

시나리오 A와 B1에서는 SSM 터널로 EKS API에 접속합니다. 모든 워커를 SageMaker HyperPod에서 운영하는 B2에서는 EKS API에 직접 접속합니다. [B2 구성도와 실습](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/scenarios/b/b2/)

<details>
<summary><b>커널 채점과 학습 보상 계산</b></summary>

학습 노드는 모델이 생성한 커널을 지정된 샌드박스 pool로 전송합니다. 같은 프롬프트에서 나온 답안은 모두 한 버전의 pool에서 채점합니다. 샌드박스가 정확도와 기준 구현 대비 속도 향상 배수를 반환하면 트레이너가 학습 보상을 계산합니다.

![학습 노드가 샌드박스 pool에 커널 코드를 보내고 정확도와 속도 향상 값을 받는 흐름. 그림의 gVisor와 Kata + QEMU는 GPU에서, Kata + Cloud Hypervisor는 CPU에서 채점합니다.](docs/images/figures/index--what-we-build.ko.svg)

</details>

| 하고 싶은 일 | 어디서 시작할까요? |
|---|---|
| 샌드박스와 학습의 관계 이해하기 | [초심자 가이드](https://daekeun-ml.github.io/gpu-sandbox-on-aws/beginner/) |
| 내 PC에서 채점해 보기 | [로컬 실습](https://daekeun-ml.github.io/gpu-sandbox-on-aws/beginner/05_hands_on/) (AWS 계정과 GPU 불필요) |
| AWS에서 런타임 비교하기 | [CPU 전용 핸즈온](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/scenarios/c/) (과금 발생) |
| GPU 채점과 모델 학습 연결하기 | [핸즈온 전체 흐름](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/) (시나리오 A부터) |

## 아키텍처

- **시나리오 A:** 모델 학습과 코드 채점에 서로 다른 EC2 GPU 노드 사용
- **시나리오 B1:** SageMaker HyperPod에서 모델 학습, EC2 샌드박스에서 코드 채점
- **시나리오 B2:** 시스템, 학습, 채점 워커를 모두 HyperPod에서 운영
- **시나리오 C:** CPU 샌드박스에서 미리 준비한 답안 채점 및 pool 버전 교체

시나리오 A, B1, C에서는 CDK로 EKS 클러스터를 배포하며 EKS API 엔드포인트는 프라이빗입니다. B2에서는 CloudFormation 스택 하나로 EKS 클러스터와 HyperPod 워커를 함께 생성합니다.

### 시나리오 A: EC2 GPU (기본)

![시나리오 A에서 SSM 터널로 프라이빗 EKS API에 접속합니다. g5.2xlarge의 trainer는 g5.xlarge 인스턴스 2개로 구성한 gVisor pool에 커널 코드를 보냅니다.](docs/images/architecture/scenario-a.drawio.png)

학습 노드는 NAT 게이트웨이를 거쳐 Hugging Face Hub에서 모델 가중치를 다운로드합니다.

<details>
<summary><b>시나리오 B1 (HyperPod 학습, EC2 채점)</b></summary>

![시나리오 B1의 trainer는 HyperPod 인스턴스 그룹에서, gVisor pool은 EC2 노드에서 실행됩니다.](docs/images/architecture/scenario-b1.drawio.png)

HyperPod 학습 워커(`ml.g5.2xlarge`)는 시작할 때 S3의 lifecycle 스크립트를 실행합니다. 채점에는 시나리오 A와 같은 EC2 gVisor pool을 사용합니다.

</details>

<details>
<summary><b>시나리오 B2 (HyperPod 학습과 채점)</b></summary>

![Amazon EKS가 Pod를 배치하고 HyperPod의 system, trainer, sandbox 그룹이 실행하는 B2 구성도](diagrams/scenario-b2.drawio.png?layout=aws)

EKS가 학습 Job을 배치하면 `trainer` 그룹의 학습 노드가 `sandbox` 그룹으로 코드를 전송합니다. 벤치마크에서는 `system` 그룹의 CPU 워커도 같은 채점 pool에 요청을 보냅니다.

[B2 실습](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/scenarios/b/b2/), [이전 워커 개요 그림](diagrams/variants/b2-worker-overview/scenario-b2.drawio.png)

</details>

<details>
<summary><b>시나리오 C (CPU 전용)</b></summary>

![시나리오 C에서 c8i.2xlarge 인스턴스 하나에 세 런타임의 CPU pool을 배포합니다.](docs/images/architecture/scenario-c.drawio.png)

`c8i.2xlarge` 인스턴스 하나에서 세 런타임의 채점 pool을 실행합니다. 시스템 노드의 `simulate` Job이 trainer 대신 미리 준비한 테스트 코드(golden 코드)를 전송합니다.

</details>

### 요청 경로

- **pool 선택:** 트레이너가 `sandbox-routing` ConfigMap의 스냅샷에서 런타임과 버전 선택
- **배치 채점:** 보상 계산에 쓸 답안은 배치마다 하나의 pool에서 채점
- **요청 전송:** CoreDNS에서 headless Service의 `Ready` pod 주소를 조회해 `POST /v1/evaluate` 전송. 채점 중인 pod가 `503`을 반환하면 다른 pod로 재시도
- **요청 인증:** 트레이너가 `gpu-sandbox`를 대상으로 발급된 projected ServiceAccount 토큰을 첨부하고, 샌드박스 pod가 JWKS로 토큰을 오프라인 검증
- **접근 제어:** `sandbox` 네임스페이스의 기본 정책은 `default-deny`. `rl-trainer` 네임스페이스에서 `gpusandbox/client=true` 레이블이 있는 pod만 접속 허용

<details>
<summary><b>pool 버전 전환 시 재채점 기준</b></summary>

- **v2 전환 후 새 답안이 있는 경우:** 새 답안은 v2에서 채점. 같은 배치에 이전 pool에서 채점한 답안이 있으면 그 답안도 v2에서 재채점
- **모든 답안의 결과가 캐시에 있는 경우:** 결과가 모두 같은 pool에서 나왔으면 버전 전환 후에도 추가 요청 없이 재사용
- **한 배치를 채점하는 동안 버전이 여러 번 바뀐 경우:** 세 번째 배치 요청에서 채점 대상 답안 전체를 한 pool로 전송

</details>

노드 그룹과 네임스페이스는 [핸즈온 전체 흐름](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/)에서 확인하세요. Karpenter NodePool, sandbox gateway, veRL on KubeRay는 [운영 아키텍처](https://daekeun-ml.github.io/gpu-sandbox-on-aws/production/00_architecture/)에서 다룹니다. [아키텍처 그림 원본(.drawio)](diagrams/)

## 시작하기

실습 코드를 내려받고 빠른 시작 스크립트를 실행하세요. 메뉴에서 시나리오를 선택하면 스크립트가 단계별 명령을 보여 줍니다. Enter를 누르면 해당 명령을 실행하고 `q`를 입력하면 중단합니다.

```bash
git clone https://github.com/daekeun-ml/gpu-sandbox-on-aws.git
cd gpu-sandbox-on-aws
./scripts/quickstart.sh
```

**AWS 실습 준비 사항**

- **계정 로그인:** AWS CLI로 실습 계정에 로그인
- **공통 도구:** Bash, Python 3, `jq`, `kubectl`, Helm, Docker Buildx
- **시나리오 A, B1, C:** uv, Node.js, AWS CDK CLI, Session Manager 플러그인 추가 설치
- **시나리오 B2:** Bash 4 이상 필요

| 시나리오 | 무엇을 실행하나요? | 시작 명령 |
|---|---|---|
| C (CPU 전용) | CPU 런타임 세 개에서 채점을 확인하고 시뮬레이션 도중 pool을 교체합니다. | `./scripts/quickstart.sh C` |
| A (EC2 GPU) | EC2에서 코드를 채점하고 GRPO 학습을 5스텝 실행합니다. | `./scripts/quickstart.sh A` |
| B1 (HyperPod 학습, EC2 채점) | HyperPod에서 GRPO 학습을 한 스텝 실행하고 EC2에서 채점합니다. | `./scripts/quickstart.sh B1` |
| B2 (모든 워커가 HyperPod) | HyperPod에서 학습과 채점을 마친 뒤 시스템 노드와 학습 노드에서 채점 요청을 각각 32건 보내 성능을 측정합니다. | `./scripts/quickstart.sh B2` |

AWS 계정 없이 CPU 채점만 해보려면 [uv](https://docs.astral.sh/uv/)를 설치하고 메뉴에서 `local`을 고르세요. 마지막에 `PASSED`가 나오면 성공입니다.

예를 들어 B2를 고르면 아래 순서로 진행합니다.

```bash
./scripts/quickstart.sh B2 plan    # 단계 목록만 출력
./scripts/quickstart.sh B2         # 단계마다 Enter로 실행, q로 중단
./scripts/quickstart.sh B2 cleanup # 결과를 확인한 뒤 컴퓨트 리소스 삭제
```

첫 단계 `init`은 계정과 리전을 확인하고 설정 파일 `.quickstart/B2/config.env`를 생성합니다. AWS 프로필을 사용한다면 시작 전에 `AWS_PROFILE`을 설정하세요. 기본 리전은 B2가 `us-east-1`, 나머지는 `us-west-2`입니다. `infra`부터 비용이 발생하므로 그 전에 설정과 쿼터를 확인하세요.

중단한 실습을 이어가려면 명령 끝에 단계 이름을 지정하세요. 예를 들어 B2에서 학습을 마쳤다면 `./scripts/quickstart.sh B2 bench`로 벤치마크만 실행합니다. `images`를 다시 실행하면 ECR에 있는 태그를 재사용합니다. 코드를 바꿔 새 이미지를 빌드하려면 설정 파일의 `IMAGE_TAG`를 바꾸세요.

A, B1, C에서 `connect` 안내가 나오면 다른 터미널에서 같은 시나리오의 `tunnel` 명령을 실행하고 연결을 유지하세요. C라면 `./scripts/quickstart.sh C tunnel`입니다. C에서 v1의 첫 배치 채점 결과가 나오면 별도 터미널에서 `./scripts/quickstart.sh C switch`를 실행해 v2로 전환하세요. B2는 EKS API에 직접 접속합니다.

`cleanup`은 별도로 실행합니다. 정리 후에도 ECR 이미지, 로그, B2 전용 lifecycle 버킷을 보관하는 동안에는 비용이 발생합니다. [비용 추정](https://daekeun-ml.github.io/gpu-sandbox-on-aws/concepts/04_platforms_and_instances/)과 [남은 리소스 확인 방법](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/cleanup/)

## 더 살펴보기

- **격리 방식**　[gVisor와 Kata 비교](https://daekeun-ml.github.io/gpu-sandbox-on-aws/concepts/02_isolation_runtimes/)에서 GPU 연결 방식과 필요한 노드를 확인합니다.
- **Multi-turn 채점**　[Agent Sandbox 실습](https://daekeun-ml.github.io/gpu-sandbox-on-aws/handson/extensions/multi_turn/)은 한 에피소드의 여러 제출을 같은 샌드박스로 보냅니다.
- **운영 구성**　[운영 아키텍처](https://daekeun-ml.github.io/gpu-sandbox-on-aws/production/00_architecture/)와 [보안 설계](https://daekeun-ml.github.io/gpu-sandbox-on-aws/production/02_security/)에 배포 경계와 운영 고려사항이 있습니다.

## 검증 상태

AWS 실습 계정에서 시나리오 A의 EC2 GPU 학습, 시나리오 C의 CPU 채점과 버전 전환, Kata + QEMU의 GPU passthrough를 확인했습니다. Kata + Cloud Hypervisor는 C의 CPU pool에서 채점을 완료했습니다. GPU 구성에서는 제한 시간 안에 VM이 부팅되지 않았습니다.

시나리오 B1에서는 HyperPod에서 GRPO 한 스텝을 실행하는 동안 EC2 gVisor 샌드박스 2개가 제출 코드 12개를 채점했습니다. B2에서는 HyperPod 워커로 GRPO 한 스텝을 실행한 뒤 벤치마크 요청 64건을 처리했습니다. [실행 기록과 측정 범위](https://daekeun-ml.github.io/gpu-sandbox-on-aws/reference/sources/#aws-실행-기록)

## License

코드와 문서에는 [MIT 라이선스](LICENSE)를 적용합니다. 모델과 데이터셋은 각각의 라이선스를 따릅니다.

저자가 직접 조사하고 판단한 내용을 정리했습니다. 소속 회사의 공식 문서나 입장을 대변하지 않습니다.
