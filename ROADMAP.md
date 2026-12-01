# Learning Roadmap

## Phase 1 — Application foundations

- [x] Define the domain
- [x] Create Spring Boot backend
- [x] Create initial REST API
- [x] Introduce Controller → Service → Repository structure
- [x] Introduce PostgreSQL
- [x] Introduce JPA / Spring Data JPA
- [x] Introduce Flyway database migrations
- [x] Add initial database data through a migration
- [x] Verify API reads data from PostgreSQL
- [x] Create Angular frontend
- [x] Connect Angular with backend
- [x] Implement text search
- [x] Implement distance range filtering
- [x] Implement server-side pagination
- [x] Implement server-side sorting
- [x] Add loading and error states
- [ ] Review and expand automated tests

Basic CRUD is intentionally not part of the current learning scope. The application is currently read-oriented because the main objective is AWS, networking, infrastructure and CI/CD.

### Frontend baseline

The frontend baseline is complete for the current learning goal:

- Angular 22.2.0
- Angular Material 22.2.0
- SCSS (Sassy Cascading Style Sheets)
- BEM (Block Element Modifier)
- standalone Angular components
- strict TypeScript configuration
- Vitest for unit tests
- feature-based code organization following the current Angular Style Guide
- server-side pagination and sorting handled by the backend

Further frontend features are intentionally postponed.

## Phase 2 — Architecture and networking fundamentals

- [ ] HTTP (Hypertext Transfer Protocol)
- [ ] HTTPS (Hypertext Transfer Protocol Secure)
- [ ] DNS (Domain Name System)
- [ ] IP (Internet Protocol)
- [ ] TCP (Transmission Control Protocol)
- [ ] ports
- [x] client/server communication
- [x] reverse proxy
- [ ] load balancing
- [ ] stateless applications
- [ ] scalability
- [ ] availability

The fundamentals of client/server communication and reverse proxying have been discussed in the context of the local application. AWS networking concepts are being learned in parallel as part of Phase 4; this does not mean every general networking topic in this phase is complete.

## Phase 3 — Docker

- [x] Docker
- [x] images
- [x] containers
- [x] Dockerfile
- [x] container networking
- [x] environment variables
- [x] Docker Compose
- [x] reproducible local startup

### Current Docker implementation

The local application runs through Docker Compose using three services:

- Angular static build served by Nginx
- Spring Boot backend
- PostgreSQL

The frontend is published on host port `8080`. Backend and PostgreSQL ports are not published to the host. The services communicate through a dedicated Compose network.

PostgreSQL uses a named volume, and the backend uses a separate application database user rather than the database administrator account.

The frontend Nginx configuration serves static Angular files, supports client-side route fallback, and proxies `/api/` requests to the backend.

The initial Compose environment has been built and verified. The remaining work is to review operational and security details and confirm reproducible startup and persistence before treating this phase as fully closed.

## Phase 4 — AWS foundations

- [x] AWS (Amazon Web Services) account and regional console basics
- [x] Region — Frankfurt (`eu-central-1`) selected for the learning environment
- [x] Availability Zones — two AZs selected for the Trail Races subnets
- [ ] IAM (Identity and Access Management) — concepts and least-privilege setup still to be covered
- [x] VPC (Virtual Private Cloud) — `trail-races-vpc`, IPv4 CIDR `10.0.0.0/16`
- [x] Subnets — two public and two private subnets across two AZs
- [x] CIDR notation, private IPv4 ranges and AWS-reserved subnet addresses
- [x] Internet Gateway — created and attached to `trail-races-vpc`
- [x] Route tables and routes — public and main route tables configured
- [x] Explicit and implicit subnet associations
- [x] Public versus private subnet routing
- [ ] NAT Gateway — purpose and traffic flow discussed; not created
- [ ] VPC Endpoints — Gateway and Interface endpoint differences still to be learned
- [ ] Security Groups
- [ ] Network ACLs
- [ ] S3 (Simple Storage Service)
- [ ] CloudWatch

### Current VPC network

| Subnet | CIDR | Availability Zone | Intended role |
|---|---|---|---|
| `trail-races-public-a` | `10.0.1.0/24` | `eu-central-1a` | Public |
| `trail-races-public-b` | `10.0.2.0/24` | `eu-central-1b` | Public |
| `trail-races-private-a` | `10.0.11.0/24` | `eu-central-1a` | Private |
| `trail-races-private-b` | `10.0.12.0/24` | `eu-central-1b` | Private |

The public subnets are explicitly associated with `trail-races-public-rt`, which has `10.0.0.0/16 → local` and `0.0.0.0/0 → Internet Gateway`. The private subnets currently use the VPC's Main Route Table through the default (implicit) association; that table contains only `10.0.0.0/16 → local`.

The VPC and route-table configuration is an educational environment, not yet a deployed application architecture. No EC2, ECS, RDS, NAT Gateway or VPC Endpoint has been created for this Trail Races network.

## Phase 5 — Infrastructure as Code

- [ ] AWS CDK (Cloud Development Kit)
- [ ] CloudFormation
- [ ] infrastructure repository
- [ ] infrastructure deployment
- [ ] infrastructure changes through Git
- [ ] environment separation

## Phase 6 — Backend on AWS

- [ ] ECR (Elastic Container Registry)
- [ ] ECS (Elastic Container Service)
- [ ] Fargate
- [ ] task definitions
- [ ] ECS services
- [ ] health checks
- [ ] Load Balancer
- [ ] autoscaling

## Phase 7 — Gateway and networking

- [ ] Understand the gateway concept
- [ ] Compare API Gateway and ALB (Application Load Balancer)
- [ ] Evaluate API Gateway + ALB
- [ ] Select the appropriate architecture
- [ ] Document the decision
- [ ] private versus public resources
- [ ] inbound and outbound traffic flows

## Phase 8 — Database on AWS

- [ ] RDS (Relational Database Service)
- [ ] PostgreSQL on RDS
- [ ] private database
- [ ] subnet groups
- [ ] Security Groups
- [ ] secrets
- [ ] backups
- [ ] recovery

## Phase 9 — Frontend on AWS

- [ ] Angular production build
- [ ] S3
- [ ] CloudFront
- [ ] Route 53
- [ ] ACM (AWS Certificate Manager)
- [ ] HTTPS
- [ ] caching
- [ ] deployment

## Phase 10 — CI/CD

- [ ] GitHub Actions
- [ ] CI (Continuous Integration)
- [ ] automated tests
- [ ] build
- [ ] Docker image build
- [ ] ECR push
- [ ] ECS deployment
- [ ] CD (Continuous Delivery / Continuous Deployment)
- [ ] deployment environments
- [ ] rollback strategy

## Phase 11 — Observability and production

- [ ] logs
- [ ] metrics
- [ ] alarms
- [ ] health checks
- [ ] monitoring
- [ ] error tracking
- [ ] observability
- [ ] cost monitoring

## Phase 12 — Advanced architecture

- [ ] Docker orchestration concepts and Kubernetes fundamentals
- [ ] Kubernetes architecture: cluster, control plane, nodes and Pods
- [ ] Deployments, ReplicaSets and Services
- [ ] ConfigMaps and Secrets
- [ ] Ingress and persistent storage
- [ ] Helm
- [ ] Amazon EKS (Elastic Kubernetes Service)
- [ ] monolith vs microservices
- [ ] event-driven architecture
- [ ] queues
- [ ] SQS (Simple Queue Service)
- [ ] SNS (Simple Notification Service)
- [ ] caching
- [ ] Redis
- [ ] asynchronous processing
- [ ] distributed systems
- [ ] eventual consistency
- [ ] blue/green deployment
- [ ] canary deployment
- [ ] resilience
- [ ] fault tolerance

## Guiding Principles

### Programming

For Angular and Java code:

- KISS (Keep It Simple, Stupid)
- DRY (Don't Repeat Yourself)
- avoid unnecessary abstractions
- use design patterns only when they solve a real problem

### Architecture and Engineering Quality

The project is intentionally not developed using a "make it work at any cost" approach.

The goal is to learn how real applications are designed, deployed and operated in professional engineering environments.

Therefore:

- security is considered from the beginning
- secrets are not hardcoded
- access should follow least-privilege principles where applicable
- unnecessary network exposure should be avoided
- architectural decisions should have a clear reason
- alternatives and trade-offs should be considered
- maintainability and testability matter
- enterprise complexity should not be introduced without a real reason
- every infrastructure component should have a clear learning or engineering purpose

### Cost

For AWS and infrastructure:

- explicitly consider cost
- compare cheaper alternatives
- understand the trade-offs
- prefer the cheapest solution that still provides sound security and teaches the intended concept

The architecture may therefore be more sophisticated than strictly necessary for the application itself, but every additional component should have a clear reason.
