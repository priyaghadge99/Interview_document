# AWS Deep Dives for Backend Developers

Example system: Spring Boot microservices (order, payment, notification) behind a load balancer. The scenarios are study examples. In an interview, say "I would" for anything you have not done on a real system.

1. [VPC and private subnets](#1-vpc-and-private-subnets)
2. [ECS Fargate](#2-ecs-fargate)
3. [RDS Multi-AZ vs read replicas](#3-rds-multi-az-vs-read-replicas)
4. [SQS and SNS](#4-sqs-and-sns)
5. [IAM roles and Secrets Manager](#5-iam-roles-and-secrets-manager)

---

## 1. VPC and private subnets

### Core concept
The VPC decides what can reach your service and what your service can reach. Backend developers depend on it every time a connection to a database, cache or partner API times out.

### Architecture
```text
            Internet
               |
         [Internet GW]
               |
  +------------v-------------------------------+
  | VPC                                        |
  |  Public subnets    [ALB]     [NAT GW]      |
  |                      |           ^         |
  |  Private app       [Spring Boot tasks]     |
  |                      |           |         |
  |  Private data      [RDS]   [VPC endpoints] |---> S3, SQS, Secrets Manager
  +--------------------------------------------+
  Flow logs and metrics ---> CloudWatch
```
1. A request reaches the ALB on 443.
2. The ALB forwards to a task on 8080; the task's security group allows only the ALB.
3. The task queries RDS on 3306; RDS allows only the task's group.
4. AWS calls use VPC endpoints; partner APIs go through NAT.

### Use case and best practices
A payment service must call an external gateway that allows only known IPs.

- **Stable egress:** the partner allowlists the NAT Gateway Elastic IP of every AZ.
- **Least access:** security groups reference security groups.
- **Cost and latency:** endpoints for busy AWS traffic reduce NAT processing. The S3 gateway endpoint is free; interface endpoints are charged.

### What could go wrong?

| | Partner calls fail after adding an AZ | AWS calls time out after adding an endpoint |
| --- | --- | --- |
| Symptom | Some payments fail with 403 or timeouts | `ConnectTimeout` to Secrets Manager or SQS |
| Root cause | New NAT Gateway IP is not on the allowlist | Endpoint security group blocks 443 from the app |
| Debug | Compare source IPs of failed calls | Resolve the hostname from a task; check the group |
| Fix and prevent | Register all egress IPs before scaling out | Allow 443 from the app group; keep it in infrastructure code |

### Interview soundbite
"I keep services and databases in private subnets and expose only the load balancer. I control traffic with chained security groups and use VPC endpoints for AWS services. When calls time out, I check the route, the security groups and DNS before touching application code."

**Why can a private task still reach the internet but not be reached from it?** NAT Gateway allows connections that start inside and their replies. It accepts no new inbound connections.

**Timeout vs connection refused?** A timeout suggests packets are dropped by a rule or missing route. Refused means the host answered but nothing listens on that port.

---

## 2. ECS Fargate

### Core concept
Fargate runs your containers without servers for you to patch or size as a cluster. You still own task CPU, memory, health checks, scaling and shutdown behaviour.

### Architecture
```text
 CI/CD --> [ECR]
             | pull (execution role)
             v
 Client --> [ALB] --> [Target group] --> [ECS Service]
                                           |  Task AZ-a   Task AZ-b
                                           |  (own network interface and SG)
                                           +--> [RDS]  [SQS]   (task role)
                                           +--> [CloudWatch logs, metrics]
                                                     |
                                           [Auto Scaling] adds or removes tasks
```
1. ECS pulls the image and injects secrets.
2. The task starts and registers with the target group.
3. After health checks pass, the ALB sends it requests.
4. On deploy, the old task drains, receives `SIGTERM`, then stops.

### Use case and best practices
A sale starts at noon and order traffic multiplies.

- **Scale early:** schedule a higher minimum before the sale; use target tracking on requests per task for the rest.
- **Protect the database:** maximum tasks multiplied by Hikari pool size must fit the connection limit.
- **Shut down cleanly:** `server.shutdown=graceful`, with deregistration delay and stop timeout matched to request duration.

### What could go wrong?

| | 502s during every deployment | New tasks keep being killed |
| --- | --- | --- |
| Symptom | Short bursts of 502 at release time | Deployment never stabilises |
| Root cause | Task exits while requests are still in flight | ALB health check fails before the JVM is ready |
| Debug | Match 502 times with task stop events | Service events and stopped task reason |
| Fix and prevent | Graceful shutdown and connection draining | Health check grace period; enable the deployment circuit breaker |

### Interview soundbite
"I run stateless Spring Boot services on Fargate behind an ALB across two AZs. I size tasks from load tests, scale on request count and keep database connections within limits. For releases I rely on health checks, graceful shutdown and automatic rollback."

**Autoscaling adds tasks but latency gets worse. Why?** The bottleneck is probably downstream, such as database connections or locks. More tasks add pressure, so check dependency latency before scaling.

**How do you debug a container with no server to SSH into?** Start with logs, service events and stopped reasons. ECS Exec can open a shell in a running task if enabled.

---

## 3. RDS Multi-AZ vs read replicas

### Core concept
Multi-AZ keeps you available. Read replicas add read capacity. A backend developer must handle reconnects for the first and stale data for the second.

### Architecture
```text
                    [Order service]
                 write |          | read (tolerates delay)
                       v          v
              writer endpoint   replica endpoint
                       |          |
                 [Primary AZ-a]   |
                  |         \     |
            sync  |          \ async
                  v           +--> [Read replica]
           [Standby AZ-b]
   CloudWatch: ReplicaLag, DatabaseConnections, CPUUtilization
```
1. Writes and critical reads use the writer endpoint.
2. In an instance deployment, commits are copied synchronously to a standby that serves no reads.
3. Replicas receive changes asynchronously.
4. On failover the writer DNS name points to the new primary.

A Multi-AZ DB **cluster** is different: it has two standbys that can serve reads.

### Use case and best practices
Order history pages overload the primary.

- **Route deliberately:** `@Transactional(readOnly = true)` with a routing datasource can send history queries to the replica. The annotation alone does not route.
- **Fresh reads:** read just-written orders from the writer.
- **Fail fast:** set connection and socket timeouts, and retry only idempotent work.

### What could go wrong?

| | "My order disappeared" | Writes fail after failover |
| --- | --- | --- |
| Symptom | New order returns 404 for a short time | `read-only` errors or timeouts, HTTP 500 |
| Root cause | Read hit a lagging replica | Pool still connected to the old host |
| Debug | Check `ReplicaLag` at that time | Compare resolved IP and RDS events |
| Fix and prevent | Read after write from the writer; alarm on lag | Short DNS TTL, `maxLifetime`, or RDS Proxy; drill failovers |

### Interview soundbite
"I use Multi-AZ for availability and replicas for read scaling, because they solve different problems. I send only delay-tolerant queries to replicas. I also plan for failover with timeouts, pool recycling and idempotent retries."

**Would you add a replica for slow queries?** Not first. I would check the execution plan and indexes, since a replica copies a slow query's cost rather than removing it.

**A commit fails with a lost connection. Retry?** The outcome is unknown. Retry only with an idempotency key or after checking whether the row exists.

---

## 4. SQS and SNS

### Core concept
SNS announces an event to many subscribers. SQS holds work until a consumer is ready. Together they stop a slow email or billing service from slowing checkout.

### Architecture
```text
 [Order service] --publish--> [SNS: order-events]
       | (task role)                |
     [RDS + outbox]        +--------+---------+
                           v                  v
                    [SQS: billing]     [SQS: email]
                      |      |            |      |
                      |    [DLQ]          |    [DLQ]
                      v                   v
               [Billing service]     [Lambda: email]
   CloudWatch: queue depth, age of oldest message --> alarm
```
1. The order and an outbox row are saved in one transaction.
2. A publisher sends the outbox event to SNS.
3. SNS copies it to each subscribed queue.
4. Consumers process, then delete the message. Failures reappear and eventually move to the DLQ.

### Use case and best practices
A sale creates orders faster than billing can handle them.

- **Idempotency:** a unique constraint on event ID, saved with the business change.
- **Efficiency:** long polling and batching reduce empty calls.
- **Security:** the publisher may only publish to its topic; each consumer reads only its queue.

### What could go wrong?

| | Poison-pill message | Events never reach a queue |
| --- | --- | --- |
| Symptom | Repeated errors, rising message age | Publish succeeds but the consumer is idle |
| Root cause | A bad payload always fails | Queue policy or KMS key policy blocks SNS |
| Debug | Inspect the DLQ and receive count | Check SNS failed delivery metrics and both policies |
| Fix and prevent | DLQ, alarm, fix code, then redrive | Allow the topic in the policies; test delivery after changes |

### Interview soundbite
"I use SNS to fan events out and one SQS queue per consumer so each can fail and scale independently. I assume duplicates, so consumers are idempotent. I monitor message age and dead-letter queues, and I use an outbox so saved orders do not lose their events."

**Standard or FIFO?** Standard for high throughput where order does not matter. FIFO when order within a message group matters, though consumers should still be safe to retry.

**One message in a Lambda batch fails. What happens?** By default the whole batch is retried. Partial batch responses return only the failed IDs.

---

## 5. IAM roles and Secrets Manager

### Core concept
A role gives running code temporary AWS credentials. Secrets Manager stores what AWS roles cannot replace, such as database passwords and partner keys.

### Architecture
```text
 [ECS service]
    |-- execution role --> pull image, inject secrets at startup
    |-- task role -------> [SQS] [S3]  (only named resources)
    |                 \--> [Secrets Manager] <-- [KMS]
    |                           ^
    |                      rotation function --> [RDS]
    +-- JDBC --------------------------------------^
 CloudTrail records API calls
```
1. The service receives temporary credentials for its task role.
2. It reads the database secret and caches it.
3. It opens pooled connections to RDS.
4. Rotation changes the credential; the app must pick up the new one.

### Use case and best practices
Database passwords must rotate without downtime.

- **Alternating users:** rotate between two database users so the previous credential stays valid for a while.
- **Refresh in the app:** use the Secrets Manager JDBC driver or reload and update the pool.
- **Least privilege and cost:** allow `GetSecretValue` on specific secrets only, and cache values.

### What could go wrong?

| | Login failures after rotation | `AccessDenied` after a release |
| --- | --- | --- |
| Symptom | New connections fail while old ones work | Feature returns 500 |
| Root cause | Secret injected as an environment variable is read only at task start | New action missing from the task role, or wrong role edited |
| Debug | Compare rotation time with error start | Read the error's role and action; check CloudTrail |
| Fix and prevent | Refresh at runtime or redeploy after rotation | Add the narrow permission; test policies in staging |

### Interview soundbite
"I never store access keys in code; every service has its own role. Database credentials live in Secrets Manager with rotation, and the application is built to refresh them. When I see access denied, I confirm which role is calling and which exact action failed."

**Why do existing connections work after a password change?** The password is checked when a connection is opened. Failures appear as the pool creates new ones.

**Parameter Store or Secrets Manager?** Parameter Store suits configuration and simple secure values. Secrets Manager adds built-in rotation at a per-secret cost.
