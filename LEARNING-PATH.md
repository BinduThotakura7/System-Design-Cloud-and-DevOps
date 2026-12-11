# 05-system-design-cloud-devops — ordered learning path

Open each numbered topic folder and its README. Check off the concepts in sequence. Add actual code and tests only when practicing. ResolveAI development runs alongside study.

## 11-system-design/

### [01-oop-design/](11-system-design/01-oop-design/README.md)

- [ ] 01. Objects and responsibilities
- [ ] 02. Encapsulation
- [ ] 03. Composition
- [ ] 04. Interfaces

### [02-solid/](11-system-design/02-solid/README.md)

- [ ] 01. Single responsibility
- [ ] 02. Open closed
- [ ] 03. Liskov
- [ ] 04. Interface segregation
- [ ] 05. Dependency inversion

### [03-dry-kiss-yagni/](11-system-design/03-dry-kiss-yagni/README.md)

- [ ] 01. Duplication
- [ ] 02. Simplicity
- [ ] 03. Avoid speculative features
- [ ] 04. Refactor decisions

### [04-uml-class-diagrams/](11-system-design/04-uml-class-diagrams/README.md)

- [ ] 01. Classes
- [ ] 02. Attributes and methods
- [ ] 03. Relationships
- [ ] 04. Multiplicity

### [05-sequence-diagrams/](11-system-design/05-sequence-diagrams/README.md)

- [ ] 01. Participants
- [ ] 02. Messages
- [ ] 03. Alternative paths
- [ ] 04. Failure sequences

### [06-singleton/](11-system-design/06-singleton/README.md)

- [ ] 01. Single instance
- [ ] 02. Thread safety
- [ ] 03. Dependency injection alternative
- [ ] 04. Testability

### [07-factory/](11-system-design/07-factory/README.md)

- [ ] 01. Factory method
- [ ] 02. Abstract factory
- [ ] 03. Creation dependencies
- [ ] 04. Use cases

### [08-builder/](11-system-design/08-builder/README.md)

- [ ] 01. Required fields
- [ ] 02. Fluent builder
- [ ] 03. Validation
- [ ] 04. Immutable objects

### [09-adapter/](11-system-design/09-adapter/README.md)

- [ ] 01. Target interface
- [ ] 02. Adaptee
- [ ] 03. Conversion
- [ ] 04. Provider adapters

### [10-strategy/](11-system-design/10-strategy/README.md)

- [ ] 01. Strategy interface
- [ ] 02. Concrete strategies
- [ ] 03. Selection
- [ ] 04. Testing

### [11-observer/](11-system-design/11-observer/README.md)

- [ ] 01. Publisher subscriber
- [ ] 02. Subscriptions
- [ ] 03. Notifications
- [ ] 04. Cleanup

### [12-decorator/](11-system-design/12-decorator/README.md)

- [ ] 01. Wrapper interface
- [ ] 02. Composition
- [ ] 03. Ordering
- [ ] 04. Cross-cutting behavior

### [13-state/](11-system-design/13-state/README.md)

- [ ] 01. States
- [ ] 02. Transitions
- [ ] 03. Guards
- [ ] 04. Invalid transition tests

### [14-repository-service-patterns/](11-system-design/14-repository-service-patterns/README.md)

- [ ] 01. Domain services
- [ ] 02. Repository interface
- [ ] 03. Persistence mapping
- [ ] 04. Transactions

### [15-hexagonal-architecture/](11-system-design/15-hexagonal-architecture/README.md)

- [ ] 01. Ports
- [ ] 02. Adapters
- [ ] 03. Dependency direction
- [ ] 04. Test doubles

### [16-ddd/](11-system-design/16-ddd/README.md)

- [ ] 01. Bounded contexts
- [ ] 02. Entities
- [ ] 03. Value objects
- [ ] 04. Aggregates

### [17-requirements/](11-system-design/17-requirements/README.md)

- [ ] 01. Functional needs
- [ ] 02. Quality attributes
- [ ] 03. Constraints
- [ ] 04. Acceptance criteria

### [18-capacity-estimation/](11-system-design/18-capacity-estimation/README.md)

- [ ] 01. Traffic estimates
- [ ] 02. Peak load
- [ ] 03. Storage growth
- [ ] 04. Bandwidth

### [19-latency-throughput/](11-system-design/19-latency-throughput/README.md)

- [ ] 01. Latency percentiles
- [ ] 02. Throughput
- [ ] 03. Concurrency
- [ ] 04. Little law basics

### [20-scaling/](11-system-design/20-scaling/README.md)

- [ ] 01. Vertical vs horizontal
- [ ] 02. Stateless services
- [ ] 03. Bottlenecks
- [ ] 04. Autoscaling

### [21-load-balancing/](11-system-design/21-load-balancing/README.md)

- [ ] 01. Algorithms
- [ ] 02. Health checks
- [ ] 03. Session affinity
- [ ] 04. Failure handling

### [22-reverse-proxies/](11-system-design/22-reverse-proxies/README.md)

- [ ] 01. Forward vs reverse
- [ ] 02. TLS termination
- [ ] 03. Routing
- [ ] 04. Headers

### [23-cdn/](11-system-design/23-cdn/README.md)

- [ ] 01. Edge nodes
- [ ] 02. Cache keys
- [ ] 03. TTL
- [ ] 04. Invalidation

### [24-cache-invalidation/](11-system-design/24-cache-invalidation/README.md)

- [ ] 01. Cache aside
- [ ] 02. Write through
- [ ] 03. Stale data
- [ ] 04. Stampede control

### [25-replication/](11-system-design/25-replication/README.md)

- [ ] 01. Leader follower
- [ ] 02. Sync async
- [ ] 03. Lag
- [ ] 04. Failover

### [26-sharding/](11-system-design/26-sharding/README.md)

- [ ] 01. Partition keys
- [ ] 02. Hot partitions
- [ ] 03. Rebalancing
- [ ] 04. Cross shard queries

### [27-cap/](11-system-design/27-cap/README.md)

- [ ] 01. Partition tolerance
- [ ] 02. Consistency
- [ ] 03. Availability
- [ ] 04. Tradeoffs

### [28-consistency/](11-system-design/28-consistency/README.md)

- [ ] 01. Strong vs eventual
- [ ] 02. Read your writes
- [ ] 03. Quorums
- [ ] 04. Conflict handling

### [29-consistent-hashing/](11-system-design/29-consistent-hashing/README.md)

- [ ] 01. Hash ring
- [ ] 02. Virtual nodes
- [ ] 03. Redistribution
- [ ] 04. Hot spots

### [30-queues-pub-sub/](11-system-design/30-queues-pub-sub/README.md)

- [ ] 01. Queues
- [ ] 02. Topics
- [ ] 03. Consumer groups
- [ ] 04. Backpressure

### [31-rate-limiting/](11-system-design/31-rate-limiting/README.md)

- [ ] 01. Token bucket
- [ ] 02. Sliding window
- [ ] 03. Distributed limits
- [ ] 04. 429 responses

### [32-idempotency/](11-system-design/32-idempotency/README.md)

- [ ] 01. Idempotency keys
- [ ] 02. Deduplication
- [ ] 03. Atomic writes
- [ ] 04. Retry safety

### [33-resilience/](11-system-design/33-resilience/README.md)

- [ ] 01. Timeouts
- [ ] 02. Retries and jitter
- [ ] 03. Circuit breakers
- [ ] 04. Bulkheads

### [34-api-versioning/](11-system-design/34-api-versioning/README.md)

- [ ] 01. Versioning strategies
- [ ] 02. Compatibility
- [ ] 03. Deprecation
- [ ] 04. Migration

### [35-multi-tenancy/](11-system-design/35-multi-tenancy/README.md)

- [ ] 01. Tenant identity
- [ ] 02. Isolation models
- [ ] 03. Authorization
- [ ] 04. Noisy neighbors

### [36-disaster-recovery/](11-system-design/36-disaster-recovery/README.md)

- [ ] 01. RPO RTO
- [ ] 02. Backup strategy
- [ ] 03. Failover
- [ ] 04. Recovery drills

### [37-url-shortener-design/](11-system-design/37-url-shortener-design/README.md)

- [ ] 01. Requirements
- [ ] 02. ID generation
- [ ] 03. Redirect API
- [ ] 04. Cache and storage
- [ ] 05. Scaling

### [38-notification-design/](11-system-design/38-notification-design/README.md)

- [ ] 01. Channels
- [ ] 02. Queue
- [ ] 03. Preferences
- [ ] 04. Retries and deduplication

### [39-messaging-design/](11-system-design/39-messaging-design/README.md)

- [ ] 01. Connection management
- [ ] 02. Message storage
- [ ] 03. Ordering
- [ ] 04. Delivery status

### [40-file-storage-design/](11-system-design/40-file-storage-design/README.md)

- [ ] 01. Metadata
- [ ] 02. Object storage
- [ ] 03. Chunking
- [ ] 04. Sync and permissions

### [41-payment-design/](11-system-design/41-payment-design/README.md)

- [ ] 01. Ledger
- [ ] 02. Idempotency
- [ ] 03. Consistency
- [ ] 04. Reconciliation

### [42-search-design/](11-system-design/42-search-design/README.md)

- [ ] 01. Indexing
- [ ] 02. Ranking
- [ ] 03. Query serving
- [ ] 04. Freshness

### [43-rag-design/](11-system-design/43-rag-design/README.md)

- [ ] 01. Ingestion
- [ ] 02. Retrieval
- [ ] 03. Model generation
- [ ] 04. Authorization
- [ ] 05. Evaluation

## 12-microservices/

### [01-monolith-vs-microservices/](12-microservices/01-monolith-vs-microservices/README.md)

- [ ] 01. Modular monolith
- [ ] 02. Service tradeoffs
- [ ] 03. Deployment coupling
- [ ] 04. Extraction criteria

### [02-service-boundaries/](12-microservices/02-service-boundaries/README.md)

- [ ] 01. Domain boundaries
- [ ] 02. Data ownership
- [ ] 03. Contracts
- [ ] 04. Avoid distributed monolith

### [03-rest-communication/](12-microservices/03-rest-communication/README.md)

- [ ] 01. HTTP contracts
- [ ] 02. Timeouts
- [ ] 03. Error handling
- [ ] 04. Versioning

### [04-grpc-protobuf/](12-microservices/04-grpc-protobuf/README.md)

- [ ] 01. gRPC services
- [ ] 02. Protobuf schema
- [ ] 03. Unary streaming
- [ ] 04. Compatibility

### [05-api-gateway/](12-microservices/05-api-gateway/README.md)

- [ ] 01. Routing
- [ ] 02. Authentication
- [ ] 03. Rate limiting
- [ ] 04. Gateway failure

### [06-service-discovery/](12-microservices/06-service-discovery/README.md)

- [ ] 01. Registry
- [ ] 02. DNS discovery
- [ ] 03. Health checks
- [ ] 04. Load balancing

### [07-kafka-topics-partitions/](12-microservices/07-kafka-topics-partitions/README.md)

- [ ] 01. Topics
- [ ] 02. Partitions
- [ ] 03. Keys
- [ ] 04. Ordering
- [ ] 05. Replication

### [08-producers-consumers/](12-microservices/08-producers-consumers/README.md)

- [ ] 01. Producer acknowledgments
- [ ] 02. Consumer polling
- [ ] 03. Serialization
- [ ] 04. Error handling

### [09-consumer-groups-offsets/](12-microservices/09-consumer-groups-offsets/README.md)

- [ ] 01. Group membership
- [ ] 02. Offsets
- [ ] 03. Rebalances
- [ ] 04. Commit strategy

### [10-delivery-semantics/](12-microservices/10-delivery-semantics/README.md)

- [ ] 01. At most once
- [ ] 02. At least once
- [ ] 03. Exactly once scope
- [ ] 04. Idempotency

### [11-retries-dlq/](12-microservices/11-retries-dlq/README.md)

- [ ] 01. Retry backoff
- [ ] 02. Poison messages
- [ ] 03. Dead letter topic
- [ ] 04. Replay

### [12-schema-evolution/](12-microservices/12-schema-evolution/README.md)

- [ ] 01. Schema registry
- [ ] 02. Backward compatibility
- [ ] 03. Version fields
- [ ] 04. Contract tests

### [13-rabbitmq-lab/](12-microservices/13-rabbitmq-lab/README.md)

- [ ] 01. Exchanges
- [ ] 02. Queues
- [ ] 03. Bindings
- [ ] 04. Acknowledgments

### [14-circuit-breakers-timeouts/](12-microservices/14-circuit-breakers-timeouts/README.md)

- [ ] 01. Timeout budgets
- [ ] 02. Retry jitter
- [ ] 03. Circuit state
- [ ] 04. Fallback

### [15-saga/](12-microservices/15-saga/README.md)

- [ ] 01. Orchestration
- [ ] 02. Choreography
- [ ] 03. Compensation
- [ ] 04. Failure handling

### [16-transactional-outbox/](12-microservices/16-transactional-outbox/README.md)

- [ ] 01. Atomic outbox write
- [ ] 02. Relay
- [ ] 03. Deduplication
- [ ] 04. Monitoring

### [17-cqrs-event-sourcing/](12-microservices/17-cqrs-event-sourcing/README.md)

- [ ] 01. Command and query models
- [ ] 02. Event log
- [ ] 03. Projections
- [ ] 04. Tradeoffs

### [18-distributed-tracing/](12-microservices/18-distributed-tracing/README.md)

- [ ] 01. Trace IDs
- [ ] 02. Spans
- [ ] 03. Context propagation
- [ ] 04. Sampling

## 13-cloud-devops/

### [01-containers-and-vms/](13-cloud-devops/01-containers-and-vms/README.md)

- [ ] 01. Images vs VMs
- [ ] 02. Namespaces
- [ ] 03. Isolation
- [ ] 04. Runtime

### [02-docker-images/](13-cloud-devops/02-docker-images/README.md)

- [ ] 01. Image layers
- [ ] 02. Tags
- [ ] 03. Pull run
- [ ] 04. Registry

### [03-dockerfile/](13-cloud-devops/03-dockerfile/README.md)

- [ ] 01. Base image
- [ ] 02. COPY RUN CMD
- [ ] 03. Build context
- [ ] 04. Nonroot user

### [04-volumes-networks/](13-cloud-devops/04-volumes-networks/README.md)

- [ ] 01. Volumes
- [ ] 02. Bind mounts
- [ ] 03. Bridge networks
- [ ] 04. Ports and DNS

### [05-multi-stage-builds/](13-cloud-devops/05-multi-stage-builds/README.md)

- [ ] 01. Build stages
- [ ] 02. Artifact copy
- [ ] 03. Layer caching
- [ ] 04. Image size

### [06-docker-compose/](13-cloud-devops/06-docker-compose/README.md)

- [ ] 01. Services
- [ ] 02. Networks
- [ ] 03. Volumes
- [ ] 04. Health checks

### [07-container-security/](13-cloud-devops/07-container-security/README.md)

- [ ] 01. Least privilege
- [ ] 02. Image scanning
- [ ] 03. Secrets
- [ ] 04. Read only filesystem

### [08-ci-cd/](13-cloud-devops/08-ci-cd/README.md)

- [ ] 01. Build test release
- [ ] 02. Pipeline stages
- [ ] 03. Quality gates
- [ ] 04. Rollback

### [09-github-actions/](13-cloud-devops/09-github-actions/README.md)

- [ ] 01. Workflow triggers
- [ ] 02. Jobs steps
- [ ] 03. Artifacts
- [ ] 04. Permissions

### [10-container-registry-ecr/](13-cloud-devops/10-container-registry-ecr/README.md)

- [ ] 01. ECR repositories
- [ ] 02. Authentication
- [ ] 03. Tags and digests
- [ ] 04. Push pull

### [11-rollback/](13-cloud-devops/11-rollback/README.md)

- [ ] 01. Versioned releases
- [ ] 02. Rolling updates
- [ ] 03. Rollback
- [ ] 04. Database compatibility

### [12-jenkins-lab/](13-cloud-devops/12-jenkins-lab/README.md)

- [ ] 01. Pipeline syntax
- [ ] 02. Agents
- [ ] 03. Credentials
- [ ] 04. Build comparison

### [13-aws-fundamentals/](13-cloud-devops/13-aws-fundamentals/README.md)

- [ ] 01. Regions AZs
- [ ] 02. Shared responsibility
- [ ] 03. Service selection
- [ ] 04. Pricing basics

### [14-iam/](13-cloud-devops/14-iam/README.md)

- [ ] 01. Users roles policies
- [ ] 02. Least privilege
- [ ] 03. Temporary credentials
- [ ] 04. Workload identity

### [15-vpc-subnets-routing/](13-cloud-devops/15-vpc-subnets-routing/README.md)

- [ ] 01. CIDR
- [ ] 02. Subnets
- [ ] 03. Route tables
- [ ] 04. Security groups
- [ ] 05. Private endpoints

### [16-ec2/](13-cloud-devops/16-ec2/README.md)

- [ ] 01. Instance types
- [ ] 02. SSH access
- [ ] 03. Security groups
- [ ] 04. Lifecycle

### [17-s3/](13-cloud-devops/17-s3/README.md)

- [ ] 01. Buckets objects
- [ ] 02. Policies
- [ ] 03. Presigned URLs
- [ ] 04. Lifecycle and encryption

### [18-rds/](13-cloud-devops/18-rds/README.md)

- [ ] 01. Instances
- [ ] 02. Subnet groups
- [ ] 03. Backups
- [ ] 04. Connection security

### [19-ecs/](13-cloud-devops/19-ecs/README.md)

- [ ] 01. Tasks
- [ ] 02. Services
- [ ] 03. Fargate
- [ ] 04. Load balancing

### [20-lambda/](13-cloud-devops/20-lambda/README.md)

- [ ] 01. Events
- [ ] 02. Handlers
- [ ] 03. Timeouts
- [ ] 04. Retries and permissions

### [21-sqs-sns-eventbridge/](13-cloud-devops/21-sqs-sns-eventbridge/README.md)

- [ ] 01. Queue semantics
- [ ] 02. SNS fanout
- [ ] 03. EventBridge rules
- [ ] 04. DLQ

### [22-api-gateway/](13-cloud-devops/22-api-gateway/README.md)

- [ ] 01. Routes
- [ ] 02. Integrations
- [ ] 03. Authorizers
- [ ] 04. Throttling

### [23-cloudwatch/](13-cloud-devops/23-cloudwatch/README.md)

- [ ] 01. Metrics
- [ ] 02. Logs
- [ ] 03. Alarms
- [ ] 04. Dashboards

### [24-secrets-manager-kms/](13-cloud-devops/24-secrets-manager-kms/README.md)

- [ ] 01. Secrets rotation
- [ ] 02. KMS keys
- [ ] 03. Encryption
- [ ] 04. Access policies

### [25-cost-management/](13-cloud-devops/25-cost-management/README.md)

- [ ] 01. Budgets
- [ ] 02. Cost tags
- [ ] 03. Pricing calculator
- [ ] 04. Cleanup

### [26-kubernetes-architecture/](13-cloud-devops/26-kubernetes-architecture/README.md)

- [ ] 01. Control plane
- [ ] 02. Nodes
- [ ] 03. Scheduler
- [ ] 04. Controllers

### [27-pods-deployments/](13-cloud-devops/27-pods-deployments/README.md)

- [ ] 01. Pods
- [ ] 02. ReplicaSets
- [ ] 03. Deployments
- [ ] 04. Rolling updates

### [28-services-ingress/](13-cloud-devops/28-services-ingress/README.md)

- [ ] 01. ClusterIP
- [ ] 02. LoadBalancer
- [ ] 03. Ingress
- [ ] 04. DNS

### [29-configmaps-secrets/](13-cloud-devops/29-configmaps-secrets/README.md)

- [ ] 01. ConfigMap
- [ ] 02. Secret references
- [ ] 03. Environment variables
- [ ] 04. Rotation

### [30-persistent-volumes/](13-cloud-devops/30-persistent-volumes/README.md)

- [ ] 01. PV PVC
- [ ] 02. StorageClass
- [ ] 03. Access modes
- [ ] 04. Recovery

### [31-health-probes/](13-cloud-devops/31-health-probes/README.md)

- [ ] 01. Startup
- [ ] 02. Readiness
- [ ] 03. Liveness
- [ ] 04. Failure behavior

### [32-resource-limits/](13-cloud-devops/32-resource-limits/README.md)

- [ ] 01. Requests
- [ ] 02. Limits
- [ ] 03. OOM
- [ ] 04. CPU throttling

### [33-autoscaling/](13-cloud-devops/33-autoscaling/README.md)

- [ ] 01. HPA
- [ ] 02. Metrics
- [ ] 03. Scaling behavior
- [ ] 04. Load test

### [34-rbac-network-policies/](13-cloud-devops/34-rbac-network-policies/README.md)

- [ ] 01. Service accounts
- [ ] 02. Roles bindings
- [ ] 03. Network policies
- [ ] 04. Least privilege

### [35-helm/](13-cloud-devops/35-helm/README.md)

- [ ] 01. Chart structure
- [ ] 02. Templates
- [ ] 03. Values
- [ ] 04. Upgrade rollback

### [36-terraform/](13-cloud-devops/36-terraform/README.md)

- [ ] 01. Providers
- [ ] 02. Resources
- [ ] 03. Variables
- [ ] 04. Modules
- [ ] 05. State and plan

### [37-argo-cd-gitops/](13-cloud-devops/37-argo-cd-gitops/README.md)

- [ ] 01. Desired state
- [ ] 02. Application
- [ ] 03. Sync
- [ ] 04. Health
- [ ] 05. Rollback

### [38-eks/](13-cloud-devops/38-eks/README.md)

- [ ] 01. Cluster roles
- [ ] 02. Node groups
- [ ] 03. Networking
- [ ] 04. Workload identity
- [ ] 05. Cost

### [39-azure-fundamentals-aks-lab/](13-cloud-devops/39-azure-fundamentals-aks-lab/README.md)

- [ ] 01. Azure resource groups
- [ ] 02. AKS basics
- [ ] 03. Identity
- [ ] 04. Comparison lab

### [40-structured-logging/](13-cloud-devops/40-structured-logging/README.md)

- [ ] 01. Log levels
- [ ] 02. JSON fields
- [ ] 03. Correlation IDs
- [ ] 04. Redaction

### [41-prometheus/](13-cloud-devops/41-prometheus/README.md)

- [ ] 01. Scrape targets
- [ ] 02. Metric types
- [ ] 03. PromQL
- [ ] 04. Alert rules

### [42-grafana/](13-cloud-devops/42-grafana/README.md)

- [ ] 01. Data sources
- [ ] 02. Dashboards
- [ ] 03. Panels
- [ ] 04. Alerting

### [43-loki/](13-cloud-devops/43-loki/README.md)

- [ ] 01. Log streams
- [ ] 02. Labels
- [ ] 03. LogQL
- [ ] 04. Retention

### [44-opentelemetry/](13-cloud-devops/44-opentelemetry/README.md)

- [ ] 01. Instrumentation
- [ ] 02. Collector
- [ ] 03. Trace context
- [ ] 04. Sampling

### [45-sli-slo-sla/](13-cloud-devops/45-sli-slo-sla/README.md)

- [ ] 01. SLI definition
- [ ] 02. SLO target
- [ ] 03. Error budget
- [ ] 04. SLA distinction

### [46-incident-response/](13-cloud-devops/46-incident-response/README.md)

- [ ] 01. Detection
- [ ] 02. Triage
- [ ] 03. Mitigation
- [ ] 04. Communication

### [47-postmortems/](13-cloud-devops/47-postmortems/README.md)

- [ ] 01. Timeline
- [ ] 02. Root cause
- [ ] 03. Contributing factors
- [ ] 04. Action items

### [48-backup-recovery/](13-cloud-devops/48-backup-recovery/README.md)

- [ ] 01. Backup schedule
- [ ] 02. Restore testing
- [ ] 03. RPO RTO
- [ ] 04. Recovery drill

