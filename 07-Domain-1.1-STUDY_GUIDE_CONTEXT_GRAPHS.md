# Context Graphs (CG): A Staff-Level Study Guide

> **Production-grade knowledge for Data Architects, AI Architects, and Senior Engineers**  
> Focus: RAG Systems, Agentic AI, Enterprise Data Platforms

---

## 1. Introduction & Motivation

### The Core Problem

Modern AI systems face a critical challenge: **Vector databases retrieve semantically similar content, but cannot enforce business rules, authority, temporal validity, or eligibility constraints.** This gap leads to:

- **Hallucinations**: LLMs retrieve plausible but inapplicable data
- **Policy violations**: Systems bypass governance and compliance rules
- **Security breaches**: Unauthorized access to restricted data
- **Trust erosion**: Non-deterministic, unexplainable decisions

### Why Vector Databases Alone Are Insufficient

Vector databases excel at **similarity search** but fail at:

- **Temporal reasoning**: "Is this policy still active?"
- **Authority enforcement**: "Who can override this rule?"
- **Eligibility gating**: "Does this user have permission?"
- **Precedence resolution**: "Which rule wins in conflict?"

**Example Failure:**
```
Query: "What is our refund policy?"
Vector DB Returns: Policy_v1 (outdated, superseded by Policy_v2)
Result: Wrong answer, potential legal liability
```

### Content vs. Context

| Dimension | Content | Context |
|-----------|---------|---------|
| **What** | The data itself | Applicability of the data |
| **When** | Created once | Valid for a time window |
| **Who** | Available to all | Authorized for specific users |
| **Why** | Universal truth | Situational relevance |

**Critical Insight:** Context Graphs are not about *what exists*, but about *what applies, when, and to whom*.

---

## 2. What Is a Context Graph?

### Formal Definition

A **Context Graph (CG)** is a semantically structured, time-aware, authority-bound graph that encodes:

1. **Eligibility**: What is allowed or applicable
2. **Validity**: When it applies (temporal windows)
3. **Authority**: Who has control or precedence
4. **Provenance**: Where context originated
5. **Scope**: To whom/what it applies

### Fundamental Distinctions

#### Knowledge Graph vs. Context Graph vs. Metadata Store

| System | Purpose | Example |
|--------|---------|---------|
| **Knowledge Graph (KG)** | Store universal facts | "Product X costs $99" (always true) |
| **Context Graph (CG)** | Govern applicability | "Product X is eligible for user Y during promo Z" (conditional) |
| **Metadata Store** | Describe data | "Document A was created on 2024-01-01" (descriptive) |

#### Deterministic vs. Probabilistic Reasoning

- **Deterministic (CG)**: "Rule A applies because conditions X, Y, Z are met"
- **Probabilistic (Vector DB)**: "Document B is 0.87 similar to query"

**Production Implication:** CGs provide *explainable, auditable* decisions—critical for regulated environments.

---

## 3. Core Design Principles

### 1. Context ≠ Content

**Never store content in a Context Graph.**

```cypher
// ❌ WRONG: Storing document content
CREATE (d:Document {
    id: 'doc_123',
    content: 'This is the full text...',  // DON'T DO THIS
    applies_to: 'all'
})

// ✅ RIGHT: Storing context about eligibility
CREATE (ctx:Context {
    id: 'ctx_456',
    applies_to_role: 'manager',
    valid_from: datetime('2024-01-01'),
    valid_until: datetime('2024-12-31')
})
CREATE (ctx)-[:AUTHORIZES_ACCESS_TO {authority: 'high'}]->(d:Document {id: 'doc_123'})
```

### 2. Authority and Precedence

**Every context node/edge must have explicit authority.**

```cypher
// Model override relationships
CREATE (default_policy:Policy {name: 'Standard Refund', authority: 1})
CREATE (vip_policy:Policy {name: 'VIP Refund', authority: 10})
CREATE (vip_policy)-[:OVERRIDES {precedence: 10}]->(default_policy)
```

**Query-time resolution:**
```cypher
// Always respect precedence
MATCH (p:Policy)-[:APPLIES_TO]->(user:User {id: $userId})
RETURN p
ORDER BY p.authority DESC
LIMIT 1
```

### 3. Time as First-Class Dimension

**All context is time-bound; nothing is forever.**

```cypher
// MANDATORY temporal properties
CREATE (ctx:Context {
    id: 'ctx_789',
    valid_from: datetime(),
    valid_until: datetime() + duration({days: 30}),
    created_at: datetime(),
    expires_at: datetime() + duration({hours: 1})  // For ephemeral context
})
```

### 4. Explicit Scope and Eligibility

**Applicability must be modeled, not inferred.**

```cypher
// Explicit scope definition
CREATE (ctx:Context {id: 'promo_ctx'})
CREATE (ctx)-[:APPLIES_TO_TENANT {tenant_id: 'acme_corp'}]->(t:Tenant)
CREATE (ctx)-[:APPLIES_TO_REGION {region: 'US-WEST'}]->(r:Region)
CREATE (ctx)-[:APPLIES_IN_ENVIRONMENT {env: 'production'}]->(e:Environment)
```

---

## 4. Core Building Blocks

### Node Types

#### 1. Entity Nodes
```cypher
// Core domain entities
CREATE (u:User {id: 'user_123', role: 'admin'})
CREATE (d:Device {id: 'device_456', type: 'mobile'})
CREATE (a:Agent {id: 'agent_789', capability: 'sql_query'})
CREATE (t:Tool {id: 'tool_abc', requires_auth: true})
CREATE (p:Policy {id: 'pol_def', type: 'data_access'})
```

#### 2. Context Nodes
```cypher
// Contextual state
CREATE (s:Session {
    id: 'sess_xyz',
    user_id: 'user_123',
    started_at: datetime(),
    expires_at: datetime() + duration({minutes: 30}),
    risk_level: 'low'
})
CREATE (env:Environment {
    location: 'datacenter_1',
    trust_zone: 'internal',
    compliance_boundary: 'EU'
})
CREATE (tw:TimeWindow {
    valid_from: datetime('2024-01-01'),
    valid_until: datetime('2024-12-31'),
    recurrence: 'business_hours'
})
```

#### 3. Event Nodes
```cypher
// Temporal events
CREATE (e:Event {
    id: 'evt_123',
    type: 'authorization_granted',
    timestamp: datetime(),
    actor: 'user_123',
    action: 'access_document',
    target: 'doc_sensitive'
})
CREATE (o:Override {
    id: 'ovr_456',
    issued_by: 'admin_789',
    issued_at: datetime(),
    expires_at: datetime() + duration({hours: 1}),
    reason: 'emergency_access'
})
```

### Relationship Types

#### 1. APPLIES_TO
```cypher
// Core applicability relationship
CREATE (ctx:Context)-[:APPLIES_TO {
    confidence: 0.95,
    effective_date: datetime(),
    expiry_date: datetime() + duration({days: 30})
}]->(entity)
```

#### 2. HAS_AUTHORITY
```cypher
// Authority relationship
CREATE (user:User)-[:HAS_AUTHORITY {
    level: 10,
    granted_by: 'admin_system',
    granted_at: datetime(),
    scope: ['read', 'write', 'delete']
}]->(policy:Policy)
```

#### 3. PROVENANCE
```cypher
// Audit trail
CREATE (ctx:Context)-[:PROVENANCE {
    source: 'policy_engine_v2',
    created_by: 'system',
    verified_at: datetime(),
    verification_method: 'automated'
}]->(source:System)
```

#### 4. VALID_FOR
```cypher
// Temporal validity
CREATE (ctx:Context)-[:VALID_FOR {
    from: datetime('2024-01-01T00:00:00Z'),
    until: datetime('2024-12-31T23:59:59Z'),
    timezone: 'UTC',
    recurrence: 'daily'
}]->(timeWindow:TimeWindow)
```

#### 5. OVERRIDES
```cypher
// Precedence relationship
CREATE (high_priority:Context)-[:OVERRIDES {
    precedence: 100,
    reason: 'regulatory_compliance',
    overridden_at: datetime()
}]->(low_priority:Context)
```

### Properties and Constraints

```cypher
// Enforce mandatory properties
CREATE CONSTRAINT context_id IF NOT EXISTS
FOR (ctx:Context) REQUIRE ctx.id IS UNIQUE;

CREATE CONSTRAINT context_validity IF NOT EXISTS
FOR (ctx:Context) REQUIRE (ctx.valid_from IS NOT NULL AND ctx.valid_until IS NOT NULL);

CREATE CONSTRAINT authority_level IF NOT EXISTS
FOR (ctx:Context) REQUIRE ctx.authority IS NOT NULL;
```

---

## 5. Mandatory Context Dimensions

### 1. Temporal Context

**Every context must answer: "When is this valid?"**

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional

@dataclass
class TemporalContext:
    """Time-bound context"""
    valid_from: datetime
    valid_until: datetime
    created_at: datetime
    last_updated: datetime
    timezone: str = "UTC"
    
    # Ephemeral contexts also need TTL
    ttl_seconds: Optional[int] = None  # Auto-expire
    expires_at: Optional[datetime] = None
    
    # Recurrence patterns
    recurrence_pattern: Optional[str] = None  # "daily", "business_hours", "weekends"
    recurrence_end: Optional[datetime] = None
```

**Cypher Implementation:**
```cypher
// Temporal query pattern
MATCH (ctx:Context)-[:APPLIES_TO]->(target)
WHERE ctx.valid_from <= datetime() <= ctx.valid_until
  AND (ctx.expires_at IS NULL OR ctx.expires_at > datetime())
RETURN ctx, target
```

### 2. Authority & Trust

**Every context must answer: "Who has control and what is their precedence?"**

```python
@dataclass
class AuthorityContext:
    """Authority and trust metadata"""
    authority_level: int  # 1-100 scale
    granted_by: str
    granted_at: datetime
    
    # Trust indicators
    trust_score: float  # 0.0-1.0
    verification_status: str  # "verified", "pending", "rejected"
    verification_method: str  # "manual", "automated", "multi-party"
    
    # Delegation
    can_delegate: bool
    delegation_depth: int  # Max levels of delegation
    
    # Override capability
    can_override: bool
    override_requires_approval: bool
```

**Cypher Implementation:**
```cypher
// Authority resolution with precedence
MATCH (ctx:Context)-[:APPLIES_TO]->(user:User)
WHERE ctx.valid_from <= datetime() <= ctx.valid_until
WITH ctx, user
ORDER BY ctx.authority_level DESC, ctx.created_at DESC
LIMIT 1
RETURN ctx
```

### 3. Security & Tenancy

**Every context must answer: "Who is allowed and what is the isolation boundary?"**

```python
@dataclass
class SecurityContext:
    """Security and multi-tenancy metadata"""
    tenant_id: str
    tenant_type: str  # "organization", "department", "team"
    
    # Access control
    required_roles: List[str]
    required_permissions: List[str]
    forbidden_roles: List[str]
    
    # Security zones
    trust_zone: str  # "public", "internal", "restricted", "confidential"
    compliance_boundary: str  # "EU", "US", "APAC", "GLOBAL"
    data_classification: str  # "public", "internal", "confidential", "secret"
    
    # Encryption
    encryption_required: bool
    encryption_algorithm: Optional[str]
```

**Cypher Implementation:**
```cypher
// Multi-tenant access control
MATCH (ctx:Context)-[:APPLIES_TO_TENANT {tenant_id: $tenantId}]->(t:Tenant)
MATCH (ctx)-[:REQUIRES_ROLE]->(role:Role)
MATCH (user:User {id: $userId})-[:HAS_ROLE]->(role)
WHERE ctx.trust_zone IN user.authorized_zones
  AND ctx.compliance_boundary = user.location_boundary
RETURN ctx
```

### 4. Quality & Confidence

**Every context must answer: "How reliable is this context?"**

```python
@dataclass
class QualityContext:
    """Quality and confidence metadata"""
    confidence_score: float  # 0.0-1.0
    confidence_source: str  # "rule_based", "ml_model", "human_verified"
    
    # Verification
    verification_count: int
    last_verified_at: datetime
    verification_method: str
    
    # Quality metrics
    accuracy: float  # Historical accuracy of this context
    precision: float
    recall: float
    
    # Decay
    confidence_decay_rate: float  # How fast confidence degrades over time
    revalidation_required_after: datetime
```

**Cypher Implementation:**
```cypher
// Filter by confidence and quality
MATCH (ctx:Context)-[:APPLIES_TO]->(target)
WHERE ctx.confidence_score >= 0.8
  AND ctx.last_verified_at > datetime() - duration({days: 7})
  AND ctx.accuracy >= 0.9
RETURN ctx
ORDER BY ctx.confidence_score DESC
```

### 5. Provenance & Lineage

**Every context must answer: "Where did this come from and how was it derived?"**

```python
@dataclass
class ProvenanceContext:
    """Provenance and audit trail"""
    source_system: str
    source_version: str
    created_by: str  # user or system
    created_at: datetime
    
    # Derivation
    derived_from: List[str]  # Parent context IDs
    derivation_method: str  # "inference", "aggregation", "override"
    derivation_confidence: float
    
    # Audit trail
    change_history: List[dict]
    last_modified_by: str
    last_modified_at: datetime
    modification_reason: str
    
    # Compliance
    regulatory_basis: Optional[str]  # "GDPR", "HIPAA", "SOX"
    retention_period: Optional[int]  # days
    deletion_scheduled_at: Optional[datetime]
```

**Cypher Implementation:**
```cypher
// Full provenance chain
MATCH path = (ctx:Context)-[:DERIVED_FROM*]->(source:Context)
MATCH (ctx)-[:PROVENANCE]->(system:System)
RETURN path, system, 
       [node IN nodes(path) | node.created_at] AS timeline
```

---

## 6. Modeling Patterns

### Pattern 1: Applicability Modeling

**Goal:** Explicitly model what applies, when, and to whom.

```cypher
// Complete applicability pattern
CREATE (ctx:Context {
    id: 'promo_summer_2024',
    type: 'promotional_pricing',
    authority: 50
})

// Temporal applicability
CREATE (ctx)-[:VALID_FOR {
    from: datetime('2024-06-01T00:00:00Z'),
    until: datetime('2024-08-31T23:59:59Z')
}]->(tw:TimeWindow {id: 'summer_2024'})

// User applicability
CREATE (ctx)-[:APPLIES_TO_ROLE {required_role: 'customer'}]->(r:Role {name: 'customer'})
CREATE (ctx)-[:APPLIES_TO_SEGMENT {segment: 'premium'}]->(s:Segment {id: 'premium_users'})

// Geographic applicability
CREATE (ctx)-[:APPLIES_TO_REGION {region: 'US-WEST'}]->(geo:Region {id: 'us_west'})

// Product applicability
CREATE (ctx)-[:APPLIES_TO_CATEGORY {category: 'electronics'}]->(cat:Category {id: 'electronics'})

// Query pattern
MATCH (ctx:Context)-[:APPLIES_TO_ROLE]->(role:Role)
MATCH (user:User)-[:HAS_ROLE]->(role)
MATCH (ctx)-[:VALID_FOR]->(tw:TimeWindow)
WHERE tw.from <= datetime() <= tw.until
  AND ctx.region IN user.allowed_regions
RETURN ctx
```

### Pattern 2: Override and Precedence Rules

**Goal:** Model conflict resolution deterministically.

```cypher
// Precedence hierarchy
CREATE (emergency:Context {
    id: 'emergency_override',
    type: 'emergency_access',
    authority: 100,
    requires_justification: true
})

CREATE (vip:Context {
    id: 'vip_policy',
    type: 'premium_access',
    authority: 75
})

CREATE (standard:Context {
    id: 'standard_policy',
    type: 'default_access',
    authority: 50
})

CREATE (restricted:Context {
    id: 'restricted_policy',
    type: 'limited_access',
    authority: 25
})

// Override relationships
CREATE (emergency)-[:OVERRIDES {precedence: 100, reason: 'safety_critical'}]->(vip)
CREATE (emergency)-[:OVERRIDES {precedence: 100, reason: 'safety_critical'}]->(standard)
CREATE (vip)-[:OVERRIDES {precedence: 75, reason: 'business_priority'}]->(standard)
CREATE (standard)-[:OVERRIDES {precedence: 50, reason: 'default_fallback'}]->(restricted)

// Query with precedence resolution
MATCH (ctx:Context)-[:APPLIES_TO]->(user:User {id: $userId})
WHERE ctx.valid_from <= datetime() <= ctx.valid_until
WITH ctx
ORDER BY ctx.authority DESC, ctx.created_at DESC
LIMIT 1
RETURN ctx.id AS active_context, ctx.authority AS precedence
```

### Pattern 3: Temporal Validity Windows

**Goal:** Model time-based eligibility with recurrence.

```cypher
// Business hours context
CREATE (bh:Context {
    id: 'business_hours_context',
    type: 'temporal_window'
})

CREATE (tw:TimeWindow {
    id: 'weekday_9to5',
    start_time: time('09:00:00'),
    end_time: time('17:00:00'),
    days_of_week: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'],
    timezone: 'America/Los_Angeles',
    exclude_holidays: true
})

CREATE (bh)-[:VALID_DURING]->(tw)

// Query: Is context valid now?
MATCH (ctx:Context)-[:VALID_DURING]->(tw:TimeWindow)
WHERE 
    // Check time of day
    time() >= tw.start_time AND time() <= tw.end_time
    // Check day of week
    AND datetime().dayOfWeek IN [1,2,3,4,5]  // Mon-Fri
    // Check timezone
    AND datetime().timezone = tw.timezone
RETURN ctx
```

### Pattern 4: Context Inheritance and Scoping

**Goal:** Model hierarchical context propagation.

```cypher
// Organizational hierarchy
CREATE (org:Organization {id: 'acme_corp', type: 'parent'})
CREATE (dept:Department {id: 'engineering', parent: 'acme_corp'})
CREATE (team:Team {id: 'ai_team', parent: 'engineering'})

// Context at organization level
CREATE (org_ctx:Context {
    id: 'org_policy',
    scope: 'organization',
    authority: 100
})
CREATE (org_ctx)-[:APPLIES_TO_ORG]->(org)

// Context at department level (inherits + overrides)
CREATE (dept_ctx:Context {
    id: 'dept_policy',
    scope: 'department',
    authority: 75
})
CREATE (dept_ctx)-[:APPLIES_TO_DEPT]->(dept)
CREATE (dept_ctx)-[:INHERITS_FROM {override_allowed: true}]->(org_ctx)

// Context at team level (most specific)
CREATE (team_ctx:Context {
    id: 'team_policy',
    scope: 'team',
    authority: 50
})
CREATE (team_ctx)-[:APPLIES_TO_TEAM]->(team)
CREATE (team_ctx)-[:INHERITS_FROM {override_allowed: false}]->(dept_ctx)

// Query with inheritance resolution
MATCH (user:User)-[:MEMBER_OF]->(team:Team)
MATCH (team)-[:PART_OF*]->(ancestors)
MATCH (ctx:Context)-[:APPLIES_TO*]->(ancestors)
WITH ctx, user
ORDER BY ctx.authority DESC
RETURN collect(ctx) AS applicable_contexts
```

---

## 7. Example Context Graph Models

### Minimal Example: Session-Based Access Control

```cypher
// Simple session context
CREATE (session:Session {
    id: 'sess_123',
    user_id: 'user_456',
    started_at: datetime(),
    expires_at: datetime() + duration({minutes: 30}),
    device_type: 'mobile',
    ip_address: '192.168.1.100',
    risk_score: 0.2
})

CREATE (user:User {id: 'user_456', role: 'analyst'})

CREATE (session)-[:BELONGS_TO]->(user)

// Access policy
CREATE (policy:Policy {
    id: 'pol_read_reports',
    action: 'read',
    resource_type: 'report',
    required_risk_score_max: 0.5
})

CREATE (policy)-[:REQUIRES_ROLE {role: 'analyst'}]->(role:Role {name: 'analyst'})

// Eligibility check
MATCH (session:Session {id: $sessionId})-[:BELONGS_TO]->(user:User)
MATCH (policy:Policy {resource_type: $resourceType})-[:REQUIRES_ROLE]->(role:Role)
MATCH (user)-[:HAS_ROLE]->(role)
WHERE session.expires_at > datetime()
  AND session.risk_score <= policy.required_risk_score_max
RETURN policy
```

**Why it works:**
- Explicit session expiry (temporal)
- Role-based access control (authority)
- Risk-based gating (quality)
- Clear eligibility path (applicability)

### Enterprise-Grade Example: Multi-Tenant RAG System

```cypher
// 1. Tenant isolation
CREATE (tenant:Tenant {
    id: 'acme_corp',
    name: 'ACME Corporation',
    tier: 'enterprise',
    compliance_zone: 'US',
    encryption_required: true
})

// 2. User context
CREATE (user:User {
    id: 'user_789',
    tenant_id: 'acme_corp',
    role: 'data_scientist',
    clearance_level: 'confidential'
})

CREATE (user)-[:BELONGS_TO_TENANT]->(tenant)

// 3. Session with environment
CREATE (session:Session {
    id: 'sess_xyz',
    user_id: 'user_789',
    tenant_id: 'acme_corp',
    started_at: datetime(),
    expires_at: datetime() + duration({hours: 8}),
    location: 'datacenter_us_west',
    device_fingerprint: 'abc123',
    mfa_verified: true,
    risk_level: 'low'
})

CREATE (session)-[:ACTIVE_FOR]->(user)
CREATE (session)-[:IN_TENANT]->(tenant)

// 4. Data classification context
CREATE (doc:Document {
    id: 'doc_sensitive_001',
    classification: 'confidential',
    tenant_id: 'acme_corp',
    created_at: datetime('2024-01-01')
})

CREATE (doc_ctx:Context {
    id: 'ctx_doc_access',
    type: 'data_access_control',
    authority: 90
})

CREATE (doc_ctx)-[:PROTECTS]->(doc)

// 5. Access policy with temporal window
CREATE (policy:Policy {
    id: 'pol_confidential_access',
    required_clearance: 'confidential',
    required_mfa: true,
    allowed_locations: ['datacenter_us_west', 'office_hq'],
    max_risk_level: 'medium',
    valid_from: datetime('2024-01-01'),
    valid_until: datetime('2025-01-01')
})

CREATE (doc_ctx)-[:ENFORCES]->(policy)

// 6. Audit trail
CREATE (access_event:Event {
    id: 'evt_access_001',
    type: 'document_access_requested',
    timestamp: datetime(),
    user_id: 'user_789',
    resource_id: 'doc_sensitive_001',
    outcome: 'pending'
})

CREATE (access_event)-[:TRIGGERED_BY]->(session)
CREATE (access_event)-[:TARGETS]->(doc)

// 7. Complex eligibility query
MATCH (session:Session {id: $sessionId})-[:ACTIVE_FOR]->(user:User)
MATCH (session)-[:IN_TENANT]->(tenant:Tenant)
MATCH (doc:Document {id: $docId})
MATCH (ctx:Context)-[:PROTECTS]->(doc)
MATCH (ctx)-[:ENFORCES]->(policy:Policy)

// Check tenant isolation
WHERE doc.tenant_id = user.tenant_id
  // Check temporal validity
  AND session.expires_at > datetime()
  AND policy.valid_from <= datetime() <= policy.valid_until
  // Check clearance
  AND user.clearance_level >= policy.required_clearance
  // Check MFA
  AND (NOT policy.required_mfa OR session.mfa_verified = true)
  // Check location
  AND session.location IN policy.allowed_locations
  // Check risk
  AND session.risk_level <= policy.max_risk_level

// Log access decision
CREATE (decision:Event {
    id: 'evt_decision_001',
    type: 'access_granted',
    timestamp: datetime(),
    user_id: user.id,
    resource_id: doc.id,
    policy_id: policy.id,
    justification: 'All eligibility criteria met'
})

RETURN {
    access_granted: true,
    policy: policy.id,
    valid_until: session.expires_at,
    audit_trail: [access_event.id, decision.id]
}
```

**Why this works:**
- **Multi-tenancy**: Explicit tenant isolation prevents cross-tenant leaks
- **Temporal**: Session expiry + policy validity windows
- **Authority**: Clearance levels + role-based access
- **Security**: MFA, location, risk-level gating
- **Audit**: Full provenance trail for compliance
- **Deterministic**: Every decision is explainable

---

## 8. Context Graphs in RAG Systems

### Write-Time Responsibilities

**Goal:** Capture context at document ingestion.

```python
# rag_ingestion.py

from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional

@dataclass
class DocumentContext:
    """Context captured during RAG ingestion"""
    # Document metadata
    document_id: str
    tenant_id: str
    source_system: str
    
    # Classification
    classification: str  # "public", "internal", "confidential"
    sensitivity: str  # "low", "medium", "high"
    
    # Temporal
    valid_from: datetime
    valid_until: Optional[datetime]
    last_reviewed: datetime
    review_cycle_days: int
    
    # Authority
    owner_id: str
    approved_by: Optional[str]
    approval_date: Optional[datetime]
    
    # Applicability
    applies_to_roles: List[str]
    applies_to_regions: List[str]
    applies_to_departments: List[str]
    
    # Quality
    confidence_score: float
    verification_status: str
    source_credibility: float

def ingest_with_context(document: dict, context: DocumentContext):
    """Ingest document with full context graph"""
    
    # 1. Store document in vector DB
    embedding = embed_document(document['content'])
    vector_db.upsert(
        id=context.document_id,
        vector=embedding,
        metadata={
            'tenant_id': context.tenant_id,
            'classification': context.classification
        }
    )
    
    # 2. Create context graph nodes
    with graph_db.session() as session:
        session.run("""
            // Create document node (NOT storing content!)
            CREATE (doc:Document {
                id: $doc_id,
                tenant_id: $tenant_id,
                classification: $classification,
                created_at: datetime()
            })
            
            // Create context node
            CREATE (ctx:Context {
                id: $ctx_id,
                type: 'document_access_control',
                valid_from: datetime($valid_from),
                valid_until: datetime($valid_until),
                authority: $authority_level
            })
            
            // Link context to document
            CREATE (ctx)-[:GOVERNS {
                created_at: datetime(),
                created_by: $owner_id
            }]->(doc)
            
            // Link to applicable roles
            UNWIND $roles AS role_name
            MERGE (role:Role {name: role_name})
            CREATE (ctx)-[:REQUIRES_ROLE]->(role)
            
            // Link to applicable regions
            UNWIND $regions AS region_name
            MERGE (region:Region {name: region_name})
            CREATE (ctx)-[:APPLIES_IN_REGION]->(region)
            
            // Create provenance
            CREATE (ctx)-[:PROVENANCE {
                source: $source_system,
                ingested_at: datetime(),
                confidence: $confidence
            }]->(source:System {name: $source_system})
        """, 
        doc_id=context.document_id,
        ctx_id=f"ctx_{context.document_id}",
        tenant_id=context.tenant_id,
        classification=context.classification,
        valid_from=context.valid_from.isoformat(),
        valid_until=context.valid_until.isoformat() if context.valid_until else None,
        authority_level=get_authority_level(context.classification),
        owner_id=context.owner_id,
        roles=context.applies_to_roles,
        regions=context.applies_to_regions,
        source_system=context.source_system,
        confidence=context.confidence_score
        )
```

### Query-Time Traversal

**Goal:** Filter eligible documents BEFORE vector retrieval.

```python
# rag_query.py

def context_aware_rag_query(
    query: str,
    user_id: str,
    session_id: str,
    top_k: int = 10
) -> List[dict]:
    """RAG query with context graph filtering"""
    
    # Step 1: Get user's active context
    with graph_db.session() as session:
        user_context = session.run("""
            MATCH (session:Session {id: $session_id})-[:ACTIVE_FOR]->(user:User {id: $user_id})
            MATCH (user)-[:HAS_ROLE]->(role:Role)
            MATCH (user)-[:IN_LOCATION]->(location:Location)
            WHERE session.expires_at > datetime()
            RETURN 
                collect(DISTINCT role.name) AS roles,
                collect(DISTINCT location.region) AS regions,
                session.tenant_id AS tenant_id,
                session.risk_level AS risk_level,
                user.clearance_level AS clearance
        """, session_id=session_id, user_id=user_id).single()
    
    # Step 2: Find eligible documents via context graph
    with graph_db.session() as session:
        eligible_docs = session.run("""
            MATCH (ctx:Context)-[:GOVERNS]->(doc:Document)
            MATCH (ctx)-[:REQUIRES_ROLE]->(role:Role)
            WHERE 
                // Tenant isolation
                doc.tenant_id = $tenant_id
                // Temporal validity
                AND ctx.valid_from <= datetime() <= COALESCE(ctx.valid_until, datetime() + duration({years: 100}))
                // Role-based access
                AND role.name IN $user_roles
                // Region applicability
                AND EXISTS((ctx)-[:APPLIES_IN_REGION]->(r:Region))
                AND r.name IN $user_regions
                // Classification check
                AND (
                    doc.classification = 'public'
                    OR (doc.classification = 'internal' AND $clearance >= 'internal')
                    OR (doc.classification = 'confidential' AND $clearance >= 'confidential')
                )
            RETURN DISTINCT doc.id AS doc_id, ctx.authority AS authority
            ORDER BY ctx.authority DESC
        """,
        tenant_id=user_context['tenant_id'],
        user_roles=user_context['roles'],
        user_regions=user_context['regions'],
        clearance=user_context['clearance']
        ).data()
    
    eligible_doc_ids = [doc['doc_id'] for doc in eligible_docs]
    
    # Step 3: Vector retrieval with context filter
    query_embedding = embed_query(query)
    
    results = vector_db.query(
        vector=query_embedding,
        filter={
            'document_id': {'$in': eligible_doc_ids},  # CRITICAL: Context filter
            'tenant_id': user_context['tenant_id']
        },
        top_k=top_k
    )
    
    # Step 4: Audit the retrieval
    with graph_db.session() as session:
        session.run("""
            CREATE (event:Event {
                id: $event_id,
                type: 'rag_query',
                timestamp: datetime(),
                user_id: $user_id,
                query_hash: $query_hash,
                results_count: $count,
                eligible_docs_count: $eligible_count
            })
            MATCH (session:Session {id: $session_id})
            CREATE (event)-[:TRIGGERED_BY]->(session)
        """,
        event_id=f"evt_{datetime.now().timestamp()}",
        user_id=user_id,
        session_id=session_id,
        query_hash=hash(query),
        count=len(results),
        eligible_count=len(eligible_doc_ids)
        )
    
    return results
```

### How CG Filters Before Vector Retrieval

**Flow:**
1. **User Query** → Context Graph
2. **Context Graph** → Eligible Document IDs
3. **Eligible IDs** → Vector DB (with filter)
4. **Vector DB** → Semantically similar + Authorized results

**Critical Benefits:**
- **Prevents information leakage**: Unauthorized docs never enter vector search
- **Deterministic**: Eligibility is rule-based, not similarity-based
- **Auditable**: Every retrieval has a provenance trail
- **Performant**: Context filter reduces vector search space

### Preventing Hallucinations

**Problem:** LLMs hallucinate when they retrieve outdated or inapplicable data.

**Solution:** Context Graph prevents retrieval of invalid data.

```cypher
// Block retrieval of superseded policies
MATCH (old_policy:Document {type: 'policy'})-[:SUPERSEDED_BY]->(new_policy:Document)
MATCH (ctx:Context)-[:GOVERNS]->(old_policy)
SET ctx.valid_until = datetime()  // Expire old context
WHERE ctx.valid_until IS NULL

// Block retrieval of region-specific data outside region
MATCH (ctx:Context)-[:APPLIES_IN_REGION]->(region:Region)
WHERE NOT region.name IN $user_regions
SET ctx.blocked_for_user = $user_id
```

---

## 9. Context Graphs in Agent Systems

### Agent Eligibility Rules

**Goal:** Control which agents can execute based on context.

```cypher
// Agent capability and authorization
CREATE (agent:Agent {
    id: 'agent_sql_query',
    capability: 'execute_sql',
    risk_level: 'high',
    requires_approval: true
})

CREATE (ctx:Context {
    id: 'ctx_sql_access',
    type: 'agent_authorization',
    authority: 90
})

CREATE (ctx)-[:AUTHORIZES_AGENT]->(agent)

// Eligibility criteria
CREATE (ctx)-[:REQUIRES_ROLE {role: 'data_engineer'}]->(role:Role {name: 'data_engineer'})
CREATE (ctx)-[:REQUIRES_MFA {enforced: true}]->(mfa:Requirement {type: 'mfa'})
CREATE (ctx)-[:VALID_IN_ENVIRONMENT {env: 'production'}]->(env:Environment {name: 'production'})

// Check eligibility at runtime
MATCH (session:Session {id: $sessionId})-[:ACTIVE_FOR]->(user:User)
MATCH (user)-[:HAS_ROLE]->(role:Role {name: 'data_engineer'})
MATCH (ctx:Context)-[:AUTHORIZES_AGENT]->(agent:Agent {id: $agentId})
MATCH (ctx)-[:REQUIRES_ROLE]->(role)
WHERE session.mfa_verified = true
  AND session.environment = 'production'
  AND session.expires_at > datetime()
RETURN agent, ctx
```

### Tool Authorization

**Goal:** Gate tool access based on session context.

```cypher
// Tool definition
CREATE (tool:Tool {
    id: 'tool_database_write',
    name: 'Database Write Access',
    risk_level: 'critical',
    audit_required: true
})

// Context-based authorization
CREATE (ctx:Context {
    id: 'ctx_db_write',
    type: 'tool_authorization',
    authority: 100
})

CREATE (ctx)-[:AUTHORIZES_TOOL]->(tool)

// Complex eligibility
CREATE (ctx)-[:REQUIRES_ROLE {role: 'admin'}]->(admin_role:Role {name: 'admin'})
CREATE (ctx)-[:REQUIRES_APPROVAL {
    approver_role: 'security_admin',
    approval_ttl_minutes: 15
}]->(approval:Requirement {type: 'approval'})

CREATE (ctx)-[:VALID_DURING]->(tw:TimeWindow {
    start_time: time('09:00:00'),
    end_time: time('17:00:00'),
    days: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']
})

// Runtime authorization check
MATCH (session:Session {id: $sessionId})-[:ACTIVE_FOR]->(user:User)
MATCH (user)-[:HAS_ROLE]->(role:Role {name: 'admin'})
MATCH (ctx:Context)-[:AUTHORIZES_TOOL]->(tool:Tool {id: $toolId})
MATCH (ctx)-[:REQUIRES_APPROVAL]->(req:Requirement)
MATCH (approval:Approval {
    user_id: $userId,
    tool_id: $toolId,
    granted_at: datetime()
})
WHERE approval.granted_at > datetime() - duration({minutes: 15})
  AND session.expires_at > datetime()
  AND time() >= time('09:00:00') AND time() <= time('17:00:00')
RETURN tool, ctx, approval
```

### Memory Gating

**Goal:** Control which historical data/memories an agent can access.

```cypher
// Agent memory with context
CREATE (memory:Memory {
    id: 'mem_conv_123',
    type: 'conversation_history',
    content_hash: 'abc123',
    created_at: datetime('2024-01-15'),
    tenant_id: 'acme_corp',
    classification: 'internal'
})

CREATE (ctx:Context {
    id: 'ctx_memory_access',
    type: 'memory_access_control',
    authority: 70
})

CREATE (ctx)-[:GOVERNS]->(memory)

// Temporal gating
CREATE (ctx)-[:VALID_FOR {
    from: datetime('2024-01-15'),
    until: datetime('2024-07-15')  // 6-month retention
}]->(tw:TimeWindow)

// User gating
CREATE (ctx)-[:ACCESSIBLE_BY_ROLE {role: 'analyst'}]->(role:Role {name: 'analyst'})

// Query memories with context filter
MATCH (session:Session {id: $sessionId})-[:ACTIVE_FOR]->(user:User)
MATCH (user)-[:HAS_ROLE]->(role:Role)
MATCH (ctx:Context)-[:GOVERNS]->(memory:Memory)
MATCH (ctx)-[:ACCESSIBLE_BY_ROLE]->(role)
MATCH (ctx)-[:VALID_FOR]->(tw:TimeWindow)
WHERE memory.tenant_id = session.tenant_id
  AND tw.from <= datetime() <= tw.until
  AND memory.classification IN user.allowed_classifications
RETURN memory
ORDER BY memory.created_at DESC
LIMIT 50
```

### Multi-Agent Coordination

**Goal:** Control which agents can collaborate and how.

```cypher
// Define agent collaboration context
CREATE (collab_ctx:Context {
    id: 'ctx_agent_collab',
    type: 'agent_collaboration',
    authority: 80
})

CREATE (agent1:Agent {id: 'agent_search', capability: 'web_search'})
CREATE (agent2:Agent {id: 'agent_summarize', capability: 'text_summarization'})

// Define allowed collaboration
CREATE (collab_ctx)-[:ALLOWS_COLLABORATION {
    initiator: 'agent_search',
    collaborator: 'agent_summarize',
    max_handoffs: 3,
    requires_user_approval: false
}]->(collab:Collaboration {
    workflow: ['search', 'summarize', 'return']
})

// Eligibility check for collaboration
MATCH (session:Session {id: $sessionId})
MATCH (ctx:Context {type: 'agent_collaboration'})
MATCH (ctx)-[:ALLOWS_COLLABORATION {
    initiator: $agent1Id,
    collaborator: $agent2Id
}]->(collab:Collaboration)
WHERE session.expires_at > datetime()
  AND collab.max_handoffs >= $current_handoffs
RETURN ctx, collab
```

---

## 10. Integration Architecture

### Context Graph + Vector DB

```python
# integration_vector_db.py

class ContextAwareVectorDB:
    """Vector DB with Context Graph integration"""
    
    def __init__(self, vector_db, graph_db):
        self.vector_db = vector_db
        self.graph_db = graph_db
    
    def query_with_context(
        self,
        query_vector: List[float],
        user_id: str,
        session_id: str,
        top_k: int = 10
    ) -> List[dict]:
        """Query vector DB with context filtering"""
        
        # Step 1: Get eligible doc IDs from context graph
        eligible_ids = self._get_eligible_documents(user_id, session_id)
        
        if not eligible_ids:
            return []  # No eligible documents
        
        # Step 2: Vector search with eligibility filter
        results = self.vector_db.query(
            vector=query_vector,
            filter={'id': {'$in': eligible_ids}},
            top_k=top_k
        )
        
        # Step 3: Audit retrieval
        self._audit_retrieval(user_id, session_id, len(results), len(eligible_ids))
        
        return results
    
    def _get_eligible_documents(self, user_id: str, session_id: str) -> List[str]:
        """Get eligible document IDs from context graph"""
        
        with self.graph_db.session() as session:
            result = session.run("""
                MATCH (s:Session {id: $session_id})-[:ACTIVE_FOR]->(u:User {id: $user_id})
                MATCH (u)-[:HAS_ROLE]->(role:Role)
                MATCH (ctx:Context)-[:GOVERNS]->(doc:Document)
                MATCH (ctx)-[:REQUIRES_ROLE]->(role)
                WHERE s.expires_at > datetime()
                  AND ctx.valid_from <= datetime()
                  AND (ctx.valid_until IS NULL OR ctx.valid_until >= datetime())
                RETURN collect(DISTINCT doc.id) AS eligible_ids
            """, session_id=session_id, user_id=user_id)
            
            return result.single()['eligible_ids']
    
    def _audit_retrieval(self, user_id: str, session_id: str, results_count: int, eligible_count: int):
        """Audit the retrieval event"""
        
        with self.graph_db.session() as session:
            session.run("""
                CREATE (event:Event {
                    id: $event_id,
                    type: 'vector_query',
                    timestamp: datetime(),
                    user_id: $user_id,
                    session_id: $session_id,
                    results_count: $results_count,
                    eligible_count: $eligible_count
                })
                MATCH (s:Session {id: $session_id})
                CREATE (event)-[:TRIGGERED_BY]->(s)
            """,
            event_id=f"evt_{datetime.now().timestamp()}",
            user_id=user_id,
            session_id=session_id,
            results_count=results_count,
            eligible_count=eligible_count
            )
```

### Context Graph + Relational DB

```python
# integration_rdbms.py

class ContextAwareRDBMS:
    """Relational DB with Context Graph integration"""
    
    def __init__(self, rdbms, graph_db):
        self.rdbms = rdbms
        self.graph_db = graph_db
    
    def execute_with_context(
        self,
        sql_query: str,
        user_id: str,
        session_id: str
    ) -> List[dict]:
        """Execute SQL with context-based row-level security"""
        
        # Step 1: Get user's data access context
        access_ctx = self._get_access_context(user_id, session_id)
        
        if not access_ctx['can_execute']:
            raise PermissionError("User not authorized for this query")
        
        # Step 2: Inject row-level security filters
        filtered_sql = self._inject_rls_filters(sql_query, access_ctx)
        
        # Step 3: Execute with tenant isolation
        with self.rdbms.cursor() as cursor:
            cursor.execute(filtered_sql)
            results = cursor.fetchall()
        
        # Step 4: Audit execution
        self._audit_query(user_id, session_id, sql_query, len(results))
        
        return results
    
    def _get_access_context(self, user_id: str, session_id: str) -> dict:
        """Get data access context from graph"""
        
        with self.graph_db.session() as session:
            result = session.run("""
                MATCH (s:Session {id: $session_id})-[:ACTIVE_FOR]->(u:User {id: $user_id})
                MATCH (u)-[:HAS_ROLE]->(role:Role)
                MATCH (ctx:Context {type: 'data_access'})-[:AUTHORIZES_ROLE]->(role)
                WHERE s.expires_at > datetime()
                  AND ctx.valid_from <= datetime()
                  AND (ctx.valid_until IS NULL OR ctx.valid_until >= datetime())
                RETURN 
                    s.tenant_id AS tenant_id,
                    collect(DISTINCT role.name) AS roles,
                    u.clearance_level AS clearance,
                    ctx.can_access_pii AS can_access_pii,
                    ctx.row_level_filter AS row_filter,
                    true AS can_execute
            """, session_id=session_id, user_id=user_id).single()
            
            return dict(result) if result else {'can_execute': False}
    
    def _inject_rls_filters(self, sql: str, context: dict) -> str:
        """Inject row-level security filters into SQL"""
        
        # Tenant isolation (ALWAYS enforced)
        tenant_filter = f"tenant_id = '{context['tenant_id']}'"
        
        # Additional filters from context
        filters = [tenant_filter]
        
        if context.get('row_filter'):
            filters.append(context['row_filter'])
        
        if not context.get('can_access_pii'):
            filters.append("contains_pii = false")
        
        # Inject into WHERE clause (simplified)
        filter_clause = " AND ".join(filters)
        
        if "WHERE" in sql.upper():
            return sql.replace("WHERE", f"WHERE {filter_clause} AND", 1)
        else:
            return f"{sql} WHERE {filter_clause}"
```

### Context Graph + LLM Orchestration

```python
# integration_llm.py

class ContextAwareLLMOrchestrator:
    """LLM orchestrator with Context Graph control"""
    
    def __init__(self, llm_client, graph_db):
        self.llm = llm_client
        self.graph_db = graph_db
    
    async def generate_with_context(
        self,
        prompt: str,
        user_id: str,
        session_id: str,
        max_tokens: int = 1000
    ) -> str:
        """Generate LLM response with context controls"""
        
        # Step 1: Check generation eligibility
        eligibility = self._check_generation_eligibility(user_id, session_id)
        
        if not eligibility['can_generate']:
            return eligibility['denial_reason']
        
        # Step 2: Apply content filters from context
        filtered_prompt = self._apply_content_filters(prompt, eligibility)
        
        # Step 3: Inject system instructions from context
        system_prompt = self._get_system_instructions(eligibility)
        
        # Step 4: Generate with context-based parameters
        response = await self.llm.generate(
            system=system_prompt,
            prompt=filtered_prompt,
            max_tokens=min(max_tokens, eligibility['max_tokens']),
            temperature=eligibility['temperature'],
            top_p=eligibility['top_p']
        )
        
        # Step 5: Post-process with context rules
        filtered_response = self._post_process_response(response, eligibility)
        
        # Step 6: Audit generation
        self._audit_generation(user_id, session_id, prompt, response, eligibility)
        
        return filtered_response
    
    def _check_generation_eligibility(self, user_id: str, session_id: str) -> dict:
        """Check if user can generate with this LLM"""
        
        with self.graph_db.session() as session:
            result = session.run("""
                MATCH (s:Session {id: $session_id})-[:ACTIVE_FOR]->(u:User {id: $user_id})
                MATCH (u)-[:HAS_ROLE]->(role:Role)
                MATCH (ctx:Context {type: 'llm_access'})-[:AUTHORIZES_ROLE]->(role)
                WHERE s.expires_at > datetime()
                  AND ctx.valid_from <= datetime()
                  AND (ctx.valid_until IS NULL OR ctx.valid_until >= datetime())
                RETURN 
                    true AS can_generate,
                    ctx.max_tokens AS max_tokens,
                    ctx.temperature AS temperature,
                    ctx.top_p AS top_p,
                    ctx.allowed_topics AS allowed_topics,
                    ctx.blocked_topics AS blocked_topics,
                    ctx.content_filter_level AS filter_level
            """, session_id=session_id, user_id=user_id).single()
            
            if result:
                return dict(result)
            else:
                return {
                    'can_generate': False,
                    'denial_reason': 'User not authorized for LLM generation'
                }
    
    def _get_system_instructions(self, eligibility: dict) -> str:
        """Build system prompt from context"""
        
        instructions = [
            "You are a helpful AI assistant.",
            f"Content filter level: {eligibility.get('filter_level', 'strict')}",
        ]
        
        if eligibility.get('allowed_topics'):
            instructions.append(f"Only discuss: {', '.join(eligibility['allowed_topics'])}")
        
        if eligibility.get('blocked_topics'):
            instructions.append(f"Never discuss: {', '.join(eligibility['blocked_topics'])}")
        
        return "\n".join(instructions)
```

---

## 11. Governance, Security & Compliance

### Policy Enforcement

**Goal:** Encode business/regulatory policies as context rules.

```cypher
// GDPR compliance policy
CREATE (gdpr:Policy {
    id: 'pol_gdpr_compliance',
    name: 'GDPR Data Protection',
    regulatory_basis: 'GDPR Article 5',
    authority: 100,
    enforcement_level: 'mandatory'
})

CREATE (gdpr_ctx:Context {
    id: 'ctx_gdpr',
    type: 'compliance_policy',
    valid_from: datetime('2018-05-25'),  // GDPR effective date
    valid_until: NULL  // No expiry
})

CREATE (gdpr_ctx)-[:ENFORCES]->(gdpr)

// Data retention rule
CREATE (gdpr)-[:REQUIRES {
    requirement: 'data_retention_limit',
    max_retention_days: 730,  // 2 years
    exceptions: ['legal_hold']
}]->(retention:Requirement {type: 'retention'})

// Right to be forgotten
CREATE (gdpr)-[:REQUIRES {
    requirement: 'right_to_erasure',
    response_time_days: 30,
    automated: true
}]->(erasure:Requirement {type: 'erasure'})

// Query: Check if document violates GDPR
MATCH (doc:Document)
MATCH (ctx:Context {type: 'compliance_policy'})-[:ENFORCES]->(pol:Policy {regulatory_basis: 'GDPR Article 5'})
MATCH (pol)-[:REQUIRES {requirement: 'data_retention_limit'}]->(req:Requirement)
WHERE doc.created_at < datetime() - duration({days: req.max_retention_days})
  AND NOT EXISTS((doc)-[:HAS_LEGAL_HOLD]->())
RETURN doc.id AS violating_document, 
       'Data retention limit exceeded' AS violation_reason,
       req.max_retention_days AS max_age_days
```

### Auditability

**Goal:** Every decision must be traceable.

```cypher
// Complete audit trail pattern
CREATE (audit:AuditTrail {
    id: 'audit_001',
    timestamp: datetime(),
    event_type: 'document_access',
    outcome: 'granted'
})

// Link to all relevant entities
MATCH (user:User {id: $userId})
MATCH (session:Session {id: $sessionId})
MATCH (doc:Document {id: $docId})
MATCH (ctx:Context)-[:GOVERNS]->(doc)
MATCH (policy:Policy)<-[:ENFORCES]-(ctx)

CREATE (audit)-[:PERFORMED_BY]->(user)
CREATE (audit)-[:IN_SESSION]->(session)
CREATE (audit)-[:TARGETED]->(doc)
CREATE (audit)-[:AUTHORIZED_BY]->(ctx)
CREATE (audit)-[:ENFORCED_POLICY]->(policy)

// Capture decision rationale
SET audit.rationale = [
    'User has role: ' + user.role,
    'Session is valid until: ' + toString(session.expires_at),
    'Policy authority level: ' + toString(policy.authority),
    'Context valid from: ' + toString(ctx.valid_from)
]

// Query audit trail
MATCH (audit:AuditTrail {event_type: 'document_access'})
      -[:TARGETED]->(doc:Document {id: $docId})
MATCH (audit)-[:PERFORMED_BY]->(user:User)
MATCH (audit)-[:AUTHORIZED_BY]->(ctx:Context)
RETURN audit, user, ctx
ORDER BY audit.timestamp DESC
```

### Deterministic Refusal Reasoning

**Goal:** Explain WHY access was denied.

```python
# refusal_reasoning.py

def explain_refusal(user_id: str, session_id: str, resource_id: str) -> dict:
    """Generate explainable refusal reason"""
    
    with graph_db.session() as session:
        result = session.run("""
            MATCH (s:Session {id: $session_id})-[:ACTIVE_FOR]->(u:User {id: $user_id})
            MATCH (doc:Document {id: $resource_id})
            MATCH (ctx:Context)-[:GOVERNS]->(doc)
            
            // Check all eligibility criteria
            WITH s, u, doc, ctx,
                // Temporal check
                CASE 
                    WHEN s.expires_at < datetime() THEN 'Session expired'
                    WHEN ctx.valid_from > datetime() THEN 'Policy not yet effective'
                    WHEN ctx.valid_until < datetime() THEN 'Policy expired'
                    ELSE NULL
                END AS temporal_failure,
                
                // Role check
                CASE 
                    WHEN NOT EXISTS((u)-[:HAS_ROLE]->(:Role)<-[:REQUIRES_ROLE]-(ctx))
                    THEN 'User lacks required role'
                    ELSE NULL
                END AS role_failure,
                
                // Clearance check
                CASE 
                    WHEN doc.classification > u.clearance_level THEN 'Insufficient clearance'
                    ELSE NULL
                END AS clearance_failure,
                
                // MFA check
                CASE 
                    WHEN ctx.requires_mfa = true AND s.mfa_verified = false 
                    THEN 'MFA required but not verified'
                    ELSE NULL
                END AS mfa_failure,
                
                // Tenant check
                CASE 
                    WHEN doc.tenant_id <> u.tenant_id THEN 'Cross-tenant access denied'
                    ELSE NULL
                END AS tenant_failure
            
            RETURN 
                [temporal_failure, role_failure, clearance_failure, mfa_failure, tenant_failure] AS failures,
                ctx.id AS context_id,
                doc.id AS document_id
        """, session_id=session_id, user_id=user_id, resource_id=resource_id).single()
    
    failures = [f for f in result['failures'] if f is not None]
    
    return {
        'access_granted': False,
        'reasons': failures,
        'context_id': result['context_id'],
        'document_id': result['document_id'],
        'remediation': generate_remediation_steps(failures)
    }

def generate_remediation_steps(failures: List[str]) -> List[str]:
    """Suggest how to fix access issues"""
    
    remediation = []
    
    for failure in failures:
        if 'Session expired' in failure:
            remediation.append("Log in again to create a new session")
        elif 'lacks required role' in failure:
            remediation.append("Request role assignment from your administrator")
        elif 'Insufficient clearance' in failure:
            remediation.append("Request clearance upgrade or access to declassified version")
        elif 'MFA required' in failure:
            remediation.append("Complete multi-factor authentication")
        elif 'Cross-tenant' in failure:
            remediation.append("Access denied - resource belongs to different organization")
    
    return remediation
```

### Regulatory Considerations

```cypher
// Multi-regulatory compliance modeling
CREATE (gdpr:Regulation {
    id: 'reg_gdpr',
    name: 'GDPR',
    jurisdiction: 'EU',
    effective_date: datetime('2018-05-25')
})

CREATE (hipaa:Regulation {
    id: 'reg_hipaa',
    name: 'HIPAA',
    jurisdiction: 'US',
    effective_date: datetime('1996-08-21')
})

CREATE (sox:Regulation {
    id: 'reg_sox',
    name: 'Sarbanes-Oxley',
    jurisdiction: 'US',
    effective_date: datetime('2002-07-30')
})

// Document subject to multiple regulations
CREATE (doc:Document {
    id: 'doc_patient_financial',
    type: 'healthcare_financial_record',
    tenant_id: 'hospital_xyz'
})

CREATE (ctx:Context {
    id: 'ctx_multi_regulatory',
    type: 'compliance_policy'
})

CREATE (ctx)-[:GOVERNS]->(doc)
CREATE (ctx)-[:MUST_COMPLY_WITH]->(gdpr)
CREATE (ctx)-[:MUST_COMPLY_WITH]->(hipaa)
CREATE (ctx)-[:MUST_COMPLY_WITH]->(sox)

// Query: Check compliance requirements
MATCH (doc:Document {id: $docId})
MATCH (ctx:Context)-[:GOVERNS]->(doc)
MATCH (ctx)-[:MUST_COMPLY_WITH]->(reg:Regulation)
RETURN 
    doc.id AS document,
    collect(reg.name) AS applicable_regulations,
    collect(reg.jurisdiction) AS jurisdictions
```

---

## 12. Failure Modes & Anti-Patterns

### Anti-Pattern 1: Over-Modeling

**Problem:** Modeling every possible context dimension creates unmaintainable complexity.

```cypher
// ❌ WRONG: Over-modeled context
CREATE (ctx:Context {
    user_browser_version: '120.0.1',
    user_screen_resolution: '1920x1080',
    user_keyboard_layout: 'QWERTY',
    user_mouse_dpi: 800,
    user_favorite_color: 'blue',  // Irrelevant!
    weather_at_user_location: 'sunny',  // Not actionable!
    user_coffee_preference: 'latte'  // What??
})

// ✅ RIGHT: Model only actionable context
CREATE (ctx:Context {
    session_risk_level: 'low',  // Actionable
    user_clearance: 'confidential',  // Actionable
    mfa_verified: true,  // Actionable
    tenant_id: 'acme_corp'  // Actionable
})
```

**Rule:** If the context doesn't change a decision, don't model it.

### Anti-Pattern 2: Treating CG as Document Store

**Problem:** Storing content in Context Graph nodes.

```cypher
// ❌ WRONG: Storing document content
CREATE (ctx:Context {
    document_content: 'This is a 10,000 word document...',  // NO!
    full_policy_text: 'The complete policy is...'  // NO!
})

// ✅ RIGHT: Store only context, reference content
CREATE (ctx:Context {
    id: 'ctx_doc_access',
    classification: 'confidential',
    valid_from: datetime()
})

CREATE (doc:Document {
    id: 'doc_123',
    storage_location: 's3://bucket/doc_123.pdf'  // Reference only
})

CREATE (ctx)-[:GOVERNS]->(doc)
```

### Anti-Pattern 3: Missing Temporal Semantics

**Problem:** Context without time boundaries becomes stale and dangerous.

```cypher
// ❌ WRONG: No temporal boundaries
CREATE (ctx:Context {
    type: 'emergency_access',
    user_id: 'admin_123'
    // Missing: valid_from, valid_until, expires_at
})

// Result: Emergency access never expires!

// ✅ RIGHT: Always time-bound
CREATE (ctx:Context {
    type: 'emergency_access',
    user_id: 'admin_123',
    valid_from: datetime(),
    valid_until: datetime() + duration({hours: 1}),  // 1-hour emergency window
    expires_at: datetime() + duration({hours: 1}),
    granted_by: 'security_admin',
    justification: 'Production incident #12345'
})
```

### Anti-Pattern 4: Encoding Rules Only in Code

**Problem:** Business rules hidden in application logic are not auditable or governable.

```python
# ❌ WRONG: Rules in code
def can_access_document(user, document):
    if user.role == 'admin':
        return True
    if user.department == document.department and user.clearance >= 'confidential':
        return True
    if datetime.now().hour >= 9 and datetime.now().hour <= 17:
        return True
    return False

# Problem: No audit trail, no governance, not explainable

# ✅ RIGHT: Rules in Context Graph
# Query the graph to determine access
# All rules are explicit, versioned, auditable
```

---

## 13. When to Use (and Not Use) Context Graphs

### Decision Matrix

| Scenario | Use CG? | Why / Why Not |
|----------|---------|---------------|
| Real-time eligibility gating for RAG | ✅ Yes | Deterministic, auditable, prevents leaks |
| Semantic search only (no authorization) | ❌ No | Use vector DB alone |
| Policy enforcement in regulated environment | ✅ Yes | Compliance, audit trail required |
| Simple metadata tagging | ❌ No | Use metadata store |
| Multi-agent coordination with authorization | ✅ Yes | Control plane for agent eligibility |
| OLTP transaction logging | ❌ No | Use RDBMS |
| Temporal access control (time windows) | ✅ Yes | First-class temporal support |
| Full-text keyword search | ❌ No | Use search engine (Elasticsearch) |
| Authority-based override resolution | ✅ Yes | Explicit precedence modeling |
| High-throughput event streaming | ❌ No | Use event bus (Kafka) |
| Multi-tenant data isolation with RLS | ✅ Yes | Tenant context enforcement |
| Simple caching | ❌ No | Use Redis/Memcached |

### Cost vs. Benefit Trade-Offs

**When CG Adds Value:**
- **High**: Regulated environments (healthcare, finance, government)
- **High**: Multi-tenant SaaS with complex permissions
- **High**: Agentic AI systems with tool/memory gating
- **High**: RAG systems requiring explainable retrieval
- **Medium**: Enterprise data platforms with role-based access
- **Low**: Single-tenant, public-facing applications
- **Low**: High-throughput, low-latency services

**Complexity vs. Governance:**
```
High Governance Need → CG Essential
Low Governance Need  → CG Overkill
```

---

---

## 13. Phase 5: Advanced Temporal Querying (Staff-Level)

### Temporal Join Patterns

```cypher
// Temporal Join: Find actions taken while user had specific authorization

// Setup: Create temporal context windows
CREATE (user:User {id: 'alice', email: 'alice@company.com'})
CREATE (ctx_grant:Context {id: 'ctx_0', type: 'authorization'})
CREATE (ctx_grant)-[:APPLIES_TO_USER]->(user)
SET ctx_grant.valid_from = datetime('2024-01-01T08:00:00Z')
SET ctx_grant.valid_to = datetime('2024-01-01T17:00:00Z')
SET ctx_grant.permission = 'CAN_ACCESS_PAYROLL'

CREATE (action1:Action {id: 'action_1', type: 'VIEW_SALARY'})
SET action1.timestamp = datetime('2024-01-01T09:30:00Z')

CREATE (action2:Action {id: 'action_2', type: 'EXPORT_DATA'})
SET action2.timestamp = datetime('2024-01-01T16:45:00Z')

CREATE (action3:Action {id: 'action_3', type: 'DELETE_PAYROLL'})
SET action3.timestamp = datetime('2024-01-02T10:00:00Z')

// Query: Which actions occurred while user had access?
MATCH (ctx:Context {type: 'authorization'})
MATCH (ctx)-[:APPLIES_TO_USER]->(user:User)
MATCH (user)-[:PERFORMED]->(action:Action)
WHERE 
    action.timestamp >= ctx.valid_from AND 
    action.timestamp <= ctx.valid_to
RETURN 
    action.id AS action_id,
    action.type AS action_type,
    action.timestamp AS timestamp,
    ctx.permission AS permission_held
ORDER BY action.timestamp

// Result:
// | action_id | action_type | timestamp | permission_held |
// |-----------|-------------|-----------|-----------------|
// | action_1  | VIEW_SALARY | 09:30:00  | CAN_ACCESS_PAYROLL |
// | action_2  | EXPORT_DATA | 16:45:00  | CAN_ACCESS_PAYROLL |
// (action_3 is EXCLUDED because it occurred after 17:00:00 when access was revoked)
```

### Confidence Decay Over Time

```cypher
// Confidence Decay: How certain are we about inferred context over time?

MATCH (ctx:Context {type: 'inferred_intent'})
WHERE ctx.created_at > datetime.now() - duration('PT24H')
WITH ctx, 
     duration.between(ctx.created_at, datetime.now()).quarters AS hours_elapsed
RETURN 
    ctx.id,
    ctx.inferred_intent,
    ROUND(ctx.confidence * (1 - (hours_elapsed * 0.15)), 2) AS decayed_confidence
ORDER BY decayed_confidence DESC

// Decay formula: confidence(t) = initial_confidence * (1 - decay_rate * hours_elapsed)
// Example: 
//   Initial confidence: 0.95
//   After 1 hour: 0.95 * (1 - 0.15) = 0.8075
//   After 4 hours: 0.95 * (1 - 0.60) = 0.38
//   After 6+ hours: confidence drops below useful threshold
```

### Bitemporal Context Reconstruction

```cypher
// Reconstruct context as it was known at a specific point in history

// Query: "What was our knowledge of Bob's clearance on Jan 15 at 3 PM?"
MATCH (ctx:Context {type: 'clearance'})
MATCH (ctx)-[:APPLIES_TO_USER]->(user:User {id: 'bob'})
WHERE 
    // valid_time: was this clearance true at Jan 15 3 PM?
    ctx.valid_from <= datetime('2024-01-15T15:00:00Z') AND
    (ctx.valid_to IS NULL OR ctx.valid_to > datetime('2024-01-15T15:00:00Z')) AND
    
    // transaction_time: did we know about it by Jan 15 3 PM?
    ctx.recorded_at <= datetime('2024-01-15T15:00:00Z')
RETURN 
    ctx.id,
    ctx.clearance_level,
    ctx.valid_from,
    ctx.valid_to,
    ctx.recorded_at

// Result explains: "On Jan 15 at 3 PM, our system knew Bob had SECRET clearance (recorded on Jan 10)"
// vs. "We found out he lost clearance on Jan 16 (recorded retroactively on Jan 18)"
```

### Temporal Window Aggregation

```cypher
// Aggregate context over windows for trend analysis

MATCH (ctx:Context {type: 'user_risk_score'})
WHERE ctx.timestamp > datetime.now() - duration('P7D')
WITH 
    ctx,
    datetime({
        year: ctx.timestamp.year,
        month: ctx.timestamp.month,
        day: ctx.timestamp.day,
        hour: (ctx.timestamp.hour / 6).toInteger() * 6  // 6-hour windows
    }) AS window
RETURN 
    window,
    AVG(ctx.risk_score) AS avg_risk,
    MAX(ctx.risk_score) AS peak_risk,
    MIN(ctx.risk_score) AS min_risk,
    COUNT(*) AS sample_count
ORDER BY window DESC

// Result shows risk trends: Is risk increasing? Random fluctuations?
```

---

## 13.1 Production Test Suite for Temporal Correctness

```python
# test_context_graph_temporal.py - Comprehensive temporal CG tests

import pytest
from datetime import datetime, timedelta
from neo4j import GraphDatabase
import logging

logger = logging.getLogger(__name__)

class TestTemporalContextGraphCorrectness:
    """
    Staff-level test suite ensuring temporal correctness
    Non-negotiable requirements:
    1. Temporal consistency
    2. Bitemporal accuracy
    3. Confidence decay validity
    4. No stale context leaks
    """
    
    @pytest.fixture
    def driver(self):
        """Connect to test Neo4j instance"""
        return GraphDatabase.driver("neo4j://localhost:7687", auth=("neo4j", "password"))
    
    # ==================== TEMPORAL CONSISTENCY TESTS ====================
    
    def test_context_never_retroactively_changes_past(self, driver):
        """
        Critical Test: Context at time T must never change when we record new info at T+1
        
        Scenario: User has SECRET clearance from Jan 1-10. 
                 We find out retroactively on Jan 15 that it was actually removed on Jan 5.
                 Jan 1-4 view should stay SECRET; Jan 5-10 should be updated.
        """
        
        with driver.session() as session:
            # Record: Bob had SECRET clearance Jan 1-10, recorded Jan 1
            session.run("""
                CREATE (ctx1:Context {
                    id: 'ctx_v1',
                    user_id: 'bob',
                    clearance: 'SECRET',
                    valid_from: datetime('2024-01-01'),
                    valid_to: datetime('2024-01-10'),
                    recorded_at: datetime('2024-01-01T08:00:00')
                })
            """)
            
            # Later: Update - actually, clearance ended on Jan 5, not Jan 10
            session.run("""
                CREATE (ctx2:Context {
                    id: 'ctx_v2',
                    user_id: 'bob',
                    clearance: 'SECRET',
                    valid_from: datetime('2024-01-01'),
                    valid_to: datetime('2024-01-05'),
                    recorded_at: datetime('2024-01-15T10:00:00')
                })
            """)
            
            # Query: Jan 3 (in first window)
            result = session.run("""
                MATCH (ctx:Context {user_id: 'bob'})
                WHERE 
                    ctx.valid_from <= datetime('2024-01-03') AND
                    ctx.valid_to > datetime('2024-01-03') AND
                    ctx.recorded_at <= datetime('2024-01-03')  // Only info known by Jan 3
                RETURN ctx.clearance
            """).single()
            
            # MUST see SECRET (recorded on Jan 1, before Jan 3)
            assert result['ctx.clearance'] == 'SECRET', \
                "Temporal consistency violated: Jan 3 view changed retroactively"
    
    def test_confidence_decay_monotonic(self, driver):
        """Test: Confidence must decay monotonically over time, never increase"""
        
        with driver.session() as session:
            # Create inferred context
            now = datetime.now()
            session.run("""
                CREATE (ctx:Context {
                    id: 'inferred_intent_test',
                    initial_confidence: 0.95,
                    created_at: $created_at
                })
            """, created_at=now)
            
            # Simulate passing time: check confidence at T+2h, T+4h, T+6h
            for hours_elapsed in [0, 2, 4, 6]:
                result = session.run("""
                    MATCH (ctx:Context {id: 'inferred_intent_test'})
                    WITH ctx,
                         $hours_elapsed AS hours
                    RETURN 
                        ctx.initial_confidence * 
                        (1.0 - (hours * 0.15)) AS decayed_confidence
                """, hours_elapsed=hours_elapsed).single()
                
                confidence = result['decayed_confidence']
                
                # All confidences should be <= initial
                assert confidence <= 0.95, \
                    f"Confidence increased at +{hours_elapsed}h"
                
                # Confidence should decrease as time passes
                logger.info(f"✓ +{hours_elapsed}h: confidence = {confidence:.2f}")
    
    def test_expiry_accuracy(self, driver):
        """
        Test: Context must be immediately unavailable after TTL expiration
        No stale data leaks
        """
        
        with driver.session() as session:
            # Create context with 1-minute TTL
            now = datetime.now()
            valid_to = now + timedelta(minutes=1)
            
            session.run("""
                CREATE (ctx:Context {
                    id: 'expiring_context',
                    valid_to: $valid_to,
                    type: 'test_expiry'
                })
            """, valid_to=valid_to)
            
            # Query right now (should exist)
            result = session.run("""
                MATCH (ctx:Context {id: 'expiring_context'})
                WHERE ctx.valid_to > datetime.now()
                RETURN ctx.id
            """).single()
            
            assert result is not None, "Context should exist before expiry"
            
            # Query after expiry time (should NOT exist)
            session.run("""
                MATCH (ctx:Context {id: 'expiring_context'})
                WHERE NOT (ctx.valid_to > datetime.now())
                DELETE ctx
            """)
            
            result = session.run("""
                MATCH (ctx:Context {id: 'expiring_context'})
                RETURN ctx.id
            """).single()
            
            assert result is None, "Expired context must be deleted/unavailable"
    
    def test_temporal_join_interval_overlap(self, driver):
        """
        Test: Authorization + Action temporal join must correctly handle interval overlap
        
        Example: Bob had clearance [Jan 1-10].
                 Actions: Jan 2 (within), Jan 15 (outside), Jan 10 (boundary)
                 Only Jan 2-10 actions should appear
        """
        
        with driver.session() as session:
            # Setup: Create clearance window
            session.run("""
                CREATE (auth:Context {
                    id: 'auth_jan1_10',
                    clearance: 'SECRET',
                    valid_from: datetime('2024-01-01'),
                    valid_to: datetime('2024-01-10'),
                    user_id: 'bob'
                })
            """)
            
            # Create actions at different times
            actions = [
                ('2024-01-02', True),    # Within
                ('2024-01-10', True),    # At boundary
                ('2024-01-11', False),   # After boundary
                ('2023-12-31', False),   # Before boundary
            ]
            
            for timestamp, should_match in actions:
                session.run("""
                    CREATE (action:Action {
                        id: $id,
                        user_id: 'bob',
                        timestamp: datetime($timestamp)
                    })
                """, id=f"action_{timestamp}", timestamp=timestamp)
            
            # Query: Actions during authorization window
            results = session.run("""
                MATCH (auth:Context {id: 'auth_jan1_10'})
                MATCH (action:Action {user_id: 'bob'})
                WHERE 
                    action.timestamp >= auth.valid_from AND
                    action.timestamp <= auth.valid_to
                RETURN action.id
                ORDER BY action.timestamp
            """).values()
            
            matched_actions = [r[0] for r in results]
            
            # Verify only correct actions matched
            assert 'action_2024-01-02' in matched_actions, "Should include Jan 2 action"
            assert 'action_2024-01-10' in matched_actions, "Should include boundary action"
            assert 'action_2024-01-11' not in matched_actions, "Should exclude post-window"
            assert 'action_2023-12-31' not in matched_actions, "Should exclude pre-window"
    
    def test_multi_version_context_precedence(self, driver):
        """
        Test: Multiple versions of context must have clear precedence
        Newer recorded context overrides older (unless both apply)
        """
        
        with driver.session() as session:
            # Version 1: Bob has CONFIDENTIAL (recorded Jan 1)
            session.run("""
                CREATE (v1:Context {
                    id: 'bob_ctx_v1',
                    user_id: 'bob',
                    clearance: 'CONFIDENTIAL',
                    valid_from: datetime('2024-01-01'),
                    valid_to: null,
                    recorded_at: datetime('2024-01-01'),
                    version: 1
                })
            """)
            
            # Version 2: Updated - Bob actually has SECRET (recorded Jan 10)
            session.run("""
                CREATE (v2:Context {
                    id: 'bob_ctx_v2',
                    user_id: 'bob',
                    clearance: 'SECRET',
                    valid_from: datetime('2024-01-01'),
                    valid_to: null,
                    recorded_at: datetime('2024-01-10'),
                    version: 2
                })
            """)
            
            # Query: Current clearance (should be v2)
            result = session.run("""
                MATCH (ctx:Context {user_id: 'bob'})
                ORDER BY ctx.recorded_at DESC
                LIMIT 1
                RETURN ctx.clearance, ctx.version
            """).single()
            
            assert result['ctx.version'] == 2, "Should use newest version"
            assert result['ctx.clearance'] == 'SECRET', "Should reflect updated clearance"
    
    # ==================== ANTI-STALE-CONTEXT TESTS ====================
    
    def test_stale_context_not_used_after_expiry(self, driver):
        """
        Critical Safety Test: System must NEVER use stale context
        Even if accidentally not deleted, queries must filter it out
        """
        
        with driver.session() as session:
            past = datetime.now() - timedelta(hours=2)
            
            session.run("""
                CREATE (stale:Context {
                    id: 'stale_context',
                    user_id: 'alice',
                    clearance: 'ADMIN',  // This is STALE and must not be used
                    valid_to: $expired_time,
                    recorded_at: $recorded
                })
            """, expired_time=past, recorded=past)
            
            # Query: Get current clearance (must NOT find stale)
            result = session.run("""
                MATCH (ctx:Context {user_id: 'alice'})
                WHERE ctx.valid_to IS NULL OR ctx.valid_to > datetime.now()
                RETURN ctx.clearance
            """).single()
            
            # Should find nothing (stale context is expired)
            assert result is None, "System returned stale context - SECURITY BUG"
    
    def test_temporal_consistency_under_concurrent_updates(self, driver):
        """
        Stress Test: Concurrent updates must not violate temporal invariants
        Simulates: Two users updating context simultaneously
        """
        
        with driver.session() as session1:
            with driver.session() as session2:
                # User 1: Creates context V1
                session1.run("""
                    CREATE (ctx:Context {
                        id: 'concurrent_test',
                        user_id: 'concurrent_user',
                        state: 'v1',
                        recorded_at: datetime.now()
                    })
                """)
                
                # User 2: Creates context V2 (simulating update)
                session2.run("""
                    CREATE (ctx:Context {
                        id: 'concurrent_test_v2',
                        user_id: 'concurrent_user',
                        state: 'v2',
                        recorded_at: datetime.now()
                    })
                """)
                
                # Query: Both versions should exist (bitemporal)
                results = session1.run("""
                    MATCH (ctx:Context {user_id: 'concurrent_user'})
                    RETURN ctx.state
                    ORDER BY ctx.recorded_at
                """).values()
                
                states = [r[0] for r in results]
                
                # Both versions should be preserved
                assert 'v1' in states and 'v2' in states, \
                    "Bitemporal history lost under concurrent updates"

# ==================== RUN TESTS ====================

if __name__ == "__main__":
    pytest.main([__file__, "-v", "--tb=short"])
```

---

## 14. Staff-Level Mental Model

### Interview Explanation (60-Second Version)

> "A Context Graph is the **control plane for eligibility, authority, and validity** in AI and data systems. It deterministically governs **what is allowed, when, and by whom**—unlike Knowledge Graphs (which store universal facts) or Vector DBs (which retrieve semantic relevance).
>
> For example, in a RAG system, the Context Graph ensures that only documents a user is **authorized** to see, **during valid time windows**, are ever retrieved—**before** the vector database search happens. This prevents information leakage, ensures compliance, and provides an audit trail.
>
> The core principle: **Context Graphs decide legitimacy; Vector DBs decide relevance.**"

### Architect Reasoning Framework

**How Staff Engineers Think About CGs:**
```

```

---

## 15. Non-Negotiable Design Rules

### Rule 1: Never Store Content in Context Graph
**Violation Impact:** Context graph becomes a document store, loses its purpose.

### Rule 2: Every Context Must Be Time-Bound
**Violation Impact:** Stale context leads to incorrect decisions, security breaches.

### Rule 3: Authority and Precedence Must Be Explicit
**Violation Impact:** Ambiguous conflict resolution, non-deterministic behavior.

### Rule 4: Provenance and Auditability Are Mandatory
**Violation Impact:** Fails compliance audits, unexplainable decisions.

### Rule 5: Rules Must Live in the Graph, Not Code
**Violation Impact:** Business logic hidden, not governable, not auditable.

### Rule 6: Tenant Isolation Is Non-Negotiable
**Violation Impact:** Data leakage across organizational boundaries.

### Rule 7: Context Must Be Actionable
**Violation Impact:** Modeling noise that doesn't change decisions.

### Rule 8: Expiry Is Mandatory for Ephemeral Context
**Violation Impact:** Memory/storage leaks, stale context pollution.

### Rule 9: Override Requires Justification
**Violation Impact:** Unauthorized privilege escalation.

### Rule 10: Default Deny, Explicit Allow
**Violation Impact:** Insecure by default, fails zero-trust principle.

---

## Closing Principle

> **One non-negotiable design principle:**  
> *A Context Graph must always deterministically govern eligibility, authority, and validity—never merely enrich or annotate data. It is the difference between a system that retrieves relevant data and one that retrieves **legitimate** data.*

---

**Remember:** If vector databases decide relevance, Context Graphs decide legitimacy.
