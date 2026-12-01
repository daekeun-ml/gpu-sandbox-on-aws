[한국어](README.md) | **English**

# GPU Sandbox on AWS

This AWS lab runs model-generated GPU kernels in sandboxes separate from the training node. During GRPO training, the reward reflects whether a kernel produces the correct output and how fast it runs compared with the reference implementation.

[Quickstart](#getting-started) | [Guidebook](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/) | [Replay demo](https://dohbsn4kn34ya.cloudfront.net/?lang=en) | [Scripts](SCRIPTS.en.md) | [Troubleshooting](TROUBLESHOOTING.en.md)

<a href="docs/images/figures/index--aws-architecture.en.svg">
  <picture>
    <source media="(max-width: 544px)" srcset="docs/images/figures/index--aws-architecture-compact.en.svg">
    <img src="docs/images/figures/index--aws-architecture.en.svg" alt="A trains and grades on EC2. B1 trains on HyperPod and grades on EC2. In B2 the system CPU worker, training GPU worker and two grading GPU workers all run on HyperPod.">
  </picture>
</a>

In scenarios A and B1, you connect to the EKS API through an SSM tunnel. In B2, all workers run on SageMaker HyperPod and you connect to the EKS API directly. [B2 architecture and hands-on guide](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/scenarios/b/b2/)

<details>
<summary><b>How kernel grading determines the training reward</b></summary>

The training node sends a generated kernel to the selected sandbox pool. The trainer keeps the pool version fixed while grading the answers generated for one prompt. The sandbox returns correctness and speedup, which the trainer uses to calculate the reward.

![Kernel code flows from the trainer to a sandbox pool, and correctness and speedup flow back. GPU grading uses gVisor or Kata with QEMU. The CPU exercise can use Kata with Cloud Hypervisor.](docs/images/figures/index--what-we-build.en.svg)

</details>

| Goal | Start here |
|---|---|
| Understand how execution and training fit together | [Beginner guide](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/beginner/) |
| Grade code on your computer | [Local exercise](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/beginner/05_hands_on/) (no AWS account or GPU needed) |
| Compare runtimes on AWS | [CPU-only exercise](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/scenarios/c/) (billed) |
| Connect GPU grading to training | [Hands-on overview](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/), starting with A |

## Architecture

- **Scenario A:** Separate EC2 GPU nodes for model training and code grading
- **Scenario B1:** Model training on SageMaker HyperPod and code grading in EC2 sandboxes
- **Scenario B2:** System, training and grading workers all on HyperPod
- **Scenario C:** Grading prepared submissions and switching pool versions in CPU sandboxes

Scenarios A, B1 and C use the CDK to deploy an EKS cluster with a private API endpoint. In B2, one CloudFormation stack creates the EKS cluster and the HyperPod workers together.

### Scenario A: EC2 GPU (default)

![Scenario A: the private EKS API reached through the SSM tunnel, and a trainer on g5.2xlarge sending kernel code to gVisor pools on two g5.xlarge nodes](docs/images/architecture/scenario-a.drawio.png)

The training node downloads the model weights from Hugging Face Hub through the NAT gateway.

<details>
<summary><b>Scenario B1 (HyperPod training, EC2 grading)</b></summary>

![Scenario B1: the trainer on a HyperPod instance group and the gVisor pools on EC2 nodes](docs/images/architecture/scenario-b1.drawio.png)

The HyperPod training worker (`ml.g5.2xlarge`) runs lifecycle scripts from S3 at startup. The EC2 gVisor pool grades submissions as in scenario A.

</details>

<details>
<summary><b>Scenario B2 (HyperPod training and grading)</b></summary>

![Amazon EKS schedules pods on the HyperPod system, trainer and sandbox instance groups](diagrams/scenario-b2.drawio.png?layout=aws)

EKS schedules the training job. The `trainer` worker sends code to the `sandbox` group for grading. During the benchmark, the CPU worker in `system` also sends requests to that pool.

[B2 hands-on](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/scenarios/b/b2/), [Earlier worker overview](diagrams/variants/b2-worker-overview/scenario-b2.drawio.png)

</details>

<details>
<summary><b>Scenario C (CPU only)</b></summary>

![Scenario C: CPU pools of three runtimes on one c8i.2xlarge, no GPU](docs/images/architecture/scenario-c.drawio.png)

The grading pools for all three runtimes share one `c8i.2xlarge` instance. The `simulate` Job on a system node submits the prepared test cases in place of a trainer.

</details>

### Request path

- **Pool selection:** The trainer reads the runtime and version from a snapshot of the `sandbox-routing` ConfigMap.
- **Batch grading:** Rewards for a batch use grading results from a single pool.
- **Request delivery:** The trainer resolves the headless Service through CoreDNS and sends `POST /v1/evaluate` directly to a `Ready` pod. On a `503` from a busy pod, it retries another pod.
- **Authentication:** The trainer sends a projected ServiceAccount token with audience `gpu-sandbox`. The sandbox pod verifies the token offline using the JWKS.
- **Network access:** The `sandbox` namespace denies traffic by default. Only pods labelled `gpusandbox/client=true` in the `rl-trainer` namespace can connect.

<details>
<summary><b>When a pool switch triggers regrading</b></summary>

- **New submissions after a switch to v2:** Grade new submissions on v2 and regrade any submissions in the same batch with cached results from the previous pool.
- **All results cached from one pool:** Reuse the results without contacting the sandbox, even after a switch.
- **Repeated switches within a batch:** On the third batch request, send all submissions that need sandbox grading to one pool.

</details>

The [hands-on overview](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/) covers node groups and namespaces. The [production architecture](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/production/00_architecture/) covers Karpenter NodePools, the sandbox gateway and veRL on KubeRay. [Diagram sources (.drawio)](diagrams/)

## Getting started

Clone the project and run the quickstart script. Choose your scenario from the menu. The script shows each command before it runs. Press Enter to run it or type `q` to stop.

```bash
git clone https://github.com/daekeun-ml/gpu-sandbox-on-aws.git
cd gpu-sandbox-on-aws
./scripts/quickstart.sh
```

**AWS lab prerequisites**

- **Account:** Sign in to the lab account with the AWS CLI
- **All scenarios:** Bash, Python 3, `jq`, `kubectl`, Helm and Docker Buildx
- **Scenarios A, B1 and C:** Also install uv, Node.js, the AWS CDK CLI and the Session Manager plugin
- **Scenario B2:** Bash 4 or newer

| Scenario | What you run | Start the walkthrough |
|---|---|---|
| C (CPU only) | Verify three CPU grading runtimes and switch pools during a simulation. | `./scripts/quickstart.sh C` |
| A (EC2 GPUs) | Grade code on EC2 and run five GRPO training steps. | `./scripts/quickstart.sh A` |
| B1 (HyperPod training, EC2 grading) | Run one training step on HyperPod with EC2 graders. | `./scripts/quickstart.sh B1` |
| B2 (all workers on HyperPod) | Train and grade on HyperPod, then benchmark 32 requests each from the system and training nodes. | `./scripts/quickstart.sh B2` |

To try CPU grading without an AWS account, install [uv](https://docs.astral.sh/uv/) and choose `local` from the menu. Look for `PASSED` at the end.

For example, the complete B2 workflow is:

```bash
./scripts/quickstart.sh B2 plan    # list the steps
./scripts/quickstart.sh B2         # Enter runs the next step, q stops
./scripts/quickstart.sh B2 cleanup # remove compute after reviewing results
```

The `init` step checks the account and Region and creates `.quickstart/B2/config.env`. Set `AWS_PROFILE` before starting if you use a named profile. B2 defaults to `us-east-1`; the other scenarios default to `us-west-2`. Review the configuration and quotas before `infra` creates billable resources. To pick up later, run a named step. For example, after B2 training, `./scripts/quickstart.sh B2 bench` runs just the benchmark. When retrying `images`, the script reuses tags already present in ECR. Change `IMAGE_TAG` in the scenario configuration to rebuild after editing the code.

For A, B1 and C, `connect` asks you to keep the scenario's `tunnel` command open in another terminal, for example `./scripts/quickstart.sh C tunnel`. After C grades its first v1 batch, run `./scripts/quickstart.sh C switch` in a separate work terminal to switch to v2. B2 connects directly to the EKS API.

Run `cleanup` separately when finished. ECR images, logs and the dedicated B2 lifecycle bucket can still incur storage charges. [Cost estimates](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/concepts/04_platforms_and_instances/) and [how to check for remaining resources](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/cleanup/)

## Further reading

- **Isolation** Compare GPU access and node requirements in [gVisor and Kata](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/concepts/02_isolation_runtimes/).
- **Multi-turn grading** The [Agent Sandbox exercise](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/handson/extensions/multi_turn/) sends an episode's submissions to the same sandbox.
- **Production** See the [reference architecture](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/production/00_architecture/) and [security design](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/production/02_security/).

## Validation status

The AWS exercises verified EC2 GPU training (A), CPU grading and version switching (C), and GPU passthrough with Kata + QEMU. The Kata + Cloud Hypervisor CPU pool passed in scenario C. Its GPU experiment timed out while starting the VM. A one-step HyperPod B1 job scored 12 submissions on two EC2 gVisor sandboxes. Managed B2 completed one GRPO step and 64 benchmark evaluations with all workers on HyperPod. [Run records and measurement scope](https://daekeun-ml.github.io/gpu-sandbox-on-aws/en/reference/sources/#aws-run-record)

## License

Code and documentation are [MIT](LICENSE). Models and datasets have their own licenses.

This repository records the author's personal views and research. It does not represent official documentation or the position of the author's employer.
