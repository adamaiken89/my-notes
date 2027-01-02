# AWS Cloud Practitioner

Study notes for AWS Cloud Practitioner: cloud concepts, core services, security, pricing, and architecture.

> Scope note: AWS prices, free-tier offers, service names, and certification details change. Verify time-sensitive
> facts against current AWS documentation and the official exam guide. Last reviewed: 2027-01-02.

## Cloud Computing Fundamentals

### NIST characteristics

- On-demand self-service
- Broad network access
- Resource pooling
- Rapid elasticity
- Measured service

### Deployment models

- **Private cloud**: dedicated to one organization.
- **Public cloud**: shared provider infrastructure (AWS, Azure, Google Cloud).
- **Hybrid cloud**: connected combination of private and public environments.

### Service models

- **IaaS**: rent infrastructure such as compute, storage, and networking (for example EC2).
- **PaaS**: manage applications without managing the underlying platform (for example Elastic Beanstalk).
- **SaaS**: consume a finished application (for example Gmail).

### Business benefits

- Trade upfront capital expense (CAPEX) for variable operating expense (OPEX).
- Benefit from economies of scale.
- Stop guessing capacity; scale with demand.
- Increase speed and agility.
- Go global quickly.
- Focus on applications instead of data-center operations.

### Shared responsibility model

- **AWS is responsible for security _of_ the cloud**: physical facilities, hardware, managed infrastructure, and the
  services AWS operates.
- **The customer is responsible for security _in_ the cloud**: data, identities and permissions, configuration,
  patching of guest systems, and encryption choices.
- Some areas are shared, such as awareness and training, configuration management, and patch management depending on the
  service model.

## Global Infrastructure

- **Region**: geographic area containing multiple Availability Zones.
- **Availability Zone (AZ)**: isolated group of data centers within a Region.
- **Edge location / point of presence**: used by services such as CloudFront and Route 53.
- **Local Zone**: extension of a Region closer to users.
- **Wavelength**: infrastructure at the edge of telecom 5G networks.
- **Outposts**: AWS hardware in a customer facility for hybrid workloads.

Choose a Region based on compliance, latency to users, available services, and cost.

Global services include IAM, Route 53, CloudFront, and WAF. Region-scoped examples include EC2, VPC, RDS, and DynamoDB.

## IAM and Identity

- **Root user**: complete account access; use only for tasks that require it, enable MFA, and avoid daily use.
- **IAM user**: long-term identity for a person or workload; can have console passwords or access keys.
- **IAM group**: collection of users; groups cannot contain other groups.
- **IAM role**: identity with temporary credentials; preferred for AWS services, cross-account access, and federated
  users.
- **Policy**: JSON document defining allowed or denied actions on resources.
- **Least privilege**: grant only the permissions required.
- **STS**: issues temporary credentials.
- **IAM Identity Center**: single sign-on and workforce access across AWS accounts and applications.
- **Cognito**: authentication and identity management for application users.

Example identity-based policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDescribeLoadBalancers",
      "Effect": "Allow",
      "Action": ["elasticloadbalancing:Describe*"],
      "Resource": "*"
    }
  ]
}
```

Notes:

- The policy language version is `2012-10-17`.
- Identity-based policies usually omit `Principal`; resource-based policies use `Principal`.
- JSON does not allow comments, so do not put `//` comments in a real policy.
- Explicit `Deny` overrides `Allow`.

Access methods: Management Console, AWS CLI, AWS SDKs, and CloudShell. CLI and SDK requests use access keys or
temporary credentials; prefer roles over long-lived keys.

## Compute

### EC2

- Virtual servers with configurable CPU, memory, storage, networking, and security groups.
- Instance types are grouped by use case: general purpose, compute optimized, memory optimized, storage optimized,
  accelerated computing.
- Bootstrapping can be done with user data.
- **Security group**: instance-level virtual firewall; stateful; allows only specified inbound traffic by default and
  allows all outbound traffic by default.
- SSH access from macOS/Linux/Windows 10+ or EC2 Instance Connect; Session Manager provides browser/CLI access without
  opening SSH ports.

### EC2 pricing

- **On-Demand**: pay by the hour/second with no long-term commitment.
- **Reserved Instances / Savings Plans**: commit for 1 or 3 years for lower cost.
- **Spot Instances**: spare capacity at a discount; can be interrupted.
- **Dedicated Hosts / Dedicated Instances**: physical isolation.
- **Capacity Reservations**: reserve capacity in a specific AZ.

### Containers and serverless compute

- **ECS**: run containers; can use EC2 capacity.
- **Fargate**: serverless container compute; no EC2 instances to manage.
- **ECR**: managed container image registry.
- **EKS**: managed Kubernetes.
- **Lambda**: serverless functions triggered by events; no servers to manage.
- **Batch**: managed batch processing for jobs.
- **Lightsail**: simplified compute for smaller workloads.
- **Elastic Beanstalk**: PaaS for deploying applications without managing infrastructure.
- **Auto Scaling + ELB**: scale instances and distribute traffic. ALB is Layer 7; NLB is Layer 4.

## Storage

### EBS

- Block storage volumes attached to EC2 in the same Availability Zone.
- Volumes can be snapshotted for backup and copied across Regions.
- **EC2 Instance Store**: temporary, physically attached storage; data is lost if the instance stops or host fails.

### S3

- Object storage with a globally unique bucket name and objects stored by key.
- Single-object limit is 5 TB; objects larger than 5 GB require multipart upload.
- Access control: block public access, bucket policies, IAM policies, and (legacy) ACLs.
- Versioning protects against accidental deletion and supports rollback.
- Replication: Cross-Region Replication (CRR) and Same-Region Replication (SRR).
- Encryption: server-side and client-side encryption options.
- Transfer acceleration uses edge locations for faster uploads.
- Storage classes include S3 Standard, Standard-IA, One Zone-IA, Intelligent-Tiering, Glacier options, and Express One
  Zone.

### File and hybrid storage

- **EFS**: managed shared file storage for Linux; mounts across EC2 instances and AZs.
- **FSx**: managed file systems for Windows (FSx for Windows File Server), Lustre, NetApp, and OpenZFS.
- **Storage Gateway**: hybrid integration for file, volume, and tape gateways.
- **Snow family**: physical devices for offline data migration and edge computing.

## Databases

- **RDS**: managed relational databases; handles patching, backups, and failover. Multi-AZ is for high availability;
  read replicas are for read scaling.
- **Aurora**: AWS-built, MySQL/PostgreSQL-compatible; serverless option available.
- **DynamoDB**: serverless NoSQL key-value/document database; DAX for caching; Global Tables for multi-Region.
- **Redshift**: managed columnar data warehouse for analytics (OLAP).
- **ElastiCache**: managed Redis/Memcached caching.
- **DocumentDB**: MongoDB-compatible document database.
- **Neptune**: graph database.
- **Timestream**: time-series database.
- **Athena**: query data in S3 with SQL.
- **Glue**: serverless ETL and data catalog.
- **EMR**: managed Hadoop/Spark big-data processing.
- **DMS**: database migration; supports homogeneous and heterogeneous migrations.
- **QuickSight**: business intelligence dashboards.

## Networking

### VPC

- A logically isolated network within a Region, divided into subnets across Availability Zones.
- Public subnets route to an Internet Gateway; private subnets use a NAT Gateway or NAT instance for outbound internet
  access.
- **Security group**: stateful, instance-level firewall.
- **Network ACL (NACL)**: stateless, subnet-level firewall with allow and deny rules.
- **VPC Flow Logs**: capture IP traffic information for VPCs, subnets, or network interfaces.
- **VPC peering**: connect two VPCs; not transitive.
- **VPC endpoint**: private access to supported AWS services. Gateway endpoints support S3 and DynamoDB; interface
  endpoints support most other services.
- **AWS PrivateLink**: private connectivity to services across VPCs/accounts.
- **Site-to-Site VPN**: encrypted connection over the public internet.
- **Direct Connect**: dedicated private physical connection.
- **Transit Gateway**: hub connecting many VPCs and on-premises networks.

### Edge and DNS

- **Route 53**: managed DNS; routing policies include simple, weighted, latency, failover, geolocation, and multivalue.
- **CloudFront**: content delivery network (CDN); caches content at edge locations; use Origin Access Control for S3
  origins.
- **Global Accelerator**: routes TCP/UDP traffic through AWS edge locations without caching.
- **S3 Transfer Acceleration**: faster S3 uploads/downloads through edge locations.
- **WAF**: Layer 7 firewall for CloudFront, ALB, API Gateway, and AppSync.
- **Shield**: DDoS protection; Shield Standard is included, Shield Advanced adds enhanced protections and support.

## Integration and Management

- **SQS**: managed message queues; decouples producers and consumers.
- **SNS**: publish/subscribe notifications.
- **EventBridge**: event bus and event-driven automation.
- **Kinesis**: real-time data streaming.
- **Amazon MQ**: managed message broker for existing protocols such as AMQP and MQTT.
- **Step Functions**: serverless workflow orchestration.
- **CloudFormation**: infrastructure as code using templates.
- **CDK**: define infrastructure in programming languages and synthesize CloudFormation.
- **Systems Manager**: manage EC2 and on-premises systems; includes Session Manager and Parameter Store.
- **CloudWatch**: metrics, logs, alarms, and dashboards.
- **CloudTrail**: audit logs of AWS API activity.
- **AWS Config**: track resource configuration changes and compliance.
- **Trusted Advisor**: recommendations for cost, security, performance, and limits.
- **AWS Health Dashboard**: service health and account-specific events.
- **AWS Organizations**: centralized account management, consolidated billing, and service control policies (SCPs).
- **Control Tower**: set up and govern multi-account environments.
- **RAM**: share resources across accounts.

## Security and Compliance

- **GuardDuty**: threat detection using AWS logs and machine learning.
- **Inspector**: vulnerability assessment for workloads and container images.
- **Macie**: discover and classify sensitive data such as PII in S3.
- **Security Hub**: central security findings and posture view across accounts.
- **Detective**: investigate security findings and activity.
- **KMS**: managed encryption keys; supports customer-managed and AWS-managed keys.
- **CloudHSM**: dedicated hardware security modules for key management.
- **ACM**: provision and manage SSL/TLS certificates.
- **Secrets Manager**: store and rotate secrets such as database credentials.
- **Artifact**: access AWS compliance reports and agreements.
- **Network Firewall**: managed network firewall for VPC traffic.
- **Firewall Manager**: centrally manage firewall rules across accounts.

AWS publishes a penetration testing policy; check the current policy before testing. Unauthorized testing is not
allowed.

## AI and Application Services

- **Rekognition**: image and video analysis.
- **Transcribe**: speech-to-text.
- **Polly**: text-to-speech.
- **Translate**: language translation.
- **Comprehend**: natural-language processing.
- **Lex**: conversational interfaces/chatbots.
- **Textract**: document text and data extraction.
- **Kendra**: intelligent enterprise search.
- **Personalize**: real-time recommendations.
- **SageMaker**: build, train, and deploy machine-learning models.
- **Bedrock**: managed foundation-model access.
- **AppSync**: managed GraphQL APIs with real-time data sync.
- **Amplify**: application development platform.
- **IoT Core**: connect IoT devices to AWS.
- **WorkSpaces / AppStream 2.0**: virtual desktops and streaming applications.

## Pricing, Billing, and Support

### Pricing fundamentals

- Pay for what you use.
- Pay less when you reserve capacity or commit to usage.
- Pay less as usage grows due to economies of scale.
- Common cost drivers: compute time, storage amount, and outbound data transfer.
- The AWS Pricing Calculator estimates costs before deployment.

### Cost management tools

- **Billing dashboard**: account-level cost summary.
- **Cost Explorer**: analyze and visualize spending.
- **AWS Budgets**: alerts and actions when spending or usage crosses thresholds.
- **Cost and Usage Reports**: detailed billing reports.
- **Cost Allocation Tags**: AWS-generated tags (prefix `aws:`) and user-defined tags (prefix `user:`).
- **Savings Plans**: flexible pricing commitments; compare with Reserved Instances before choosing.
- **Consolidated Billing**: combine accounts in AWS Organizations for aggregated billing and volume discounts.

Free-tier offers and credits are time-limited and change over time; verify current terms on AWS.

Support plans vary in response times and features; check the current AWS Support plan documentation. AWS Trusted
Advisor and Support Center are common exam topics.

## Well-Architected Framework and Cloud Adoption

### Well-Architected pillars

1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability

### Cloud Adoption Framework (CAF) perspectives

1. Business
2. People
3. Governance
4. Platform
5. Security
6. Operations

### CAF domains

- Technology
- Process
- Organization
- Product

## Quick Comparisons

- **Security group vs NACL**: stateful vs stateless; instance vs subnet; allow-only vs allow/deny.
- **RDS Multi-AZ vs read replica**: failover/availability vs read scaling.
- **CloudFront vs Global Accelerator**: caching/CDN vs TCP/UDP acceleration without caching.
- **S3 vs EBS vs EFS**: object storage vs block storage vs shared file storage.
- **IAM user vs role**: long-term identity vs temporary credentials.
- **SQS vs SNS vs EventBridge**: queue vs pub/sub vs event bus.
