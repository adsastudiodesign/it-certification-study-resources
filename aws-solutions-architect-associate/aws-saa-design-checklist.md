# AWS Solutions Architect – Associate Design Checklist

The SAA-C03 exam is a design exam: every question hands you a scenario and asks for the architecture that is secure, resilient, high-performing, or cost-optimised — usually with two plausible answers that differ on one of those four words. Work this checklist domain by domain, and tick a topic only when you can design with it, not just define it.

## Domain 1 — Design Secure Architectures

- [ ] IAM done properly: users, groups, roles, and policies; least privilege; temporary credentials over long-lived keys; IAM Access Analyzer and policy evaluation logic
- [ ] Multi-account strategy: AWS Organizations, service control policies (SCPs), and why account boundaries are a security control
- [ ] Federation and identity: IAM Identity Center, Cognito user pools vs identity pools, and when each fronts an application
- [ ] Encryption everywhere: KMS key types and rotation, envelope encryption, S3 default encryption and bucket policies, CloudHSM in outline
- [ ] Network security inside the VPC: security groups (stateful) vs network ACLs (stateless), VPC endpoints (gateway vs interface), PrivateLink, and keeping data off the public internet
- [ ] Edge and application protection: WAF, Shield, Secrets Manager vs Parameter Store, Certificate Manager
- [ ] Data protection choices: S3 Block Public Access, presigned URLs, versioning, MFA Delete, Object Lock for compliance retention

**Services to own in this domain:** IAM · Organizations · KMS · WAF · Shield · Secrets Manager · ACM · Cognito

## Domain 2 — Design Resilient Architectures

- [ ] Loose coupling as the default: SQS queues, SNS topics, EventBridge, and Step Functions — and which pattern fits which failure you are absorbing
- [ ] Scaling that survives load and loss: Auto Scaling groups across Availability Zones, target tracking vs step scaling, scheduled scaling
- [ ] Load balancing by layer and need: ALB vs NLB vs Gateway Load Balancer, health checks, cross-zone behaviour, connection draining
- [ ] Storage resilience: S3 storage classes and replication (CRR/SRR), EBS snapshots, EFS, and what "durability" each service actually promises
- [ ] Database resilience: RDS Multi-AZ vs read replicas (failover vs scaling — never confuse them), Aurora clusters and global databases, DynamoDB global tables and point-in-time recovery
- [ ] Disaster recovery patterns in cost order: backup and restore → pilot light → warm standby → multi-site active-active, matched to RTO and RPO
- [ ] Route 53 health checks and failover routing; CloudFront as an availability layer, not just a speed layer

**Services to own in this domain:** SQS · SNS · EventBridge · ASG · ELB · Route 53 · Aurora · DynamoDB

## Domain 3 — Design High-Performing Architectures

- [ ] Compute matched to workload: EC2 instance families, Lambda for event-driven work, containers on ECS/EKS and Fargate — and the operational cost of each choice
- [ ] Storage performance: EBS volume types (gp3, io2, throughput-optimised, cold), instance store vs EBS vs EFS vs FSx — latency, throughput, and shared access in one decision
- [ ] S3 performance patterns: transfer acceleration, multipart upload, CloudFront in front, and when S3 is the wrong store
- [ ] Database performance: read replicas for read scaling, ElastiCache (Redis vs Memcached) for caching, DynamoDB on-demand vs provisioned, DAX, and sharding as the last resort
- [ ] Network performance: placement groups, enhanced networking, Global Accelerator vs CloudFront (TCP/UDP and origin type decide), Direct Connect vs VPN for hybrid links
- [ ] Data and analytics shapes in outline: Kinesis streams vs Firehose, EMR, Athena, Redshift — ingest, process, query, warehouse
- [ ] Decoupling for throughput: queues as buffers, fan-out with SNS, and back-pressure thinking in every design

**Services to own in this domain:** EC2 · Lambda · ECS · EFS · FSx · ElastiCache · DAX · Global Accelerator

## Domain 4 — Design Cost-Optimised Architectures

- [ ] Right-sizing and pricing models: On-Demand, Reserved Instances, Savings Plans, Spot — and which workload shape each one rewards or punishes
- [ ] Storage economics: S3 lifecycle transitions and Intelligent-Tiering, Glacier tiers and retrieval times, EBS snapshot costs, deleting what nobody reads
- [ ] Compute economics: Lambda's pay-per-use line vs always-on instances, Auto Scaling as a cost control, Graviton price-performance in outline
- [ ] Database economics: RDS instance sizing and storage autoscaling, Aurora Serverless, DynamoDB on-demand vs provisioned against a real traffic shape
- [ ] Network economics: data-transfer cost traps — cross-AZ and internet egress, NAT gateway hourly + per-GB charges, VPC endpoints as a cost answer as well as a security one
- [ ] Visibility and governance: Cost Explorer, AWS Budgets, cost allocation tags, Trusted Advisor checks, and CUR in outline
- [ ] The exam habit: when two designs both work, price the data transfer and the idle hours first — that is where the cheaper answer hides

**Services to own in this domain:** Cost Explorer · Budgets · Trusted Advisor · S3 Intelligent-Tiering · Savings Plans

## The Well-Architected quick pass

Before you settle any design, run the six pillars as questions:

| Pillar | The question to ask |
|---|---|
| Operational excellence | Can we run, monitor, and improve this with small, reversible changes? |
| Security | Who can do what, is it encrypted, and can we prove it? |
| Reliability | What fails, what does the user notice, and how does it recover? |
| Performance efficiency | Is each resource the right type and size for the actual load? |
| Cost optimisation | What are we paying for that nobody uses? |
| Sustainability | Are we running capacity the workload never touches? |

---

*This checklist is part of the free study resources from **Mastering Careers & Skills**, drawn from the structure of our complete book **AWS Certified Solutions Architect – Associate (SAA-C03) Exam Prep — The Complete SAA-C03 Course** — all four domains and every task statement taught in full, with explained practice questions and full practice tests. **Read Chapter 1 free:** https://careersskillsbooks.com/book/aws-solutions-architect-associate/*

*An independent study resource. Not affiliated with, sponsored by, or endorsed by Amazon or Amazon Web Services.*
