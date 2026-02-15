# Codexis - System Design Document

## Executive Summary

Codexis is an enterprise-grade context intelligence platform that transforms legacy codebases into intelligent knowledge systems. This document outlines the technical architecture, system components, data flows, and implementation strategy.

## System Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  VS Code     │  │   Web App    │  │  Mobile App  │          │
│  │  Extension   │  │   (React)    │  │   (Future)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Kong API Gateway (Auth, Rate Limiting, Routing)        │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer (FastAPI)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Security   │  │  Technical   │  │  Onboarding  │          │
│  │   Guardian   │  │     Debt     │  │   Service    │          │
│  │   Service    │  │   Service    │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐                            │
│  │   Legacy     │  │  Compliance  │                            │
│  │   Service    │  │   Service    │                            │
│  └──────────────┘  └──────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      AI/ML Layer                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Claude Opus 4.5 API (Code Analysis, NLP)              │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Pinecone   │  │    Neo4j     │  │    Redis     │          │
│  │   (Vectors)  │  │   (Graph)    │  │   (Cache)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐                            │
│  │  PostgreSQL  │  │      S3      │                            │
│  │  (Metadata)  │  │  (Storage)   │                            │
│  └──────────────┘  └──────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Client Layer

#### VS Code Extension

**Technology:** TypeScript, VS Code Extension API

**Responsibilities:**
- Real-time code validation integration
- Inline security warnings and suggestions
- Contextual documentation display
- Onboarding tour interface
- Local caching for performance

**Key Features:**
- Intercepts AI code completions (GitHub Copilot, etc.)
- Displays security badges and warnings
- Provides hover documentation
- Integrates with VS Code command palette
- Offline mode with cached data

#### Web Application

**Technology:** React 18, TypeScript, TailwindCSS, Recharts

**Responsibilities:**
- Dashboard and analytics visualization
- Team management and administration
- Compliance reporting interface
- Technical debt financial calculator UI
- Onboarding progress tracking

**Key Features:**
- Real-time metrics and charts
- Role-based UI customization
- Export functionality (PDF, CSV)
- Responsive design
- Dark/light theme support

### 2. API Gateway Layer

**Technology:** Kong API Gateway

**Responsibilities:**
- Request routing and load balancing
- Authentication and authorization
- Rate limiting and throttling
- API versioning
- Request/response transformation
- Logging and monitoring

**Configuration:**
- JWT-based authentication
- Rate limits: 1000 req/min per user
- Circuit breaker for downstream services
- Request timeout: 30 seconds
- CORS configuration for web clients

### 3. Application Layer

#### Security Guardian Service

**Technology:** FastAPI, Python 3.11

**Responsibilities:**
- AI code validation
- Vulnerability pattern detection
- Security rule engine
- Threat intelligence integration
- Audit logging

**API Endpoints:**
```
POST /api/v1/security/validate
POST /api/v1/security/scan
GET  /api/v1/security/vulnerabilities
GET  /api/v1/security/metrics
POST /api/v1/security/rules
```

**Core Logic:**
1. Receive code snippet from client
2. Parse and tokenize code
3. Query Claude API for security analysis
4. Apply rule-based vulnerability detection
5. Check against CVE database
6. Calculate risk score
7. Return validation result with suggestions

#### Technical Debt Service

**Technology:** FastAPI, Python 3.11

**Responsibilities:**
- Code quality analysis
- Complexity calculation
- Debt detection and categorization
- Financial impact calculation
- Prioritization engine

**API Endpoints:**
```
POST /api/v1/debt/analyze
GET  /api/v1/debt/report
GET  /api/v1/debt/financial-impact
POST /api/v1/debt/prioritize
GET  /api/v1/debt/trends
```

**Analysis Pipeline:**
1. Clone/fetch repository
2. Parse codebase (AST generation)
3. Calculate metrics (cyclomatic complexity, duplication)
4. Detect code smells and anti-patterns
5. Query vector DB for similar debt patterns
6. Calculate financial impact using cost model
7. Generate prioritized recommendations

#### Onboarding Service

**Technology:** FastAPI, Python 3.11

**Responsibilities:**
- Codebase knowledge extraction
- Interactive tour generation
- Progress tracking
- Contextual documentation
- Learning path customization

**API Endpoints:**
```
POST /api/v1/onboarding/initialize
GET  /api/v1/onboarding/tour
GET  /api/v1/onboarding/explain
POST /api/v1/onboarding/progress
GET  /api/v1/onboarding/milestones
```

#### Legacy Service

**Technology:** FastAPI, Python 3.11

**Responsibilities:**
- Business logic extraction
- Dependency graph generation
- Code modernization suggestions
- Migration planning

**API Endpoints:**
```
POST /api/v1/legacy/extract
GET  /api/v1/legacy/dependencies
POST /api/v1/legacy/modernize
GET  /api/v1/legacy/migration-plan
```

#### Compliance Service

**Technology:** FastAPI, Python 3.11

**Responsibilities:**
- Multi-framework compliance scanning
- Audit trail management
- Compliance reporting
- Violation tracking

**API Endpoints:**
```
POST /api/v1/compliance/scan
GET  /api/v1/compliance/report
GET  /api/v1/compliance/audit-trail
POST /api/v1/compliance/frameworks
```

### 4. AI/ML Layer

#### Claude Opus 4.5 Integration

**Purpose:** Advanced code understanding and generation

**Use Cases:**
- Security vulnerability detection
- Business logic extraction
- Code explanation generation
- Modernization suggestions
- Natural language queries

**Integration Pattern:**
```python
async def analyze_code_security(code: str) -> SecurityAnalysis:
    prompt = f"""
    Analyze this code for security vulnerabilities:
    {code}
    
    Identify:
    1. OWASP Top 10 vulnerabilities
    2. Injection flaws
    3. Authentication issues
    4. Data exposure risks
    
    Return JSON with findings.
    """
    
    response = await claude_client.messages.create(
        model="claude-opus-4.5",
        max_tokens=4096,
        messages=[{"role": "user", "content": prompt}]
    )
    
    return parse_security_analysis(response.content)
```

**Optimization Strategies:**
- Request batching for multiple code snippets
- Response caching with Redis (TTL: 1 hour)
- Prompt engineering for consistent outputs
- Token usage monitoring and optimization
- Fallback to cached patterns on API failure

### 5. Data Layer

#### Pinecone (Vector Database)

**Purpose:** Semantic code search and similarity matching

**Schema:**
```python
{
    "id": "code_snippet_uuid",
    "values": [0.1, 0.2, ...],  # 1536-dim embedding
    "metadata": {
        "repo_id": "repo_uuid",
        "file_path": "src/auth/login.py",
        "language": "python",
        "function_name": "authenticate_user",
        "vulnerability_type": "sql_injection",
        "severity": "high",
        "timestamp": "2026-02-15T10:30:00Z"
    }
}
```

**Indexes:**
- `code-embeddings`: All code snippets
- `vulnerabilities`: Known vulnerability patterns
- `business-logic`: Extracted business rules
- `documentation`: Generated docs

**Operations:**
- Upsert code embeddings on analysis
- Query for similar vulnerabilities
- Hybrid search (vector + metadata filters)
- Batch operations for large codebases

#### Neo4j (Graph Database)

**Purpose:** Code dependency mapping and relationship tracking

**Schema:**
```cypher
// Nodes
(:Repository {id, name, url, language})
(:File {id, path, language, loc})
(:Function {id, name, signature, complexity})
(:Class {id, name, methods_count})
(:Module {id, name, namespace})
(:Vulnerability {id, type, severity, cve})
(:TechnicalDebt {id, type, cost, priority})

// Relationships
(:File)-[:CONTAINS]->(:Function)
(:Function)-[:CALLS]->(:Function)
(:Function)-[:DEPENDS_ON]->(:Module)
(:File)-[:IMPORTS]->(:File)
(:Function)-[:HAS_VULNERABILITY]->(:Vulnerability)
(:File)-[:HAS_DEBT]->(:TechnicalDebt)
```

**Queries:**
- Dependency impact analysis
- Call graph traversal
- Circular dependency detection
- Vulnerability propagation paths
- Technical debt hotspots

#### Redis (Cache)

**Purpose:** High-performance caching and session management

**Data Structures:**
```
# Code analysis cache
code:analysis:{hash} -> JSON (TTL: 1 hour)

# User sessions
session:{user_id} -> JSON (TTL: 24 hours)

# Rate limiting
ratelimit:{user_id}:{endpoint} -> Counter (TTL: 1 minute)

# Real-time metrics
metrics:{org_id}:vulnerabilities -> Sorted Set

# Job queue
queue:analysis -> List (FIFO)
```

#### PostgreSQL (Relational Database)

**Purpose:** Structured data and metadata storage

**Schema:**
```sql
-- Organizations
CREATE TABLE organizations (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    plan VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY,
    org_id UUID REFERENCES organizations(id),
    email VARCHAR(255) UNIQUE NOT NULL,
    role VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Repositories
CREATE TABLE repositories (
    id UUID PRIMARY KEY,
    org_id UUID REFERENCES organizations(id),
    name VARCHAR(255) NOT NULL,
    url TEXT,
    language VARCHAR(50),
    last_analyzed TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Security Scans
CREATE TABLE security_scans (
    id UUID PRIMARY KEY,
    repo_id UUID REFERENCES repositories(id),
    vulnerabilities_found INTEGER,
    critical_count INTEGER,
    high_count INTEGER,
    medium_count INTEGER,
    low_count INTEGER,
    scan_duration_ms INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Technical Debt
CREATE TABLE debt_items (
    id UUID PRIMARY KEY,
    repo_id UUID REFERENCES repositories(id),
    file_path TEXT,
    debt_type VARCHAR(100),
    severity VARCHAR(50),
    financial_impact DECIMAL(10,2),
    estimated_hours DECIMAL(5,2),
    status VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Audit Logs
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    action VARCHAR(100),
    resource_type VARCHAR(50),
    resource_id UUID,
    details JSONB,
    ip_address INET,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### S3 (Object Storage)

**Purpose:** Large file storage and backups

**Buckets:**
- `codexis-repositories`: Cloned repository archives
- `codexis-reports`: Generated PDF/CSV reports
- `codexis-backups`: Database backups
- `codexis-logs`: Application logs

## Data Flow Diagrams

### Security Validation Flow

```
Developer writes code in VS Code
         │
         ▼
VS Code Extension intercepts AI suggestion
         │
         ▼
POST /api/v1/security/validate
         │
         ▼
Security Guardian Service
         │
         ├─→ Check Redis cache (hit? return cached)
         │
         ├─→ Generate code embedding
         │
         ├─→ Query Pinecone for similar vulnerabilities
         │
         ├─→ Send to Claude API for analysis
         │
         ├─→ Apply rule-based detection
         │
         ├─→ Calculate risk score
         │
         ▼
Store result in Redis + PostgreSQL
         │
         ▼
Return validation result to VS Code
         │
         ▼
Display inline warnings/suggestions
```

### Technical Debt Analysis Flow

```
User triggers codebase scan
         │
         ▼
POST /api/v1/debt/analyze
         │
         ▼
Technical Debt Service
         │
         ├─→ Clone repository to temp storage
         │
         ├─→ Parse files and generate AST
         │
         ├─→ Calculate complexity metrics
         │
         ├─→ Detect code smells
         │
         ├─→ Query Neo4j for dependency impact
         │
         ├─→ Send to Claude for business logic analysis
         │
         ├─→ Calculate financial impact
         │
         ├─→ Store in PostgreSQL + Neo4j
         │
         ▼
Generate prioritized report
         │
         ▼
Return to web dashboard
```

### Onboarding Flow

```
New developer joins team
         │
         ▼
POST /api/v1/onboarding/initialize
         │
         ▼
Onboarding Service
         │
         ├─→ Analyze codebase structure
         │
         ├─→ Query Neo4j for architecture graph
         │
         ├─→ Generate embeddings for key components
         │
         ├─→ Send to Claude for explanations
         │
         ├─→ Create interactive tour
         │
         ├─→ Store in PostgreSQL + Pinecone
         │
         ▼
Return tour to VS Code Extension
         │
         ▼
Developer follows guided tour
         │
         ▼
POST /api/v1/onboarding/progress (track completion)
```

## Security Architecture

### Authentication & Authorization

**Authentication:**
- JWT tokens with 24-hour expiration
- Refresh tokens with 30-day expiration
- Multi-factor authentication (TOTP)
- SSO integration (SAML 2.0, OAuth 2.0)

**Authorization:**
- Role-Based Access Control (RBAC)
- Roles: Admin, Manager, Developer, Viewer
- Resource-level permissions
- Organization-level isolation

**Implementation:**
```python
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer

security = HTTPBearer()

async def get_current_user(token: str = Depends(security)):
    try:
        payload = jwt.decode(token.credentials, SECRET_KEY)
        user = await db.get_user(payload["user_id"])
        if not user:
            raise HTTPException(status_code=401)
        return user
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
```

### Data Encryption

**In Transit:**
- TLS 1.3 for all API communications
- Certificate pinning for mobile apps
- Encrypted WebSocket connections

**At Rest:**
- AES-256 encryption for sensitive data
- Encrypted database volumes
- Encrypted S3 buckets with KMS
- Encrypted Redis with AUTH

### Network Security

**Architecture:**
- VPC with private subnets for databases
- Public subnets for API Gateway only
- Security groups with least privilege
- WAF rules for common attacks
- DDoS protection with CloudFlare

## Deployment Architecture

### Kubernetes Configuration

**Cluster Setup:**
- Multi-zone deployment for HA
- Node pools: API (4 nodes), Workers (8 nodes)
- Auto-scaling: 4-20 nodes based on load
- Resource quotas per namespace

**Namespaces:**
- `production`: Production workloads
- `staging`: Staging environment
- `monitoring`: Observability stack
- `ingress`: Ingress controllers

**Deployments:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: security-guardian
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: security-guardian
  template:
    metadata:
      labels:
        app: security-guardian
    spec:
      containers:
      - name: security-guardian
        image: codexis/security-guardian:v1.0.0
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
        env:
        - name: CLAUDE_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-keys
              key: claude-api-key
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### CI/CD Pipeline

**Tools:** GitHub Actions, ArgoCD

**Pipeline Stages:**
1. Code commit to GitHub
2. Run tests (pytest, jest)
3. Security scanning (Snyk, Trivy)
4. Build Docker images
5. Push to container registry
6. Update Kubernetes manifests
7. ArgoCD auto-sync to cluster
8. Run smoke tests
9. Notify team on Slack

### Monitoring & Observability

**Stack:** Prometheus, Grafana, ELK, Jaeger

**Metrics:**
- API latency (p50, p95, p99)
- Request rate and error rate
- Database query performance
- Cache hit/miss ratio
- Claude API usage and costs
- Resource utilization (CPU, memory)

**Logging:**
- Structured JSON logs
- Centralized with Elasticsearch
- Log levels: DEBUG, INFO, WARN, ERROR
- Retention: 30 days hot, 90 days cold

**Tracing:**
- Distributed tracing with Jaeger
- Trace all API requests
- Track Claude API calls
- Database query tracing

**Alerting:**
- PagerDuty integration
- Alert on: API errors >1%, latency >1s, downtime
- Escalation policies by severity

## Performance Optimization

### Caching Strategy

**Multi-Level Cache:**
1. Browser cache (static assets)
2. CDN cache (CloudFlare)
3. Redis cache (API responses)
4. Application cache (in-memory)

**Cache Invalidation:**
- Time-based (TTL)
- Event-based (on code changes)
- Manual purge via API

### Database Optimization

**PostgreSQL:**
- Connection pooling (max 100 connections)
- Query optimization with EXPLAIN ANALYZE
- Indexes on frequently queried columns
- Partitioning for large tables (audit_logs)
- Read replicas for analytics queries

**Neo4j:**
- Indexes on node properties
- Query plan caching
- Batch operations for bulk imports
- Periodic graph compaction

**Pinecone:**
- Batch upserts (100 vectors/batch)
- Metadata filtering for faster queries
- Index sharding for scale

### API Optimization

**Techniques:**
- Response compression (gzip)
- Pagination for large result sets
- Field selection (GraphQL-style)
- Request batching
- Async processing for heavy operations

## Disaster Recovery

### Backup Strategy

**Databases:**
- PostgreSQL: Daily full backup, hourly incremental
- Neo4j: Daily snapshot
- Redis: RDB snapshots every 6 hours

**Retention:**
- Daily backups: 30 days
- Weekly backups: 90 days
- Monthly backups: 1 year

### Recovery Procedures

**RTO (Recovery Time Objective):** 1 hour
**RPO (Recovery Point Objective):** 15 minutes

**Steps:**
1. Detect failure via monitoring
2. Trigger automated failover
3. Restore from latest backup if needed
4. Verify data integrity
5. Resume normal operations
6. Post-mortem analysis

## Cost Optimization

### Estimated Monthly Costs (100 customers)

- Kubernetes cluster: $5,000
- Databases (managed): $3,000
- Claude API usage: $8,000
- Storage (S3): $500
- Networking: $1,000
- Monitoring: $500
- **Total: ~$18,000/month**

### Optimization Strategies

- Reserved instances for predictable workloads
- Spot instances for batch processing
- Aggressive caching to reduce API calls
- Data compression and deduplication
- Auto-scaling to match demand

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React, TypeScript | Web application |
| IDE | VS Code Extension API | Developer integration |
| API Gateway | Kong | Routing, auth, rate limiting |
| Backend | FastAPI, Python 3.11 | Business logic |
| AI/ML | Claude Opus 4.5 | Code analysis |
| Vector DB | Pinecone | Semantic search |
| Graph DB | Neo4j | Dependency mapping |
| Cache | Redis | Performance |
| RDBMS | PostgreSQL | Structured data |
| Storage | AWS S3 | Object storage |
| Container | Docker | Packaging |
| Orchestration | Kubernetes | Deployment |
| CI/CD | GitHub Actions, ArgoCD | Automation |
| Monitoring | Prometheus, Grafana | Observability |
| Logging | ELK Stack | Log management |
| Tracing | Jaeger | Distributed tracing |

## Development Guidelines

### Code Standards

- Python: PEP 8, type hints, docstrings
- TypeScript: ESLint, Prettier
- Git: Conventional commits
- Testing: 80%+ coverage
- Documentation: OpenAPI specs

### Development Workflow

1. Create feature branch
2. Write tests first (TDD)
3. Implement feature
4. Run local tests
5. Create pull request
6. Code review (2 approvals)
7. Merge to main
8. Auto-deploy to staging
9. Manual promotion to production

## Future Enhancements

### Phase 2 Features
- Multi-language support (Spanish, German, Japanese)
- Mobile apps (iOS, Android)
- IntelliJ IDEA plugin
- GitHub App integration
- Slack bot for notifications

### Phase 3 Features
- Custom AI model training
- On-premise deployment option
- Advanced analytics with ML
- Automated code refactoring
- Team collaboration features

## Conclusion

This design provides a scalable, secure, and performant foundation for Codexis. The architecture supports the core features while allowing for future expansion and optimization based on customer feedback and market demands.
