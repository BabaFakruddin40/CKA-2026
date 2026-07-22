# CKA / SRE / DevOps Interview Questions and Answers

## Kubernetes

### 1) DaemonSet vs Deployment vs StatefulSet: what is the real difference in real use cases?
- Deployment: Stateless apps with interchangeable pods and rolling updates (web APIs, frontend, workers).
- StatefulSet: Stateful apps that need stable identity, ordered rollout, and stable storage (databases, Kafka, ZooKeeper).
- DaemonSet: One (or more) pod per node for node-level agents (logging, monitoring, CNI, security).

### 2) When should you choose a StatefulSet over a Deployment?
Choose StatefulSet when the workload needs:
- Stable pod names and network identity.
- Persistent per-replica storage that survives pod restart.
- Ordered startup/shutdown and controlled rolling behavior.
Examples: PostgreSQL replicas, Cassandra, RabbitMQ clusters.

### 3) Can Deployments use persistent volumes? How does this differ from StatefulSets?
Yes, Deployments can mount PVCs, but identity and storage mapping are not per-replica deterministic by default.
- Deployment: Pods are replaceable and can attach shared or dynamically bound PVCs depending on design.
- StatefulSet: Each replica gets its own stable PVC via volumeClaimTemplates, tightly bound to pod ordinal.

### 4) Why might a StatefulSet pod fail after being rescheduled to another Availability Zone?
Most often because the volume is zonal:
- EBS-backed PV was created in AZ-A.
- Pod rescheduled to node in AZ-B.
- Attach/mount fails due to zone mismatch.

### 5) How do PVs and PVCs behave across zones in EKS (and Kubernetes in general)?
- PVC requests storage; PV provides storage.
- Binding is logical, but actual volume locality matters.
- For zonal storage classes (like AWS EBS), volume attaches only within same AZ.
- Multi-AZ HA needs either:
  - Topology-aware scheduling to keep pod in same AZ as volume.
  - Multi-writer/network storage (for supported workloads), or replication at app layer.

### 6) What is a DaemonSet, and when is it the right choice?
A controller that ensures a pod runs on all matching nodes (or a selected subset). Use it for node-scoped services:
- Log shippers (Fluent Bit).
- Node exporters.
- Security/EDR agents.
- CSI/CNI node components.

### 7) Need more than one pod per node: what are alternatives to DaemonSets?
- Deployment with anti-affinity/topology spread and tuned replica count.
- StatefulSet for ordered/stateful multi-replica workloads.
- Multiple DaemonSets for different functions, or DaemonSet plus sidecars where needed.

### 8) What is a Pod Disruption Budget (PDB), and why does it matter?
PDB limits voluntary disruptions so availability is preserved during node drains/upgrades.
- Example: minAvailable: 2 prevents evicting too many replicas at once.
- Protects HA during maintenance but does not stop involuntary failures.

### 9) How do you manage certificate rotation in on-prem Kubernetes clusters?
- Use kubeadm certs renew or your PKI automation.
- Rotate API server, etcd, kubelet client/server certs before expiry.
- Automate checks and alert on expiry windows.
- Restart/control-plane components in planned sequence and validate cluster health.

### 10) What challenges arise in multi-node, multi-AZ Kubernetes environments?
- Storage locality and volume attach constraints.
- Cross-AZ latency and egress cost.
- Uneven scheduling and noisy neighbors.
- More complex failure domains and blast-radius planning.
- Network policy, DNS, and service discovery complexity at scale.

### 11) How does the Kubernetes scheduler decide pod placement?
Scheduler filters then scores nodes using:
- Hard constraints: resource requests, taints/tolerations, node selectors, required affinity.
- Soft preferences: preferred affinity, topology spread, scoring plugins.
- It picks the highest-scoring feasible node and binds the pod.

### 12) What happens when a StatefulSet pod cannot mount its volume after moving to another node?
Pod stays Pending/ContainerCreating with attach/mount errors. Recovery options:
- Reschedule to a node in correct AZ.
- Fix CSI/permissions/attach limits.
- In disaster scenarios, restore volume/snapshot in target AZ and rebind carefully.

## Terraform

### 1) What common challenges have you faced with Terraform?
- State conflicts and locking issues.
- Drift from manual console changes.
- Large module sprawl and inconsistent standards.
- Secret handling mistakes.
- Provider/version upgrade breakages.

### 2) How do you manage and protect Terraform state files?
- Use remote backend (S3 + DynamoDB lock, Terraform Cloud, etc.).
- Encrypt at rest and in transit.
- Strict IAM least privilege.
- Versioning and backup enabled.
- Separate states per environment and critical boundary.

### 3) How do you detect and fix configuration drift?
- Run scheduled terraform plan in CI.
- Alert on non-empty plans.
- Import legitimate external resources back to code.
- Remove unauthorized manual changes and re-apply.

### 4) What is your approach to managing secrets securely in Terraform?
- Never hardcode secrets in tf files or VCS.
- Pull from secret manager (AWS Secrets Manager, Vault, SSM).
- Mark variables/outputs as sensitive.
- Restrict state access because secrets may still appear there.

### 5) Why is a remote backend considered a best practice?
- Shared source of truth for teams.
- State locking prevents concurrent corruption.
- Better security controls, auditability, and backup.
- Required for reliable automation in CI/CD.

## AWS and Networking

### 1) What are different ways to deploy NGINX on AWS?
- EC2 with systemd or Docker.
- ECS/Fargate service behind ALB/NLB.
- EKS Deployment/Ingress controller.
- As reverse proxy, static web server, or API gateway layer.

### 2) What are the prerequisites for VPC peering?
- Non-overlapping CIDR ranges.
- Route table updates on both sides.
- Security group/NACL rules allowing traffic.
- DNS resolution settings adjusted if private DNS needed.

### 3) What issues arise with overlapping CIDR blocks?
- Ambiguous routing and failed peering.
- Hard-to-manage NAT/proxy workarounds.
- Operational risk and troubleshooting complexity.

### 4) How do you enable communication between overlapping VPCs?
- Preferred: re-IP one VPC to eliminate overlap.
- If not possible: use Transit Gateway plus NAT/proxy translation pattern, PrivateLink, or app-layer proxies.

### 5) What is a Transit Gateway, and how does it simplify VPC connectivity?
A regional hub that connects many VPCs/on-prem links in hub-and-spoke form.
- Reduces full-mesh peering complexity.
- Centralizes route/domain segmentation and scale management.

### 6) How can a jump/bastion host help in complex network setups?
- Controlled entry point to private subnets.
- Tight IAM and audit trail for admin access.
- Reduces direct exposure of internal workloads.

### 7) Can you explain transitive routing between multiple VPCs?
- VPC peering is non-transitive by design.
- If A peers with B and B peers with C, A cannot reach C through B.
- Use Transit Gateway (or equivalent routing hub) for transitive connectivity.

## CI/CD - GitHub Actions

### 1) Which CI/CD tools have you used in production?
Typical stack: GitHub Actions, Jenkins, Argo CD, SonarQube, Docker, Trivy, and artifact registries.

### 2) How do you integrate SonarQube, Docker, and Trivy into pipelines?
- Build/test stage.
- SonarQube scan with quality gate enforcement.
- Docker image build and tag.
- Trivy scan (filesystem and image) with severity threshold gates.
- Push only if gates pass; then deploy.

### 3) How do you trigger a GitHub Actions workflow across repositories?
- Use repository_dispatch API from source repo to target repo.
- Or call workflow_dispatch on target workflow via GitHub token/app credentials.

### 4) What is repository_dispatch, and when would you use it?
A custom event to trigger workflows in another repo (or same repo) with payload.
Use when one repo's event should orchestrate pipeline in another repo.

### 5) How would you trigger a pipeline in Repo A based on changes in Repo B?
- Repo B workflow on push creates repository_dispatch to Repo A.
- Repo A workflow listens on repository_dispatch.types and runs deployment/build logic.
- Secure using fine-grained PAT or GitHub App token.

## 1. Core SRE Governance and Leadership

### Q1: Culture and Organizational Structure
Question: The architecture chart states "DevOps is a process, not a role." How do you structure an engineering organization around this principle while leading Platform Engineering, Cloud Infrastructure, and SRE teams?

Answer:
- Shared ownership model: product teams own service operation; platform/cloud/sre teams provide paved roads and governance.
- Platform Engineering owns internal developer platform, golden paths, templates, and self-service.
- Cloud Infrastructure owns landing zones, IAM baselines, network foundations, and cloud guardrails.
- SRE owns reliability frameworks: SLOs, incident response, resilience standards, and production readiness reviews.
- Engagement model: consultative or temporary embedding, then hand back full run ownership to product teams.

### Q2: Error Budget Management
Question: If a team burns 100% of error budget mid-quarter while rushing a critical feature, what policy do you enforce?

Answer:
- Enforce pre-agreed error-budget policy.
- Freeze non-critical releases for that service.
- Shift capacity to reliability improvements and defect reduction.
- Allow executive-approved emergency override only with explicit risk acceptance.
- Track recovery plan with dated actions and restore release velocity only after budget trend improves.

### Q3: SLA vs SLO vs SLI Negotiation
Question: How do you negotiate realistic SLAs, define meaningful SLOs, and select accurate SLIs?

Answer:
- Start from critical user journeys, not infra-only signals.
- Define SLIs that reflect user experience (availability, latency, correctness).
- Set internal SLO tighter than external SLA to create buffer.
- Explain cost curve of higher nines and align target by business criticality tier.

## 2. Observability and Telemetry Strategy

### Q1: OpenTelemetry Architecture Design
Question: How do you design unified observability with OTel across Prometheus, EFK/FEK, and Jaeger?

Answer:
- Standardize instrumentation with OTel SDK and semantic conventions.
- Use OTel Collector as agent and gateway tiers.
- Route metrics to Prometheus/long-term TSDB.
- Route logs to Fluent Bit/Logstash into Elasticsearch.
- Route traces to Jaeger/Tempo with W3C trace context.

### Q2: Cost Optimization and Telemetry Management
Question: How do you control observability cost while keeping actionable telemetry?

Answer:
- Tail-based sampling: keep errors/high latency at 100%, sample healthy traffic.
- Tiered retention: short hot retention, long cheap object storage archive.
- Reduce cardinality via label governance and relabeling/drop rules.
- Use dashboard and alert reviews to delete unused signals.

### Q3: Alert Fatigue and On-Call Health
Question: How do you avoid alert fatigue while preserving fast response for critical incidents?

Answer:
- Alert on symptoms (SLO burn, error rate) before noisy causes.
- Use multi-window, multi-burn-rate alerts.
- Define severity routing: page only actionable P1/P2, ticket P3/P4.
- Require runbooks and tune alerts based on post-incident feedback.

## 3. Infrastructure, Cloud and Automation Leadership

### Q1: IaC Compliance and Drift Control
Question: How do you enforce compliance, security scanning, and drift detection for Terraform/Pulumi in multi-cloud?

Answer:
- All infra changes through PR-based pipelines.
- Security scans (tfsec/checkov/terrascan) plus policy as code (OPA/Sentinel).
- Scheduled drift checks with plan/reconcile jobs.
- IAM restrictions to block direct manual production changes.

### Q2: Cloud vs Platform/SRE Boundaries
Question: How do you create clear boundaries and collaboration between Cloud Engineers and Platform/SRE?

Answer:
- Define ownership contracts and interfaces.
- Cloud team owns base infra modules and guardrails.
- Platform team builds IDP/self-service on top of approved modules.
- SRE defines and audits operational readiness and reliability controls.
- Measure handoff quality with SLAs and platform adoption metrics.

## 4. Delivery Pipelines and Container Orchestration

### Q1: GitOps and Deployment Safety
Question: How do you adopt GitOps with Argo CD and canary/blue-green safely?

Answer:
- Git is source of truth; Argo CD reconciles desired state.
- Progressive delivery via Argo Rollouts with metric gates.
- Automatic rollback on SLO or health regression.
- Pull-based deployment avoids exposing cluster creds to external runners.

### Q2: Kubernetes Multi-Tenant Guardrails
Question: What policies do you enforce for HA and tenant security?

Answer:
- ResourceQuotas, LimitRanges, mandatory requests/limits.
- PDBs and topology spread across zones.
- Default-deny network policies with explicit allow rules.
- Admission controls (Kyverno/Gatekeeper) for pod security baselines.

## 5. Behavioral and Management Scenarios

### Q1: Measuring and Reducing Toil
Question: How do you keep toil under 50% and prioritize reduction?

Answer:
- Define toil characteristics clearly and measure weekly.
- Label and track toil work in backlog and incident follow-ups.
- Reserve fixed sprint capacity for automation.
- Prioritize by ROI: hours saved, risk reduced, frequency.

### Q2: Blameless Post-Mortems
Question: How do you run post-mortems that are blameless but action-oriented?

Answer:
- Build factual timeline from telemetry and change history.
- Analyze systemic causes with 5 Whys.
- Assign concrete actions with owner, due date, and verification metric.
- Review open actions in leadership cadence until closure.

### Q3: Hiring and Skill Balance
Question: How do you evaluate SRE vs Cloud vs Platform candidates?

Answer:
- Use role-specific scorecards:
  - SRE: reliability engineering, incident debugging, observability, coding.
  - Platform: product mindset for internal platform, API design, automation.
  - Cloud: networking/IAM/infrastructure depth and provider architecture.
- Use practical scenarios and troubleshooting labs, not theory-only interviews.
