# 📄 Semantic Knowledge Graphs - Complete Learning Guide

*"Your ERD just got a PhD in connecting the dots!"* 🎓🕸️

---

## 📚 Table of Contents

1. [What is a Semantic Knowledge Graph?](#what-is-a-semantic-knowledge-graph)
2. [From ERD to Knowledge Graph](#from-erd-to-knowledge-graph)
3. [Real-World Implementation](#real-world-implementation)
4. [Building Your First Knowledge Graph](#building-your-first-knowledge-graph)
5. [Graph Database Technologies](#graph-database-technologies)
6. [Querying Knowledge Graphs](#querying-knowledge-graphs)
7. [Real-World Project Examples](#real-world-project-examples)
8. [Integration Patterns](#integration-patterns)
9. [Best Practices](#best-practices)
10. [Common Pitfalls](#common-pitfalls)
11. [The Future](#the-future)
12. [Summary](#summary)

---

## What is a Semantic Knowledge Graph?

**Simple Definition:**
A knowledge graph is like a super-smart map that shows how everything in your organization is connected - data, people, processes, policies - with meaning attached to every connection.

**Technical Definition:**
A graph-based data structure that represents entities as nodes and relationships as edges, enriched with semantic metadata that enables both humans and AI to understand not just WHAT the data is, but WHY it matters and HOW it relates to everything else.

```mermaid
flowchart TD
    A[😴 Traditional Database:<br/>Tables & Foreign Keys] --> B[🤷 AI: What's this?<br/>Can't understand structure]
    
    C[✨ Knowledge Graph:<br/>Semantic Connections] --> D[🤖 AI: I get it!<br/>Can reason about data]
    
    A --> E[Example:<br/>customer_id → order_id]
    E --> F[Meaning: ???<br/>Just numbers]
    
    C --> G[Example:<br/>Customer PLACES Order<br/>WITH_PRODUCT Product<br/>GOVERNED_BY GDPR]
    G --> H[Meaning: Clear!<br/>Relationships with context]
    
    style A fill:#ffe1e1
    style B fill:#ffcccc
    style C fill:#d4f5d4
    style D fill:#90EE90
```

### The Evolution: ERD → Knowledge Graph

```mermaid
graph LR
    subgraph "1970s: Entity-Relationship Diagrams"
    A1[Customer] -->|has| A2[Order]
    A2 -->|contains| A3[Product]
    end
    
    subgraph "2000s: UML & Object Models"
    B1[Customer] -->|1:M| B2[Order]
    B2 -->|M:M| B3[Product]
    end
    
    subgraph "2026: Semantic Knowledge Graphs"
    C1[Customer<br/>Type: Person<br/>Privacy: GDPR] -->|PLACES<br/>confidence: 1.0| C2[Order<br/>Type: Transaction<br/>Audit: Required]
    C2 -->|CONTAINS<br/>quantity: N| C3[Product<br/>Type: Asset<br/>Category: Electronics]
    C1 -->|GOVERNED_BY| C4[GDPR_Policy]
    C1 -->|BELONGS_TO| C5[Market_Segment]
    C3 -->|SIMILAR_TO| C6[Related_Products]
    end
    
    style C1 fill:#90EE90
    style C2 fill:#90EE90
    style C3 fill:#90EE90
    style C4 fill:#FFE4B5
    style C5 fill:#E1F5FF
    style C6 fill:#FFE4B5
```

### Why Knowledge Graphs Matter for AI 🤖

**Traditional Database (AI's Nightmare):**
```sql
SELECT c.customer_name, o.order_date, p.product_name
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
WHERE c.customer_id = 12345;
```
*AI: "What are these joins? What do these IDs mean? Why do these tables connect?"* 😵

**Knowledge Graph (AI's Dream):**
```cypher
MATCH (c:Customer {id: 12345})-[:PLACES]->(o:Order)-[:CONTAINS]->(p:Product)
RETURN c.name, o.date, p.name
```
*AI: "Oh! A Customer PLACES Orders that CONTAIN Products. I understand this!"* 😊

---

## From ERD to Knowledge Graph

### The Traditional ERD Approach 📊

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : includes
    
    CUSTOMER {
        int customer_id PK
        string name
        string email
        date created_at
    }
    
    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
        decimal total
    }
    
    PRODUCT {
        int product_id PK
        string name
        decimal price
        int inventory
    }
```

**Problems for AI:**
- ❌ No semantic meaning in relationships
- ❌ Can't infer new connections
- ❌ No context about WHY things connect
- ❌ Business rules hidden in application code
- ❌ Policies and governance disconnected

### The Knowledge Graph Transformation ✨

```mermaid
graph TD
    subgraph "Entities as Nodes"
    C[Customer<br/>name: John Smith<br/>tier: Gold<br/>since: 2020]
    O[Order<br/>id: ORD-123<br/>date: 2026-01-29<br/>total: $450]
    P[Product<br/>name: Laptop<br/>category: Electronics<br/>price: $450]
    end
    
    subgraph "Relationships with Meaning"
    C -->|PLACES<br/>frequency: monthly<br/>avg_value: $300| O
    O -->|CONTAINS<br/>quantity: 1<br/>discount: 10%| P
    end
    
    subgraph "Governance & Context"
    GP[GDPR_Policy<br/>retention: 7_years<br/>consent: required]
    MS[Market_Segment<br/>name: Tech_Enthusiasts<br/>size: 50K]
    RC[Recommendation_Context<br/>confidence: 0.89]
    end
    
    C -->|GOVERNED_BY<br/>since: 2018-05-25| GP
    C -->|BELONGS_TO<br/>confidence: 0.94| MS
    P -->|RECOMMENDED_FOR<br/>score: 0.89| C
    P -->|SIMILAR_TO| P2[Related_Products]
    
    subgraph "Metadata Layer"
    DL[Data_Lineage<br/>source: CRM<br/>transformed: ETL-v2]
    DQ[Data_Quality<br/>completeness: 0.98<br/>accuracy: 0.95]
    end
    
    C -->|HAS_LINEAGE| DL
    C -->|HAS_QUALITY| DQ
    
    style C fill:#90EE90
    style O fill:#E1F5FF
    style P fill:#FFE4B5
    style GP fill:#FFB6C6
    style MS fill:#FFE1F5
    style RC fill:#FFF4CC
```

### Side-by-Side Comparison

| Aspect | Traditional ERD 👴 | Knowledge Graph 🚀 |
|--------|-------------------|-------------------|
| **Entities** | Tables with columns | Nodes with properties |
| **Relationships** | Foreign keys (just IDs) | Edges with semantic labels & properties |
| **Meaning** | Hidden in documentation | Explicit in graph structure |
| **Queries** | Complex JOINs | Natural graph traversal |
| **Extensibility** | Alter table (painful) | Add nodes/edges (easy) |
| **AI Understanding** | "What's a FK?" 🤷 | "I see the connection!" 💡 |
| **Business Rules** | Application code | Graph constraints & properties |
| **Governance** | Separate system | Integrated in graph |
| **Lineage** | Separate tool | Part of the graph |
| **Inference** | Impossible | Built-in (reasoning) |

---

## Real-World Implementation

### Architecture: The Big Picture 🏗️

```mermaid
flowchart TD
    subgraph "Data Sources"
    A1[Relational DBs<br/>PostgreSQL, MySQL]
    A2[NoSQL<br/>MongoDB, Cassandra]
    A3[Data Lake<br/>S3, ADLS]
    A4[APIs<br/>REST, GraphQL]
    A5[Streaming<br/>Kafka, Kinesis]
    end
    
    subgraph "ETL & Integration"
    B1[Data Pipelines<br/>Airflow, Spark]
    B2[Entity Resolution<br/>Dedupe, ML]
    B3[Semantic Enrichment<br/>NLP, Knowledge Bases]
    end
    
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B2
    A5 --> B2
    
    B1 --> B3
    B2 --> B3
    
    subgraph "Knowledge Graph Layer"
    C1[Graph Database<br/>Neo4j, Neptune]
    C2[Ontology Layer<br/>Schema & Rules]
    C3[Inference Engine<br/>Reasoning]
    end
    
    B3 --> C1
    C1 --> C2
    C2 --> C3
    
    subgraph "Consumption"
    D1[Analytics<br/>Tableau, PowerBI]
    D2[AI/ML<br/>Feature Engineering]
    D3[LLMs<br/>RAG, Context]
    D4[Search<br/>Elasticsearch]
    D5[Apps<br/>APIs, UIs]
    end
    
    C1 --> D1
    C2 --> D2
    C3 --> D3
    C1 --> D4
    C1 --> D5
    
    style C1 fill:#90EE90
    style C2 fill:#FFE4B5
    style C3 fill:#E1F5FF
```

### Step-by-Step Implementation Process 📋

```mermaid
timeline
    title Building a Knowledge Graph - Real Project Timeline
    
    Week 1-2 : 📊 Discovery & Design<br/>Define ontology<br/>Identify entities & relationships<br/>Map data sources
    
    Week 3-4 : 🔧 Infrastructure Setup<br/>Deploy graph database<br/>Set up ETL pipelines<br/>Configure monitoring
    
    Week 5-8 : 🔄 Data Integration<br/>Extract from sources<br/>Entity resolution<br/>Load into graph
    
    Week 9-10 : ✨ Enrichment<br/>Add semantic metadata<br/>Link to knowledge bases<br/>Implement inference rules
    
    Week 11-12 : 🎨 Applications<br/>Build APIs<br/>Create dashboards<br/>Train AI models
    
    Week 13+ : 🔄 Iteration<br/>Gather feedback<br/>Expand ontology<br/>Add more sources
```

---

## Building Your First Knowledge Graph

### Phase 1: Define Your Ontology 📐

**What's an Ontology?**
Think of it as the "schema" for your knowledge graph - what types of things exist and how they can connect.

```mermaid
graph TD
    subgraph "Core Concepts"
    A[Entity Types<br/>What things exist?]
    B[Relationship Types<br/>How do they connect?]
    C[Properties<br/>What describes them?]
    D[Constraints<br/>What rules apply?]
    end
    
    A --> E[Customer, Product, Order<br/>Person, Company, Location]
    B --> F[PURCHASES, WORKS_AT, LOCATED_IN<br/>SIMILAR_TO, PART_OF]
    C --> G[name, email, date<br/>price, quantity, status]
    D --> H[Customer must have email<br/>Order must link to Customer<br/>Price must be > 0]
    
    style A fill:#90EE90
    style B fill:#FFE4B5
    style C fill:#E1F5FF
    style D fill:#FFB6C6
```

**Real Example: E-Commerce Ontology**

#### Python Definition (Code-First Approach)

```python
# ontology.py - Define your knowledge graph schema

from dataclasses import dataclass
from typing import List, Optional
from enum import Enum

class EntityType(Enum):
    """What kinds of things exist in our domain"""
    CUSTOMER = "Customer"
    PRODUCT = "Product"
    ORDER = "Order"
    CATEGORY = "Category"
    BRAND = "Brand"
    REVIEW = "Review"
    WAREHOUSE = "Warehouse"

class RelationshipType(Enum):
    """How things connect"""
    PLACES = "PLACES"  # Customer -> Order
    CONTAINS = "CONTAINS"  # Order -> Product
    BELONGS_TO = "BELONGS_TO"  # Product -> Category
    MANUFACTURED_BY = "MANUFACTURED_BY"  # Product -> Brand
    REVIEWED_BY = "REVIEWED_BY"  # Product -> Review
    WRITTEN_BY = "WRITTEN_BY"  # Review -> Customer
    STORED_IN = "STORED_IN"  # Product -> Warehouse
    SIMILAR_TO = "SIMILAR_TO"  # Product -> Product
    FREQUENTLY_BOUGHT_WITH = "FREQUENTLY_BOUGHT_WITH"  # Product -> Product

@dataclass
class NodeSchema:
    """Define what properties each entity type has"""
    entity_type: EntityType
    required_properties: List[str]
    optional_properties: List[str]
    indexes: List[str]

# Define schemas for each entity type
ONTOLOGY = {
    EntityType.CUSTOMER: NodeSchema(
        entity_type=EntityType.CUSTOMER,
        required_properties=['customer_id', 'email', 'created_at'],
        optional_properties=['name', 'phone', 'address', 'tier', 'lifetime_value'],
        indexes=['customer_id', 'email']
    ),
    
    EntityType.PRODUCT: NodeSchema(
        entity_type=EntityType.PRODUCT,
        required_properties=['product_id', 'name', 'price'],
        optional_properties=['description', 'sku', 'weight', 'dimensions', 'inventory'],
        indexes=['product_id', 'sku']
    ),
    
    EntityType.ORDER: NodeSchema(
        entity_type=EntityType.ORDER,
        required_properties=['order_id', 'order_date', 'status'],
        optional_properties=['total', 'tax', 'shipping_cost', 'tracking_number'],
        indexes=['order_id', 'order_date']
    ),
    
    # ... more entity types
}

@dataclass
class RelationshipSchema:
    """Define what properties relationships can have"""
    relationship_type: RelationshipType
    from_entity: EntityType
    to_entity: EntityType
    properties: List[str]
    constraints: dict

# Define relationship schemas
RELATIONSHIPS = {
    RelationshipType.PLACES: RelationshipSchema(
        relationship_type=RelationshipType.PLACES,
        from_entity=EntityType.CUSTOMER,
        to_entity=EntityType.ORDER,
        properties=['timestamp', 'channel', 'device'],
        constraints={'cardinality': '1:N'}  # One customer, many orders
    ),
    
    RelationshipType.CONTAINS: RelationshipSchema(
        relationship_type=RelationshipType.CONTAINS,
        from_entity=EntityType.ORDER,
        to_entity=EntityType.PRODUCT,
        properties=['quantity', 'unit_price', 'discount'],
        constraints={'cardinality': 'M:N'}  # Many orders, many products
    ),
    
    # ... more relationships
}
```

#### YAML Definition (Configuration-First Approach) 🎯

**File**: `ontology.yaml`

```yaml
# E-Commerce Knowledge Graph Ontology
# Version: 1.0
# Purpose: Define semantic structure for e-commerce domain

# ============================================================================
# GLOBAL CONFIGURATION
# ============================================================================
ontology:
  name: E-Commerce Knowledge Graph
  version: "1.0"
  description: "Semantic ontology for modern e-commerce platforms"
  created_at: "2026-02-01"
  maintained_by: "data-mesh-team"
  namespace: "https://ontology.company.com/ecommerce/v1"
  
# ============================================================================
# ENTITY TYPES (Nodes/Vertices)
# ============================================================================
entities:
  
  # --- PRIMARY ENTITIES ---
  Customer:
    labels: ["Entity", "Actor", "Business"]
    description: "A person or organization that purchases products"
    semantic_type: "Agent"
    wiki_link: "https://schema.org/Customer"
    
    unique_constraints:
      - customer_id
      - email
    
    properties:
      # Required
      customer_id:
        type: string
        required: true
        description: "Unique identifier from CRM"
        validation_rule: "^CUST-[0-9]{6}$"
        example: "CUST-123456"
        indexed: true
        
      email:
        type: email
        required: true
        description: "Primary email address"
        validation_rule: "^[^@]+@[^@]+\\.[^@]+$"
        indexed: true
        source_system: "salesforce"
        
      created_at:
        type: timestamp
        required: true
        description: "Account creation date"
        example: "2026-01-15T10:30:00Z"
        immutable: true
        
      # Optional properties with business meaning
      name:
        type: string
        required: false
        description: "Customer display name"
        semantic_meaning: "Contact person name"
        example: "John Smith"
        
      phone:
        type: string
        required: false
        description: "Primary contact phone (E.164 format)"
        validation_rule: "^\\+[0-9]{1,15}$"
        example: "+1-555-0123"
        
      tier:
        type: enum
        required: false
        description: "Customer segmentation level"
        semantic_meaning: "Customer loyalty classification"
        allowed_values: ["BRONZE", "SILVER", "GOLD", "PLATINUM", "VIP"]
        business_rule: "Determined by annual spend"
        example: "GOLD"
        
      lifetime_value:
        type: currency
        required: false
        description: "Total revenue from customer (USD)"
        business_metric: true
        precision: 2
        example: 15000.50
        
      address:
        type: object
        required: false
        description: "Shipping/billing address"
        properties:
          street: string
          city: string
          state: string
          zip_code: string
          country: string
          is_default: boolean
          
      gdpr_consent:
        type: boolean
        required: false
        description: "GDPR data processing consent"
        governance: "GDPR, CCPA"
        default: false
        
      last_purchase_date:
        type: timestamp
        required: false
        description: "Most recent order date"
        business_metric: true
        example: "2026-02-20T14:22:30Z"

  Product:
    labels: ["Entity", "Asset", "Catalog"]
    description: "A physical or digital good available for purchase"
    semantic_type: "Object"
    wiki_link: "https://schema.org/Product"
    
    unique_constraints:
      - product_id
      - sku
    
    properties:
      product_id:
        type: string
        required: true
        description: "Unique product identifier"
        validation_rule: "^PROD-[0-9]{8}$"
        indexed: true
        source_system: "PIM"
        
      name:
        type: string
        required: true
        description: "Product display name"
        semantic_meaning: "Product canonical name"
        example: "Wireless Noise-Canceling Headphones"
        
      sku:
        type: string
        required: true
        description: "Stock Keeping Unit"
        validation_rule: "^[A-Z0-9]{8,12}$"
        indexed: true
        example: "SKUS8K2ZL"
        
      price:
        type: currency
        required: true
        description: "List price in USD"
        precision: 2
        business_metric: true
        example: 299.99
        
      description:
        type: string
        required: false
        description: "Long-form product description"
        max_length: 5000
        example: "Premium over-ear headphones with 30-hour battery life"
        
      category:
        type: string
        required: false
        description: "Product category"
        semantic_meaning: "Type of product"
        example: "Electronics > Audio > Headphones"
        
      inventory:
        type: integer
        required: false
        description: "Current stock quantity"
        business_metric: true
        example: 150
        
      weight:
        type: object
        required: false
        description: "Physical weight for shipping"
        properties:
          value: number
          unit: enum  # "kg", "lbs"
          
      rating:
        type: decimal
        required: false
        description: "Average customer rating (0-5)"
        precision: 1
        business_metric: true
        example: 4.5
        
      is_active:
        type: boolean
        required: false
        description: "Product available for purchase"
        default: true

  Order:
    labels: ["Entity", "Transaction", "Business"]
    description: "A customer purchase transaction"
    semantic_type: "Event"
    
    unique_constraints:
      - order_id
    
    properties:
      order_id:
        type: string
        required: true
        description: "Order identifier"
        validation_rule: "^ORD-[0-9]{10}$"
        indexed: true
        
      order_date:
        type: timestamp
        required: true
        description: "When order was placed"
        indexed: true
        business_metric: true
        
      status:
        type: enum
        required: true
        description: "Order fulfillment state"
        allowed_values: 
          - "PENDING"
          - "CONFIRMED"
          - "PROCESSING"
          - "SHIPPED"
          - "DELIVERED"
          - "CANCELLED"
          - "RETURNED"
        example: "SHIPPED"
        
      total:
        type: currency
        required: false
        description: "Final order amount (USD)"
        precision: 2
        business_metric: true
        example: 299.99
        
      tax:
        type: currency
        required: false
        description: "Sales tax amount"
        precision: 2
        example: 24.99
        
      shipping_cost:
        type: currency
        required: false
        description: "Shipping cost"
        precision: 2
        example: 10.00
        
      tracking_number:
        type: string
        required: false
        description: "Carrier tracking identifier"
        example: "1Z999AA10123456784"
        
      channel:
        type: enum
        required: false
        description: "Sales channel"
        allowed_values: ["WEB", "MOBILE_APP", "IN_STORE", "PHONE", "SOCIAL"]
        example: "MOBILE_APP"

  # --- SUPPORTING ENTITIES ---
  Category:
    labels: ["Entity", "Classification"]
    description: "Product categorization hierarchy"
    
    properties:
      category_id:
        type: string
        required: true
        indexed: true
      name:
        type: string
        required: true
      parent_id:
        type: string
        required: false
        description: "Parent category for hierarchy"
      display_order:
        type: integer
        required: false

  Brand:
    labels: ["Entity", "Organization"]
    description: "Manufacturer or brand"
    
    properties:
      brand_id:
        type: string
        required: true
        indexed: true
      name:
        type: string
        required: true
      country:
        type: string
        required: false
      website:
        type: url
        required: false

  Review:
    labels: ["Entity", "UserContent"]
    description: "Customer product review"
    
    properties:
      review_id:
        type: string
        required: true
        indexed: true
      rating:
        type: integer
        required: true
        description: "Rating 1-5 stars"
        validation_rule: "[1-5]"
      comment:
        type: string
        required: false
      created_at:
        type: timestamp
        required: true
      helpful_count:
        type: integer
        required: false
        default: 0

  Warehouse:
    labels: ["Entity", "Location"]
    description: "Physical inventory location"
    
    properties:
      warehouse_id:
        type: string
        required: true
        indexed: true
      name:
        type: string
        required: true
      location:
        type: object
        required: true
        properties:
          latitude: number
          longitude: number
          city: string
          country: string

# ============================================================================
# RELATIONSHIP TYPES (Edges)
# ============================================================================
relationships:
  
  PLACES:
    description: "Customer places an Order"
    from_entity: Customer
    to_entity: Order
    cardinality: "1:N"  # One customer, many orders
    direction: "OUT"
    strength: "essential"  # Critical business path
    
    properties:
      timestamp:
        type: timestamp
        required: true
        description: "When order was created"
      channel:
        type: enum
        required: false
        allowed_values: ["WEB", "MOBILE", "PHONE", "SOCIAL"]
      device:
        type: string
        required: false
        description: "Device used for purchase"
      ip_address:
        type: string
        required: false
    
    constraints:
      - min_occurrence: 1  # At least one order
      - temporal: "order_date >= customer.created_at"

  CONTAINS:
    description: "Order contains Products"
    from_entity: Order
    to_entity: Product
    cardinality: "M:N"
    direction: "OUT"
    strength: "essential"
    
    properties:
      quantity:
        type: integer
        required: true
        description: "Number of units ordered"
        validation_rule: ">= 1"
      unit_price:
        type: currency
        required: true
        description: "Price per unit at time of order"
        precision: 2
      discount:
        type: decimal
        required: false
        description: "Discount percentage 0-100"
      promotion_code:
        type: string
        required: false
    
    constraints:
      - min_occurrence: 1  # At least one product per order
      - verification: "unit_price >= 0"

  BELONGS_TO:
    description: "Product belongs to Category"
    from_entity: Product
    to_entity: Category
    cardinality: "M:1"
    direction: "OUT"
    strength: "essential"
    
    properties:
      is_primary:
        type: boolean
        required: false
        default: true
        description: "Is this the primary category?"
    
    constraints:
      - cardinality_constraint: "Product MUST have exactly 1 primary category"

  MANUFACTURED_BY:
    description: "Product made by a Brand"
    from_entity: Product
    to_entity: Brand
    cardinality: "M:1"
    direction: "OUT"
    strength: "important"
    
    properties:
      start_date:
        type: date
        required: false
        description: "When production began"

  REVIEWED_BY:
    description: "Product has Reviews"
    from_entity: Product
    to_entity: Review
    cardinality: "1:N"
    direction: "OUT"
    strength: "enrichment"
    
    properties:
      review_order:
        type: integer
        required: false

  WRITTEN_BY:
    description: "Review written by Customer"
    from_entity: Review
    to_entity: Customer
    cardinality: "N:1"
    direction: "OUT"
    strength: "enrichment"

  STORED_IN:
    description: "Product inventory at Warehouse"
    from_entity: Product
    to_entity: Warehouse
    cardinality: "M:N"
    direction: "OUT"
    strength: "operational"
    
    properties:
      quantity:
        type: integer
        required: true
        description: "Stock quantity at this location"
      last_updated:
        type: timestamp
        required: true
      is_primary:
        type: boolean
        required: false

  SIMILAR_TO:
    description: "Product is similar to another"
    from_entity: Product
    to_entity: Product
    cardinality: "M:N"
    direction: "UNDIRECTED"
    strength: "enrichment"
    
    properties:
      similarity_score:
        type: decimal
        required: true
        precision: 3
        validation_rule: "[0, 1]"
      reason:
        type: enum
        allowed_values: ["CATEGORY", "BRAND", "PRICE_RANGE", "FEATURES"]
        required: false

  FREQUENTLY_BOUGHT_WITH:
    description: "Products often purchased together"
    from_entity: Product
    to_entity: Product
    cardinality: "M:N"
    direction: "UNDIRECTED"
    strength: "analytical"
    
    properties:
      co_purchase_count:
        type: integer
        required: true
        description: "Number of times purchased together"
      confidence:
        type: decimal
        precision: 3
        required: true
        validation_rule: "[0, 1]"
      recommendation_rank:
        type: integer
        required: false

# ============================================================================
# INDEXES & CONSTRAINTS
# ============================================================================
indexes:
  - name: "customer_id_unique"
    entity: Customer
    properties: [customer_id]
    type: UNIQUE
    purpose: "Primary key"
    
  - name: "customer_email_idx"
    entity: Customer
    properties: [email]
    type: UNIQUE
    purpose: "Fast email lookups"
    
  - name: "product_sku_idx"
    entity: Product
    properties: [sku]
    type: UNIQUE
    purpose: "Inventory system integration"
    
  - name: "order_date_idx"
    entity: Order
    properties: [order_date]
    type: STANDARD
    purpose: "Time-based queries"
    
  - name: "order_status_idx"
    entity: Order
    properties: [status]
    type: STANDARD
    purpose: "Fulfillment queries"
    
  - name: "customer_tier_idx"
    entity: Customer
    properties: [tier]
    type: STANDARD
    purpose: "Segmentation queries"
    
  - name: "product_rating_idx"
    entity: Product
    properties: [rating]
    type: STANDARD
    purpose: "Popularity ranking"

# ============================================================================
# GOVERNANCE & SEMANTIC ANNOTATIONS
# ============================================================================
governance:
  data_owner: "E-Commerce Team"
  steward: "data-mesh-team"
  last_reviewed: "2026-02-15"
  review_frequency: "QUARTERLY"
  
  compliance:
    - gdpr: true
      description: "GDPR applies to Customer data"
      fields: [email, address, phone, name]
      retention_days: 2555  # 7 years
      
    - ccpa: true
      description: "CCPA applies to CA residents"
      fields: [email, address, phone, name, purchase_history]
      
    - pci_dss: true
      description: "Payment data compliance"
      fields: []  # No payment data stored in KG
      
  quality_metrics:
    customer_completeness: 0.95  # 95% required fields
    product_accuracy: 0.98
    order_timeliness: 1.0  # Real-time requirement
    
  audit_requirements:
    track_data_lineage: true
    log_entity_changes: true
    log_relationship_changes: true

# ============================================================================
# EXAMPLE DATA INSTANCES (Sample Graph Population)
# ============================================================================
example_instances:
  
  customers:
    - customer_id: "CUST-789012"
      name: "Alice Johnson"
      email: "alice.johnson@email.com"
      tier: "GOLD"
      lifetime_value: 5420.75
      created_at: "2024-06-15T08:30:00Z"
      
    - customer_id: "CUST-345678"
      name: "Bob Chen"
      email: "bob.chen@email.com"
      tier: "SILVER"
      lifetime_value: 1250.00
      created_at: "2025-09-20T10:15:00Z"

  products:
    - product_id: "PROD-20260215"
      sku: "SKUS8K2ZL"
      name: "Wireless Noise-Canceling Headphones Pro"
      price: 299.99
      category: "Electronics > Audio > Headphones"
      rating: 4.6
      inventory: 145
      
    - product_id: "PROD-20260214"
      sku: "SCLUB5XMN"
      name: "Premium USB-C Cable 6ft"
      price: 19.99
      category: "Electronics > Accessories > Cables"
      rating: 4.8
      inventory: 500

  relationships:
    - type: "PLACES"
      from: "CUST-789012"
      to: "ORD-2026022101"
      timestamp: "2026-02-21T14:30:00Z"
      channel: "MOBILE_APP"
      
    - type: "CONTAINS"
      from: "ORD-2026022101"
      to: "PROD-20260215"
      quantity: 1
      unit_price: 299.99
      
    - type: "CONTAINS"
      from: "ORD-2026022101"
      to: "PROD-20260214"
      quantity: 2
      unit_price: 19.99

# ============================================================================
# SEMANTIC DICTIONARY
# ============================================================================
semantic_annotations:
  
  Customer:
    definition: "An agent who purchases goods or services from the organization"
    business_term: "Buyer, Consumer, Shopper"
    related_concepts:
      - "Account (Salesforce)"
      - "Party (Generic E-Commerce)"
      - "B2C Customer (Segment)"
    
  Order:
    definition: "A transaction representing the intent and execution of a purchase"
    lifecycle:
      - "Pending": "Customer initiated purchase, not confirmed"
      - "Confirmed": "Payment processed, order acknowledged"
      - "Processing": "Items picked and packed"
      - "Shipped": "Handed to carrier"
      - "Delivered": "Received by customer"
```

This comprehensive YAML ontology covers:

✅ **Entity Definitions**: All entity types with detailed properties (required/optional, types, validation)  
✅ **Relationship Types**: All connection types with cardinality constraints and properties  
✅ **Indexes & Constraints**: What data must be unique, indexed, immutable  
✅ **Governance**: GDPR, CCPA, compliance, quality metrics, audit requirements  
✅ **Semantic Annotations**: Business meanings, definitions, related concepts  
✅ **Example Instances**: Sample customers, products, orders showing real data  
✅ **Business Rules**: Temporal constraints, cardinality rules, validation  

#### Key Advantages of YAML Approach:

| Aspect | Code-First | YAML-First |
|--------|----------|-----------|
| **Readability** | Developers only | Non-technical stakeholders |
| **Governance** | Code review required | Can be in data catalog |
| **Flexibility** | Type-safe at runtime | Easy to modify, evolve |
| **Documentation** | In comments | Self-documenting |
| **Compliance** | Hidden in code | Explicit, auditable |
| **Collaboration** | Git-centric | Data mesh-friendly |
| **Tool Integration** | IDE support | Metadata tools support |

**Use YAML for**: Organizational alignment, governance, documentation  
**Use Code for**: Type safety, validation, automation

### Phase 2: Set Up Graph Database 🗄️

**Installing Neo4j (Most Popular Choice)**

```bash
# Using Docker (easiest way)
docker run \
    --name neo4j \
    -p 7474:7474 -p 7687:7687 \
    -e NEO4J_AUTH=neo4j/your_password \
    -e NEO4J_apoc_export_file_enabled=true \
    -e NEO4J_apoc_import_file_enabled=true \
    -e NEO4J_dbms_security_procedures_unrestricted=apoc.* \
    -v $PWD/neo4j/data:/data \
    -v $PWD/neo4j/logs:/logs \
    -v $PWD/neo4j/import:/var/lib/neo4j/import \
    -v $PWD/neo4j/plugins:/plugins \
    neo4j:5.15

# Access Neo4j Browser at http://localhost:7474
```

**Initialize Schema with Constraints**

```cypher
// Create constraints to ensure data quality

// Unique identifiers
CREATE CONSTRAINT customer_id_unique IF NOT EXISTS
FOR (c:Customer) REQUIRE c.customer_id IS UNIQUE;

CREATE CONSTRAINT product_id_unique IF NOT EXISTS
FOR (p:Product) REQUIRE p.product_id IS UNIQUE;

CREATE CONSTRAINT order_id_unique IF NOT EXISTS
FOR (o:Order) REQUIRE o.order_id IS UNIQUE;

// Required properties
CREATE CONSTRAINT customer_email_exists IF NOT EXISTS
FOR (c:Customer) REQUIRE c.email IS NOT NULL;

CREATE CONSTRAINT product_price_exists IF NOT EXISTS
FOR (p:Product) REQUIRE p.price IS NOT NULL;

// Indexes for fast lookups
CREATE INDEX customer_email IF NOT EXISTS
FOR (c:Customer) ON (c.email);

CREATE INDEX product_sku IF NOT EXISTS
FOR (p:Product) ON (c.sku);

CREATE INDEX order_date IF NOT EXISTS
FOR (o:Order) ON (o.order_date);

// Composite indexes
CREATE INDEX customer_name_email IF NOT EXISTS
FOR (c:Customer) ON (c.name, c.email);
```

### Phase 3: Load Data into Graph 📥

**Python Script to Load from Relational DB**

```python
# graph_loader.py - ETL pipeline to load data into Neo4j

from neo4j import GraphDatabase
import psycopg2
from typing import Dict, List
import logging

class KnowledgeGraphLoader:
    """
    Extract data from relational DB and load into Neo4j
    """
    def __init__(self, neo4j_uri, neo4j_user, neo4j_password, postgres_config):
        self.neo4j_driver = GraphDatabase.driver(
            neo4j_uri, 
            auth=(neo4j_user, neo4j_password)
        )
        self.pg_conn = psycopg2.connect(**postgres_config)
        self.logger = logging.getLogger(__name__)
    
    def load_customers(self):
        """
        Load customer data as nodes
        """
        self.logger.info("Loading customers...")
        
        # Extract from PostgreSQL
        with self.pg_conn.cursor() as cursor:
            cursor.execute("""
                SELECT 
                    customer_id,
                    name,
                    email,
                    phone,
                    tier,
                    created_at,
                    lifetime_value
                FROM customers
                WHERE active = true
            """)
            
            customers = cursor.fetchall()
        
        # Load into Neo4j in batches
        batch_size = 1000
        with self.neo4j_driver.session() as session:
            for i in range(0, len(customers), batch_size):
                batch = customers[i:i+batch_size]
                
                session.execute_write(self._create_customer_nodes, batch)
                
                self.logger.info(f"Loaded {min(i+batch_size, len(customers))}/{len(customers)} customers")
        
        self.logger.info(f"✅ Loaded {len(customers)} customers")
    
    @staticmethod
    def _create_customer_nodes(tx, customers):
        """
        Create customer nodes in Neo4j
        """
        query = """
        UNWIND $customers AS customer
        CREATE (c:Customer {
            customer_id: customer.customer_id,
            name: customer.name,
            email: customer.email,
            phone: customer.phone,
            tier: customer.tier,
            created_at: datetime(customer.created_at),
            lifetime_value: customer.lifetime_value,
            loaded_at: datetime()
        })
        """
        
        customer_dicts = [
            {
                'customer_id': c[0],
                'name': c[1],
                'email': c[2],
                'phone': c[3],
                'tier': c[4],
                'created_at': c[5].isoformat(),
                'lifetime_value': float(c[6]) if c[6] else 0.0
            }
            for c in customers
        ]
        
        tx.run(query, customers=customer_dicts)
    
    def load_products(self):
        """
        Load products with categories and brands
        """
        self.logger.info("Loading products...")
        
        with self.pg_conn.cursor() as cursor:
            cursor.execute("""
                SELECT 
                    p.product_id,
                    p.name,
                    p.description,
                    p.price,
                    p.sku,
                    c.category_name,
                    b.brand_name
                FROM products p
                LEFT JOIN categories c ON p.category_id = c.category_id
                LEFT JOIN brands b ON p.brand_id = b.brand_id
                WHERE p.active = true
            """)
            
            products = cursor.fetchall()
        
        with self.neo4j_driver.session() as session:
            batch_size = 1000
            for i in range(0, len(products), batch_size):
                batch = products[i:i+batch_size]
                session.execute_write(self._create_product_nodes_and_relationships, batch)
        
        self.logger.info(f"✅ Loaded {len(products)} products")
    
    @staticmethod
    def _create_product_nodes_and_relationships(tx, products):
        """
        Create products and connect to categories/brands
        """
        query = """
        UNWIND $products AS product
        
        // Create or match category
        MERGE (cat:Category {name: product.category})
        
        // Create or match brand
        MERGE (brand:Brand {name: product.brand})
        
        // Create product
        CREATE (p:Product {
            product_id: product.product_id,
            name: product.name,
            description: product.description,
            price: product.price,
            sku: product.sku,
            loaded_at: datetime()
        })
        
        // Create relationships
        CREATE (p)-[:BELONGS_TO]->(cat)
        CREATE (p)-[:MANUFACTURED_BY]->(brand)
        """
        
        product_dicts = [
            {
                'product_id': p[0],
                'name': p[1],
                'description': p[2],
                'price': float(p[3]),
                'sku': p[4],
                'category': p[5] or 'Uncategorized',
                'brand': p[6] or 'Unknown'
            }
            for p in products
        ]
        
        tx.run(query, products=product_dicts)
    
    def load_orders_and_relationships(self):
        """
        Load orders and create customer-order-product relationships
        """
        self.logger.info("Loading orders...")
        
        with self.pg_conn.cursor() as cursor:
            cursor.execute("""
                SELECT 
                    o.order_id,
                    o.customer_id,
                    o.order_date,
                    o.total,
                    o.status,
                    oi.product_id,
                    oi.quantity,
                    oi.unit_price
                FROM orders o
                JOIN order_items oi ON o.order_id = oi.order_id
                WHERE o.order_date >= NOW() - INTERVAL '1 year'
            """)
            
            order_items = cursor.fetchall()
        
        # Group by order
        orders = {}
        for row in order_items:
            order_id = row[0]
            if order_id not in orders:
                orders[order_id] = {
                    'order_id': order_id,
                    'customer_id': row[1],
                    'order_date': row[2].isoformat(),
                    'total': float(row[3]),
                    'status': row[4],
                    'items': []
                }
            orders[order_id]['items'].append({
                'product_id': row[5],
                'quantity': row[6],
                'unit_price': float(row[7])
            })
        
        with self.neo4j_driver.session() as session:
            for order_id, order_data in orders.items():
                session.execute_write(
                    self._create_order_with_relationships,
                    order_data
                )
        
        self.logger.info(f"✅ Loaded {len(orders)} orders")
    
    @staticmethod
    def _create_order_with_relationships(tx, order):
        """
        Create order and all its relationships
        """
        query = """
        // Match customer
        MATCH (c:Customer {customer_id: $customer_id})
        
        // Create order
        CREATE (o:Order {
            order_id: $order_id,
            order_date: datetime($order_date),
            total: $total,
            status: $status,
            loaded_at: datetime()
        })
        
        // Customer places order
        CREATE (c)-[:PLACES {
            timestamp: datetime($order_date)
        }]->(o)
        
        // Add products
        UNWIND $items AS item
        MATCH (p:Product {product_id: item.product_id})
        CREATE (o)-[:CONTAINS {
            quantity: item.quantity,
            unit_price: item.unit_price
        }]->(p)
        """
        
        tx.run(
            query,
            customer_id=order['customer_id'],
            order_id=order['order_id'],
            order_date=order['order_date'],
            total=order['total'],
            status=order['status'],
            items=order['items']
        )
    
    def run_full_load(self):
        """
        Execute complete ETL pipeline
        """
        self.logger.info("🚀 Starting knowledge graph load...")
        
        try:
            self.load_customers()
            self.load_products()
            self.load_orders_and_relationships()
            
            self.logger.info("✅ Knowledge graph load complete!")
            
        except Exception as e:
            self.logger.error(f"❌ Load failed: {str(e)}")
            raise
        
        finally:
            self.neo4j_driver.close()
            self.pg_conn.close()

# Usage
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    
    loader = KnowledgeGraphLoader(
        neo4j_uri="bolt://localhost:7687",
        neo4j_user="neo4j",
        neo4j_password="your_password",
        postgres_config={
            'host': 'localhost',
            'database': 'ecommerce',
            'user': 'postgres',
            'password': 'postgres'
        }
    )
    
    loader.run_full_load()
```

### Phase 4: Add Semantic Enrichment ✨

**Enrich Graph with AI-Generated Insights**

```python
# enrichment.py - Add semantic metadata to the graph

from neo4j import GraphDatabase
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

class GraphEnricher:
    """
    Add AI-powered enrichment to knowledge graph
    """
    def __init__(self, neo4j_uri, neo4j_user, neo4j_password):
        self.driver = GraphDatabase.driver(neo4j_uri, auth=(neo4j_user, neo4j_password))
        self.embedding_model = SentenceTransformer('all-MiniLM-L6-v2')
    
    def add_product_embeddings(self):
        """
        Create vector embeddings for products for similarity search
        """
        print("🧠 Generating product embeddings...")
        
        with self.driver.session() as session:
            # Get all products
            result = session.run("""
                MATCH (p:Product)
                RETURN p.product_id AS id, 
                       p.name AS name, 
                       p.description AS description
            """)
            
            products = list(result)
        
        # Generate embeddings
        for product in products:
            text = f"{product['name']} {product['description'] or ''}"
            embedding = self.embedding_model.encode(text).tolist()
            
            # Store embedding in graph
            with self.driver.session() as session:
                session.run("""
                    MATCH (p:Product {product_id: $id})
                    SET p.embedding = $embedding
                """, id=product['id'], embedding=embedding)
        
        print(f"✅ Added embeddings to {len(products)} products")
    
    def create_similar_product_relationships(self, threshold=0.75):
        """
        Find similar products and create SIMILAR_TO relationships
        """
        print(f"🔍 Finding similar products (threshold: {threshold})...")
        
        with self.driver.session() as session:
            # Get all products with embeddings
            result = session.run("""
                MATCH (p:Product)
                WHERE p.embedding IS NOT NULL
                RETURN p.product_id AS id, p.embedding AS embedding
            """)
            
            products = list(result)
        
        # Calculate similarities
        similarities_created = 0
        
        for i, prod_a in enumerate(products):
            emb_a = np.array(prod_a['embedding'])
            
            for prod_b in products[i+1:]:
                emb_b = np.array(prod_b['embedding'])
                
                similarity = cosine_similarity([emb_a], [emb_b])[0][0]
                
                if similarity > threshold:
                    # Create SIMILAR_TO relationship
                    with self.driver.session() as session:
                        session.run("""
                            MATCH (a:Product {product_id: $id_a})
                            MATCH (b:Product {product_id: $id_b})
                            MERGE (a)-[r:SIMILAR_TO]->(b)
                            SET r.similarity_score = $score
                        """, 
                        id_a=prod_a['id'],
                        id_b=prod_b['id'],
                        score=float(similarity))
                    
                    similarities_created += 1
        
        print(f"✅ Created {similarities_created} SIMILAR_TO relationships")
    
    def add_customer_segments(self):
        """
        Analyze customer behavior and add segment labels
        """
        print("🎯 Analyzing customer segments...")
        
        with self.driver.session() as session:
            # High-value customers
            session.run("""
                MATCH (c:Customer)
                WHERE c.lifetime_value > 1000
                SET c:HighValueCustomer
            """)
            
            # Frequent buyers
            session.run("""
                MATCH (c:Customer)-[:PLACES]->(o:Order)
                WITH c, count(o) AS order_count
                WHERE order_count > 10
                SET c:FrequentBuyer
            """)
            
            # At-risk customers (no recent orders)
            session.run("""
                MATCH (c:Customer)
                OPTIONAL MATCH (c)-[:PLACES]->(o:Order)
                WITH c, max(o.order_date) AS last_order
                WHERE last_order < datetime() - duration({months: 6})
                SET c:AtRisk
            """)
        
        print("✅ Added customer segments")
    
    def add_recommendation_relationships(self):
        """
        Create "frequently bought together" relationships
        """
        print("🛒 Finding product combinations...")
        
        with self.driver.session() as session:
            session.run("""
                // Find products frequently bought together
                MATCH (p1:Product)<-[:CONTAINS]-(o:Order)-[:CONTAINS]->(p2:Product)
                WHERE p1 <> p2
                WITH p1, p2, count(*) AS co_occurrences
                WHERE co_occurrences >= 5
                MERGE (p1)-[r:FREQUENTLY_BOUGHT_WITH]->(p2)
                SET r.co_occurrences = co_occurrences,
                    r.confidence = toFloat(co_occurrences) / 100.0
            """)
        
        print("✅ Added product recommendations")

# Usage
enricher = GraphEnricher(
    neo4j_uri="bolt://localhost:7687",
    neo4j_user="neo4j",
    neo4j_password="your_password"
)

enricher.add_product_embeddings()
enricher.create_similar_product_relationships(threshold=0.75)
enricher.add_customer_segments()
enricher.add_recommendation_relationships()
```

---

## Graph Database Technologies

### Technology Landscape 🗺️

```mermaid
graph LR
    subgraph "Property Graphs"
    A1[Neo4j<br/>⭐ Most Popular<br/>Cypher Query Language]
    A2[Amazon Neptune<br/>☁️ AWS Managed<br/>Gremlin & SPARQL]
    A3[TigerGraph<br/>⚡ Real-time Analytics<br/>GSQL]
    A4[JanusGraph<br/>🔓 Open Source<br/>Distributed]
    end
    
    subgraph "RDF Triple Stores"
    B1[Stardog<br/>📊 Enterprise<br/>Knowledge Graphs]
    B2[GraphDB<br/>🧠 Semantic Reasoning<br/>SPARQL]
    B3[AllegroGraph<br/>🔬 Scientific<br/>Geospatial]
    end
    
    subgraph "Multi-Model"
    C1[ArangoDB<br/>🔄 Document + Graph<br/>AQL]
    C2[Azure Cosmos DB<br/>☁️ Microsoft<br/>Gremlin API]
    C3[OrientDB<br/>⚡ Fast Traversals<br/>SQL-like]
    end
    
    style A1 fill:#90EE90
    style A2 fill:#E1F5FF
    style B1 fill:#FFE4B5
```

### Technology Comparison

| Database | Best For | Query Language | Cloud Options | License | When to Use |
|----------|----------|----------------|---------------|---------|-------------|
| **Neo4j** 🏆 | General purpose, OLTP | Cypher (SQL-like) | Aura (managed) | GPL/Commercial | Most enterprise use cases, large community |
| **Amazon Neptune** ☁️ | AWS ecosystem | Gremlin, SPARQL, openCypher | AWS only | Proprietary | Already on AWS, need managed service |
| **TigerGraph** ⚡ | Real-time analytics, ML | GSQL | Cloud & on-prem | Commercial | Fraud detection, recommendations, deep analytics |
| **JanusGraph** 🔓 | Massive scale, distributed | Gremlin | Self-managed | Apache 2.0 | Need open source, billions of edges |
| **Stardog** 📊 | Semantic reasoning, ontologies | SPARQL | Cloud & on-prem | Commercial | Healthcare, pharma, knowledge management |
| **ArangoDB** 🔄 | Flexible data models | AQL | Managed cloud | Apache 2.0 | Mixed workloads (docs + graphs) |

### Neo4j: The Industry Standard 🥇

**Why Neo4j Wins for Most Projects:**

```mermaid
mindmap
  root((Neo4j<br/>Advantages))
    Maturity
      15+ years
      Battle tested
      Stable APIs
    Performance
      Billions of nodes
      Fast traversals
      Query optimization
    Ecosystem
      Large community
      Tons of plugins
      Great docs
    Developer Experience
      Cypher is intuitive
      Browser UI
      Python/Java/JS drivers
    Enterprise Features
      ACID transactions
      Clustering
      Backup/restore
      Security/RBAC
```

**Real Production Stack with Neo4j:**

```python
# production_config.py - Real-world Neo4j configuration

from neo4j import GraphDatabase
from neo4j.exceptions import ServiceUnavailable
import logging
from functools import wraps
import time

class ProductionNeo4jConnection:
    """
    Production-ready Neo4j connection with retry logic,
    connection pooling, and monitoring
    """
    
    def __init__(self, uri, user, password, database="neo4j"):
        self.uri = uri
        self.user = user
        self.password = password
        self.database = database
        
        # Connection pool configuration
        self.driver = GraphDatabase.driver(
            uri,
            auth=(user, password),
            max_connection_lifetime=3600,  # 1 hour
            max_connection_pool_size=50,   # Max 50 connections
            connection_acquisition_timeout=60,  # 60 seconds timeout
            encrypted=True,  # Always use encryption in production
            trust=True
        )
        
        self.logger = logging.getLogger(__name__)
        
        # Verify connectivity
        self.verify_connectivity()
    
    def verify_connectivity(self):
        """Test database connection"""
        try:
            with self.driver.session(database=self.database) as session:
                result = session.run("RETURN 1 AS num")
                assert result.single()['num'] == 1
                self.logger.info(f"✅ Connected to Neo4j at {self.uri}")
        except Exception as e:
            self.logger.error(f"❌ Failed to connect to Neo4j: {str(e)}")
            raise
    
    def retry_on_failure(max_retries=3, backoff_factor=2):
        """
        Decorator for automatic retry with exponential backoff
        """
        def decorator(func):
            @wraps(func)
            def wrapper(*args, **kwargs):
                retries = 0
                while retries < max_retries:
                    try:
                        return func(*args, **kwargs)
                    except ServiceUnavailable as e:
                        retries += 1
                        if retries >= max_retries:
                            raise
                        
                        wait_time = backoff_factor ** retries
                        logging.warning(
                            f"Service unavailable. Retry {retries}/{max_retries} "
                            f"in {wait_time}s: {str(e)}"
                        )
                        time.sleep(wait_time)
                return func(*args, **kwargs)
            return wrapper
        return decorator
    
    @retry_on_failure(max_retries=3)
    def execute_read(self, query, parameters=None):
        """
        Execute read query with automatic retry
        """
        with self.driver.session(database=self.database) as session:
            result = session.run(query, parameters or {})
            return [record.data() for record in result]
    
    @retry_on_failure(max_retries=3)
    def execute_write(self, query, parameters=None):
        """
        Execute write query in a transaction
        """
        with self.driver.session(database=self.database) as session:
            result = session.execute_write(
                lambda tx: tx.run(query, parameters or {})
            )
            return result
    
    def execute_batch_write(self, query, batch_data, batch_size=1000):
        """
        Execute large batch writes efficiently
        """
        total = len(batch_data)
        self.logger.info(f"Starting batch write of {total} records...")
        
        for i in range(0, total, batch_size):
            batch = batch_data[i:i+batch_size]
            
            with self.driver.session(database=self.database) as session:
                session.execute_write(
                    lambda tx: tx.run(query, {'batch': batch})
                )
            
            self.logger.info(f"Processed {min(i+batch_size, total)}/{total}")
        
        self.logger.info("✅ Batch write complete")
    
    def get_database_stats(self):
        """
        Get current database statistics
        """
        stats_query = """
        CALL apoc.meta.stats() YIELD nodeCount, relCount, labelCount, propertyKeyCount
        RETURN nodeCount, relCount, labelCount, propertyKeyCount
        """
        
        result = self.execute_read(stats_query)
        return result[0] if result else {}
    
    def create_indexes_and_constraints(self):
        """
        Set up production indexes and constraints
        """
        self.logger.info("Setting up indexes and constraints...")
        
        # Constraints (will be automatically indexed)
        constraints = [
            "CREATE CONSTRAINT customer_id_unique IF NOT EXISTS FOR (c:Customer) REQUIRE c.customer_id IS UNIQUE",
            "CREATE CONSTRAINT product_id_unique IF NOT EXISTS FOR (p:Product) REQUIRE p.product_id IS UNIQUE",
            "CREATE CONSTRAINT order_id_unique IF NOT EXISTS FOR (o:Order) REQUIRE o.order_id IS UNIQUE",
        ]
        
        # Additional indexes for common queries
        indexes = [
            "CREATE INDEX customer_email IF NOT EXISTS FOR (c:Customer) ON (c.email)",
            "CREATE INDEX customer_tier IF NOT EXISTS FOR (c:Customer) ON (c.tier)",
            "CREATE INDEX product_price IF NOT EXISTS FOR (p:Product) ON (p.price)",
            "CREATE INDEX order_date IF NOT EXISTS FOR (o:Order) ON (o.order_date)",
            "CREATE INDEX order_status IF NOT EXISTS FOR (o:Order) ON (o.status)",
        ]
        
        # Full-text search indexes
        fulltext = [
            """
            CREATE FULLTEXT INDEX product_search IF NOT EXISTS
            FOR (p:Product) ON EACH [p.name, p.description]
            """,
            """
            CREATE FULLTEXT INDEX customer_search IF NOT EXISTS
            FOR (c:Customer) ON EACH [c.name, c.email]
            """
        ]
        
        for constraint in constraints:
            try:
                self.execute_write(constraint)
                self.logger.info(f"✅ Created: {constraint[:50]}...")
            except Exception as e:
                self.logger.warning(f"Constraint already exists or failed: {str(e)}")
        
        for index in indexes + fulltext:
            try:
                self.execute_write(index)
                self.logger.info(f"✅ Created: {index[:50]}...")
            except Exception as e:
                self.logger.warning(f"Index already exists or failed: {str(e)}")
    
    def close(self):
        """Close driver connection"""
        if self.driver:
            self.driver.close()
            self.logger.info("Neo4j connection closed")

# Usage in production
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    
    # Production configuration
    db = ProductionNeo4jConnection(
        uri="neo4j+s://your-production-server.databases.neo4j.io",
        user="neo4j",
        password=os.getenv("NEO4J_PASSWORD"),  # Never hardcode!
        database="production"
    )
    
    # Set up schema
    db.create_indexes_and_constraints()
    
    # Get stats
    stats = db.get_database_stats()
    print(f"Database stats: {stats}")
    
    # Example query
    customers = db.execute_read("""
        MATCH (c:Customer)-[:PLACES]->(o:Order)
        WHERE o.order_date >= datetime() - duration({months: 1})
        RETURN c.customer_id, c.name, count(o) AS recent_orders
        ORDER BY recent_orders DESC
        LIMIT 10
    """)
    
    print(f"Top 10 customers this month: {customers}")
    
    db.close()
```

---

## Querying Knowledge Graphs

### Cypher: The Graph Query Language 🔍

**Cypher is like SQL's cooler, more visual cousin** - designed specifically for graph traversals.

```mermaid
graph TD
    subgraph "SQL World 👴"
    A1[Think in Tables]
    A2[Write JOINs]
    A3[Hope optimizer helps]
    A4[😰 Complex for graphs]
    end
    
    subgraph "Cypher World 🎨"
    B1[Think in Patterns]
    B2[Draw relationships]
    B3[Natural traversal]
    B4[😊 Intuitive for graphs]
    end
    
    A1 --> A2 --> A3 --> A4
    B1 --> B2 --> B3 --> B4
    
    style A4 fill:#ffcccc
    style B4 fill:#90EE90
```

### Real-World Query Examples

**1. Customer 360 View** 👤

```cypher
// Get complete customer profile with all relationships

MATCH (c:Customer {customer_id: 'CUST-12345'})

// Get customer's orders
OPTIONAL MATCH (c)-[:PLACES]->(o:Order)-[:CONTAINS]->(p:Product)

// Get customer's segment
OPTIONAL MATCH (c)-[:BELONGS_TO]->(seg:Segment)

// Get similar customers
OPTIONAL MATCH (c)-[:SIMILAR_TO]->(similar:Customer)

// Get governance policies
OPTIONAL MATCH (c)-[:GOVERNED_BY]->(policy:Policy)

RETURN 
    c AS customer,
    collect(DISTINCT o) AS orders,
    collect(DISTINCT p) AS products_purchased,
    seg AS segment,
    collect(DISTINCT similar) AS similar_customers,
    collect(DISTINCT policy) AS applicable_policies
```

**2. Product Recommendations** 🛒

```cypher
// Find products to recommend based on multiple signals

MATCH (customer:Customer {customer_id: $customerId})

// Products frequently bought together with customer's purchases
MATCH (customer)-[:PLACES]->(:Order)-[:CONTAINS]->(purchased:Product)
MATCH (purchased)-[:FREQUENTLY_BOUGHT_WITH]->(recommended:Product)
WHERE NOT (customer)-[:PLACES]->(:Order)-[:CONTAINS]->(recommended)

WITH customer, recommended, count(*) AS frequency_score

// Add similarity-based recommendations
OPTIONAL MATCH (purchased2:Product)<-[:CONTAINS]-(:Order)<-[:PLACES]-(customer)
MATCH (recommended)-[:SIMILAR_TO]-(purchased2)

WITH customer, recommended, 
     frequency_score + count(*) AS total_score

// Consider customer segment preferences
MATCH (customer)-[:BELONGS_TO]->(seg:Segment)
MATCH (seg)-[:PREFERS]->(category:Category)<-[:BELONGS_TO]-(recommended)

WITH recommended, 
     total_score + 10 AS final_score,
     collect(DISTINCT seg.name) AS segments

RETURN 
    recommended.product_id AS product_id,
    recommended.name AS name,
    recommended.price AS price,
    final_score AS recommendation_score,
    segments
ORDER BY final_score DESC
LIMIT 10
```

**3. Fraud Detection** 🚨

```cypher
// Detect suspicious patterns: shared devices, addresses, payment methods

MATCH (c1:Customer)-[:USES_DEVICE]->(device:Device)<-[:USES_DEVICE]-(c2:Customer)
WHERE c1 <> c2
  AND c1.created_at > datetime() - duration({days: 30})
  AND c2.created_at > datetime() - duration({days: 30})

// Check if they also share addresses
OPTIONAL MATCH (c1)-[:HAS_ADDRESS]->(addr:Address)<-[:HAS_ADDRESS]-(c2)

// Check if they share payment methods
OPTIONAL MATCH (c1)-[:USES_PAYMENT]->(pm:PaymentMethod)<-[:USES_PAYMENT]-(c2)

// Check for high-value orders
MATCH (c1)-[:PLACES]->(o1:Order)
MATCH (c2)-[:PLACES]->(o2:Order)
WHERE o1.total > 500 OR o2.total > 500

WITH c1, c2, device,
     count(DISTINCT addr) AS shared_addresses,
     count(DISTINCT pm) AS shared_payment_methods,
     avg(o1.total) AS c1_avg_order,
     avg(o2.total) AS c2_avg_order

WHERE shared_addresses > 0 OR shared_payment_methods > 0

RETURN 
    c1.customer_id AS customer_1,
    c2.customer_id AS customer_2,
    device.device_id AS shared_device,
    shared_addresses,
    shared_payment_methods,
    c1_avg_order,
    c2_avg_order,
    'high' AS risk_level
ORDER BY shared_addresses + shared_payment_methods DESC
```

**4. Impact Analysis (Data Lineage)** 📊

```cypher
// If we change this column, what gets affected downstream?

MATCH path = (col:Column {name: 'customer_email'})-[:FEEDS_INTO*]->(downstream)
WHERE downstream:Column OR downstream:Report OR downstream:Dashboard OR downstream:MLModel

UNWIND nodes(path) AS node
UNWIND relationships(path) AS rel

RETURN 
    col.name AS source_column,
    col.table AS source_table,
    collect(DISTINCT labels(node)) AS affected_types,
    collect(DISTINCT {
        type: labels(node)[0],
        name: node.name,
        owner: node.owner,
        criticality: node.criticality
    }) AS affected_assets,
    length(path) AS degrees_of_separation
ORDER BY degrees_of_separation
```

**5. Semantic Search with Embeddings** 🔍

```cypher
// Find products semantically similar to a search query
// (Using vector similarity search)

// First, get the query embedding (from your application)
WITH $query_embedding AS query_vec

// Find products with similar embeddings
MATCH (p:Product)
WHERE p.embedding IS NOT NULL

WITH p, 
     gds.similarity.cosine(query_vec, p.embedding) AS similarity
WHERE similarity > 0.7

// Boost by business rules
MATCH (p)-[:BELONGS_TO]->(cat:Category)
MATCH (p)-[:MANUFACTURED_BY]->(brand:Brand)

WITH p, similarity, cat, brand,
     CASE 
         WHEN p.inventory > 0 THEN 1.2  // In stock boost
         ELSE 1.0 
     END AS inventory_boost,
     CASE 
         WHEN p.avg_rating > 4.0 THEN 1.1  // High rating boost
         ELSE 1.0 
     END AS rating_boost

RETURN 
    p.product_id AS product_id,
    p.name AS name,
    p.description AS description,
    p.price AS price,
    cat.name AS category,
    brand.name AS brand,
    similarity * inventory_boost * rating_boost AS final_score
ORDER BY final_score DESC
LIMIT 20
```

### Query Performance Tips 🚀

```mermaid
flowchart TD
    A[Query Performance] --> B[Index Strategy]
    A --> C[Query Patterns]
    A --> D[Data Modeling]
    
    B --> B1[✅ Index frequently filtered properties]
    B --> B2[✅ Use constraints for unique values]
    B --> B3[✅ Create full-text indexes for search]
    
    C --> C1[✅ Start queries with indexed lookups]
    C --> C2[✅ Use PROFILE to analyze]
    C --> C3[✅ Limit result sets early]
    C --> C4[❌ Avoid Cartesian products]
    
    D --> D1[✅ Model for your queries]
    D --> D2[✅ Denormalize when needed]
    D --> D3[✅ Pre-compute expensive relationships]
    
    style B1 fill:#90EE90
    style B2 fill:#90EE90
    style B3 fill:#90EE90
    style C1 fill:#90EE90
    style C2 fill:#90EE90
    style C3 fill:#90EE90
    style C4 fill:#ffcccc
    style D1 fill:#90EE90
    style D2 fill:#90EE90
    style D3 fill:#90EE90
```

**Example: Bad vs. Good Query**

```cypher
// ❌ BAD: Scans all customers and orders
MATCH (c:Customer)-[:PLACES]->(o:Order)
WHERE o.order_date > datetime('2026-01-01')
  AND c.tier = 'Gold'
RETURN c, o

// ✅ GOOD: Start with indexed lookup
MATCH (c:Customer {tier: 'Gold'})
MATCH (c)-[:PLACES]->(o:Order)
WHERE o.order_date > datetime('2026-01-01')
RETURN c, o

// ✅ EVEN BETTER: Use index on date too
MATCH (o:Order)
WHERE o.order_date > datetime('2026-01-01')
MATCH (c:Customer {tier: 'Gold'})-[:PLACES]->(o)
RETURN c, o
```

---

## Real-World Project Examples

### Example 1: LinkedIn's Economic Graph 💼

**Scale & Impact:**
- 🌐 **800+ million** members
- 🏢 **50+ million** companies
- 💼 **20+ million** job listings
- 🎓 **40,000+** skills
- 🔗 Billions of connections

**Architecture:**

```mermaid
graph TD
    subgraph "Data Sources"
    A1[Member Profiles]
    A2[Company Pages]
    A3[Job Postings]
    A4[Skills Data]
    A5[Engagement Events]
    end
    
    subgraph "Graph Processing"
    B1[Real-time Ingestion<br/>Kafka Streams]
    B2[Entity Resolution<br/>Dedupe Members/Companies]
    B3[Relationship Extraction<br/>ML Models]
    end
    
    A1 & A2 & A3 & A4 & A5 --> B1
    B1 --> B2
    B2 --> B3
    
    subgraph "Knowledge Graph"
    C1[Member Nodes<br/>800M+]
    C2[Company Nodes<br/>50M+]
    C3[Skill Nodes<br/>40K+]
    C4[Job Nodes<br/>20M+]
    end
    
    B3 --> C1 & C2 & C3 & C4
    
    subgraph "Applications"
    D1[🔍 Job Recommendations]
    D2[📊 Labor Market Insights]
    D3[🎯 Talent Search]
    D4[📈 Skills Gap Analysis]
    D5[🤝 Network Growth]
    end
    
    C1 & C2 & C3 & C4 --> D1 & D2 & D3 & D4 & D5
    
    style C1 fill:#90EE90
    style C2 fill:#E1F5FF
    style C3 fill:#FFE4B5
    style C4 fill:#FFB6C6
```

**Key Relationships:**

```cypher
// Simplified LinkedIn Economic Graph schema

(:Member)-[:WORKS_AT]->(:Company)
(:Member)-[:HAS_SKILL]->(:Skill)
(:Member)-[:EDUCATED_AT]->(:School)
(:Member)-[:CONNECTS_WITH]->(:Member)
(:Member)-[:APPLIED_TO]->(:Job)
(:Job)-[:REQUIRES_SKILL]->(:Skill)
(:Job)-[:POSTED_BY]->(:Company)
(:Company)-[:IN_INDUSTRY]->(:Industry)
(:Skill)-[:RELATED_TO]->(:Skill)
```

**Business Value:**
- 💰 **$15B+ annual revenue** driven by knowledge graph
- 🎯 **3x better** job recommendations than keyword search
- 📊 Publishes **Economic Graph reports** influencing policy

### Example 2: Google Knowledge Graph 🌎

**The Mother of All Knowledge Graphs!**

**Scale:**
- 🧠 **500+ billion** facts
- 🔗 **5+ billion** entities
- 🌐 **70+ billion** relationships
- 🗣️ **1 trillion** queries answered/year

```mermaid
graph TD
    subgraph "Data Sources"
    A1[Wikipedia]
    A2[Wikidata]
    A3[CIA World Factbook]
    A4[Web Crawl]
    A5[User Signals]
    end
    
    subgraph "Knowledge Extraction"
    B1[NLP Pipeline<br/>Entity Extraction]
    B2[Relation Extraction<br/>ML Models]
    B3[Entity Disambiguation<br/>Linking]
    B4[Fact Verification<br/>Trust Scoring]
    end
    
    A1 & A2 & A3 & A4 & A5 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
    
    subgraph "Knowledge Graph"
    C1[Entities<br/>People, Places, Things]
    C2[Attributes<br/>Properties, Facts]
    C3[Relationships<br/>Semantic Connections]
    C4[Ontology<br/>Types & Schema]
    end
    
    B4 --> C1 & C2 & C3 & C4
    
    subgraph "Applications"
    D1[🔍 Search Results<br/>Knowledge Panels]
    D2[🗣️ Google Assistant<br/>Voice Answers]
    D3[📊 Data Commons<br/>Public Data]
    D4[🎬 YouTube<br/>Entity Recognition]
    D5[📧 Gmail<br/>Smart Compose]
    end
    
    C1 & C2 & C3 & C4 --> D1 & D2 & D3 & D4 & D5
    
    style C1 fill:#90EE90
    style C2 fill:#E1F5FF
    style C3 fill:#FFE4B5
    style C4 fill:#FFB6C6
```

**Example Query Flow:**

```
User searches: "Who is the CEO of Tesla?"

1. Entity Recognition: "Tesla" → Company entity (Q478214)
2. Relation Lookup: CEO_OF relationship
3. Graph Traversal: Tesla -[CEO_OF]-> Elon Musk
4. Answer Panel: Shows Elon Musk with photo, bio, net worth
```

**Technology Stack:**
- 🗄️ Custom distributed graph database
- 🔄 Real-time indexing via Bigtable
- 🧠 TensorFlow for ML-based extraction
- ⚡ Sub-100ms query latency

### Example 3: Amazon Product Graph 🛒

**The Graph That Prints Money!**

**Scale:**
- 📦 **350+ million** products
- 🏷️ **Billions** of attributes
- 🔗 **Trillions** of relationships
- 💰 **35%** of sales driven by recommendations

```mermaid
graph TD
    subgraph "Product Knowledge Graph"
    P1[Product]
    P2[Category]
    P3[Brand]
    P4[Customer]
    P5[Review]
    P6[Attribute]
    end
    
    P1 -->|BELONGS_TO| P2
    P1 -->|MANUFACTURED_BY| P3
    P1 -->|HAS_ATTRIBUTE| P6
    P4 -->|PURCHASED| P1
    P4 -->|VIEWED| P1
    P4 -->|WROTE| P5
    P5 -->|ABOUT| P1
    P1 -->|SIMILAR_TO| P1
    P1 -->|FREQUENTLY_BOUGHT_WITH| P1
    P1 -->|ALTERNATIVE_TO| P1
    
    subgraph "Recommendation Engine"
    R1[Collaborative Filtering<br/>Users who bought X also bought Y]
    R2[Content-Based<br/>Products with similar attributes]
    R3[Session-Based<br/>Real-time browsing patterns]
    R4[Knowledge Graph<br/>Semantic relationships]
    end
    
    P1 & P2 & P3 & P4 & P5 & P6 --> R1 & R2 & R3 & R4
    
    R1 & R2 & R3 & R4 --> D1[🎯 Personalized<br/>Recommendations]
    
    style P1 fill:#90EE90
    style D1 fill:#FFB6C6
```

**Real Recommendation Query:**

```cypher
// Simplified version of Amazon's recommendation logic

MATCH (customer:Customer {id: $customerId})

// Get recently viewed products
MATCH (customer)-[v:VIEWED]->(viewed:Product)
WHERE v.timestamp > datetime() - duration({days: 7})

// Find similar products
MATCH (viewed)-[:SIMILAR_TO]->(similar:Product)
WHERE NOT (customer)-[:PURCHASED]->(similar)

// Find frequently bought together
MATCH (purchased:Product)<-[:PURCHASED]-(customer)
MATCH (purchased)-[:FREQUENTLY_BOUGHT_WITH]->(fbt:Product)
WHERE NOT (customer)-[:PURCHASED]->(fbt)

// Combine scores
WITH similar, count(DISTINCT viewed) * 2 AS similarity_score
WITH fbt, count(DISTINCT purchased) * 3 AS fbt_score

WITH 
    coalesce(similar, fbt) AS product,
    coalesce(similarity_score, 0) + coalesce(fbt_score, 0) AS total_score

// Apply business rules
MATCH (product)-[:BELONGS_TO]->(cat:Category)
WHERE product.in_stock = true
  AND product.price < $max_price
  AND cat.name IN $preferred_categories

RETURN 
    product.id,
    product.name,
    product.price,
    product.rating,
    total_score
ORDER BY total_score DESC, product.rating DESC
LIMIT 20
```

**Business Impact:**
- 💰 Estimated **$29B+ annual revenue** from recommendations
- 📈 **35%** of purchases influenced by KG-driven recommendations
- ⚡ Real-time updates: **50M+** graph updates/second

### Example 4: Healthcare Knowledge Graph (Real Hospital) 🏥

**Use Case:** Major US hospital system connecting patients, diagnoses, treatments, research

**Graph Schema:**

```mermaid
graph TD
    subgraph "Patient Care"
    P[Patient]
    D[Diagnosis]
    T[Treatment]
    M[Medication]
    L[Lab Result]
    end
    
    subgraph "Medical Knowledge"
    DI[Disease]
    SY[Symptom]
    DR[Drug]
    GE[Gene]
    PR[Procedure]
    end
    
    subgraph "Research & Trials"
    CT[Clinical Trial]
    PU[Publication]
    EV[Evidence]
    end
    
    subgraph "Governance"
    HI[HIPAA_Policy]
    CO[Consent]
    AU[Audit_Log]
    end
    
    P -->|HAS_DIAGNOSIS| D
    D -->|MAPPED_TO| DI
    P -->|RECEIVED_TREATMENT| T
    T -->|USED_MEDICATION| M
    M -->|IS_DRUG| DR
    P -->|HAS_LAB_RESULT| L
    DI -->|HAS_SYMPTOM| SY
    DR -->|TREATS| DI
    DR -->|INTERACTS_WITH| DR
    DI -->|ASSOCIATED_WITH_GENE| GE
    CT -->|INVESTIGATES| DI
    PU -->|PROVIDES_EVIDENCE| EV
    EV -->|SUPPORTS| T
    P -->|GOVERNED_BY| HI
    P -->|HAS_CONSENT| CO
    P -->|TRACKED_BY| AU
    
    style P fill:#90EE90
    style HI fill:#FFB6C6
    style AU fill:#FFE4B5
```

**Real Query: Drug Interaction Check**

```cypher
// Check if new medication conflicts with patient's current meds

MATCH (patient:Patient {id: $patientId})
MATCH (patient)-[:CURRENTLY_TAKING]->(current:Medication)-[:IS_DRUG]->(drug1:Drug)

// Check new medication
MATCH (new:Drug {id: $newDrugId})

// Find interactions
MATCH (drug1)-[interaction:INTERACTS_WITH]-(new)

// Get severity and evidence
MATCH (interaction)-[:HAS_EVIDENCE]->(evidence:Evidence)
MATCH (evidence)<-[:PROVIDES_EVIDENCE]-(publication:Publication)

RETURN 
    patient.name AS patient,
    collect(DISTINCT drug1.name) AS current_medications,
    new.name AS new_medication,
    interaction.severity AS severity,
    interaction.description AS interaction_description,
    collect({
        evidence_level: evidence.level,
        publication: publication.title,
        year: publication.year
    }) AS supporting_evidence
ORDER BY interaction.severity DESC
```

**Business Value:**
- ✅ **Reduced adverse drug interactions by 40%**
- 🎯 **Personalized treatment plans** based on patient graph
- 📊 **Research insights** from connected clinical data
- 🔒 **Audit trails** for HIPAA compliance

---

## Integration Patterns

### Pattern 1: The Federated Query Pattern 🌐

**Problem:** You have data in multiple systems and don't want to duplicate everything into the graph.

**Solution:** Keep authoritative data in source systems, use graph for relationships and metadata.

```mermaid
flowchart TD
    subgraph "Knowledge Graph"
    KG[Lightweight Nodes<br/>IDs + Metadata<br/>Relationships]
    end
    
    subgraph "Source Systems"
    DB1[(PostgreSQL<br/>Customer Data)]
    DB2[(MongoDB<br/>Product Catalog)]
    DB3[(S3<br/>Documents)]
    DB4[(Salesforce<br/>CRM)]
    end
    
    APP[Application] --> KG
    KG -->|1. Get related IDs| KG
    KG -->|2. Fetch details| DB1
    KG -->|2. Fetch details| DB2
    KG -->|2. Fetch details| DB3
    KG -->|2. Fetch details| DB4
    DB1 & DB2 & DB3 & DB4 -->|3. Enrich response| APP
    
    style KG fill:#90EE90
```

**Implementation:**

```python
# federated_query.py - Pattern for federated graph queries

from neo4j import GraphDatabase
import psycopg2
import requests
from typing import Dict, List
import asyncio
import aiohttp

class FederatedGraphQuery:
    """
    Query pattern that keeps graph lightweight and federates 
    to source systems for detailed data
    """
    
    def __init__(self, neo4j_uri, neo4j_auth, postgres_config, apis):
        self.graph_db = GraphDatabase.driver(neo4j_uri, auth=neo4j_auth)
        self.postgres_conn = psycopg2.connect(**postgres_config)
        self.apis = apis
    
    async def get_customer_360(self, customer_id: str) -> Dict:
        """
        Build complete customer view from multiple sources
        """
        # Step 1: Query graph for relationships
        graph_data = self._query_graph(customer_id)
        
        # Step 2: Fetch details from source systems in parallel
        async with aiohttp.ClientSession() as session:
            tasks = [
                self._fetch_customer_details(customer_id),
                self._fetch_orders(graph_data['order_ids']),
                self._fetch_products(graph_data['product_ids']),
                self._fetch_crm_data(customer_id, session),
            ]
            
            results = await asyncio.gather(*tasks)
        
        # Step 3: Combine everything
        return {
            'customer': results[0],
            'orders': results[1],
            'products': results[2],
            'crm_data': results[3],
            'relationships': graph_data['relationships'],
            'segment': graph_data['segment'],
            'policies': graph_data['policies']
        }
    
    def _query_graph(self, customer_id: str) -> Dict:
        """
        Query graph for IDs and relationships only
        """
        with self.graph_db.session() as session:
            result = session.run("""
                MATCH (c:Customer {customer_id: $id})
                
                // Get order IDs
                OPTIONAL MATCH (c)-[:PLACES]->(o:Order)
                
                // Get product IDs from orders
                OPTIONAL MATCH (o)-[:CONTAINS]->(p:Product)
                
                // Get segment
                OPTIONAL MATCH (c)-[:BELONGS_TO]->(seg:Segment)
                
                // Get policies
                OPTIONAL MATCH (c)-[:GOVERNED_BY]->(policy:Policy)
                
                RETURN 
                    collect(DISTINCT o.order_id) AS order_ids,
                    collect(DISTINCT p.product_id) AS product_ids,
                    seg.name AS segment,
                    collect(DISTINCT policy.name) AS policies,
                    {
                        total_orders: count(DISTINCT o),
                        total_products: count(DISTINCT p),
                        avg_order_frequency: 'monthly'
                    } AS relationships
            """, id=customer_id)
            
            return dict(result.single())
    
    async def _fetch_customer_details(self, customer_id: str) -> Dict:
        """
        Fetch complete customer record from PostgreSQL
        """
        with self.postgres_conn.cursor() as cursor:
            cursor.execute("""
                SELECT customer_id, name, email, phone, address, 
                       tier, created_at, lifetime_value
                FROM customers
                WHERE customer_id = %s
            """, (customer_id,))
            
            row = cursor.fetchone()
            
            return {
                'customer_id': row[0],
                'name': row[1],
                'email': row[2],
                'phone': row[3],
                'address': row[4],
                'tier': row[5],
                'created_at': row[6].isoformat(),
                'lifetime_value': float(row[7])
            }
    
    async def _fetch_crm_data(self, customer_id: str, session: aiohttp.ClientSession) -> Dict:
        """
        Fetch CRM data from Salesforce API
        """
        url = f"{self.apis['salesforce']}/customers/{customer_id}"
        async with session.get(url) as response:
            return await response.json()
    
    # ... more fetch methods

# Usage
async def main():
    query_engine = FederatedGraphQuery(
        neo4j_uri="bolt://localhost:7687",
        neo4j_auth=("neo4j", "password"),
        postgres_config={'host': 'localhost', 'database': 'customers'},
        apis={'salesforce': 'https://api.salesforce.com'}
    )
    
    customer_360 = await query_engine.get_customer_360('CUST-12345')
    print(customer_360)

asyncio.run(main())
```

### Pattern 2: The Graph-First Pattern 🎯

**Problem:** You need fast, complex queries and want graph as primary data store.

**Solution:** Replicate all necessary data into graph, keep it synchronized.

```mermaid
flowchart TD
    subgraph "Source Systems"
    S1[OLTP Database]
    S2[Data Warehouse]
    S3[External APIs]
    end
    
    subgraph "Sync Pipeline"
    CDC[Change Data Capture<br/>Debezium]
    ETL[ETL Pipeline<br/>Airflow]
    STREAM[Event Stream<br/>Kafka]
    end
    
    S1 -->|Real-time| CDC
    S2 -->|Batch| ETL
    S3 -->|Polling| STREAM
    
    CDC & ETL & STREAM --> ENRICH[Enrichment Layer]
    
    ENRICH --> KG[(Knowledge Graph<br/>Complete Data + Relationships)]
    
    KG --> APP1[Fast Queries]
    KG --> APP2[AI/ML Features]
    KG --> APP3[Real-time Analytics]
    
    style KG fill:#90EE90
```

**Implementation:**

```python
# graph_first_sync.py - Real-time sync to graph database

from kafka import KafkaConsumer
from neo4j import GraphDatabase
import json
import logging

class GraphSyncService:
    """
    Real-time synchronization from Kafka to Neo4j
    """
    
    def __init__(self, kafka_config, neo4j_config):
        self.consumer = KafkaConsumer(
            bootstrap_servers=kafka_config['servers'],
            value_deserializer=lambda m: json.loads(m.decode('utf-8')),
            group_id='graph-sync-service'
        )
        
        self.graph_db = GraphDatabase.driver(
            neo4j_config['uri'],
            auth=(neo4j_config['user'], neo4j_config['password'])
        )
        
        self.logger = logging.getLogger(__name__)
        
        # Subscribe to topics
        self.consumer.subscribe([
            'customer.changes',
            'order.changes',
            'product.changes'
        ])
    
    def process_messages(self):
        """
        Consume Kafka messages and update graph
        """
        self.logger.info("🚀 Starting graph sync service...")
        
        for message in self.consumer:
            try:
                event = message.value
                topic = message.topic
                
                if topic == 'customer.changes':
                    self._handle_customer_event(event)
                elif topic == 'order.changes':
                    self._handle_order_event(event)
                elif topic == 'product.changes':
                    self._handle_product_event(event)
                
                self.logger.info(f"✅ Processed {topic}: {event['operation']}")
                
            except Exception as e:
                self.logger.error(f"❌ Failed to process message: {str(e)}")
    
    def _handle_customer_event(self, event):
        """
        Handle customer create/update/delete events
        """
        operation = event['operation']  # INSERT, UPDATE, DELETE
        data = event['data']
        
        with self.graph_db.session() as session:
            if operation == 'INSERT' or operation == 'UPDATE':
                session.run("""
                    MERGE (c:Customer {customer_id: $customer_id})
                    SET c.name = $name,
                        c.email = $email,
                        c.phone = $phone,
                        c.tier = $tier,
                        c.lifetime_value = $lifetime_value,
                        c.updated_at = datetime()
                """, **data)
                
            elif operation == 'DELETE':
                # Soft delete or hard delete based on policy
                session.run("""
                    MATCH (c:Customer {customer_id: $customer_id})
                    SET c.deleted = true, c.deleted_at = datetime()
                """, customer_id=data['customer_id'])
    
    def _handle_order_event(self, event):
        """
        Handle order events - creates order and relationships
        """
        operation = event['operation']
        data = event['data']
        
        with self.graph_db.session() as session:
            if operation == 'INSERT':
                # Create order and link to customer
                session.run("""
                    MATCH (c:Customer {customer_id: $customer_id})
                    
                    CREATE (o:Order {
                        order_id: $order_id,
                        order_date: datetime($order_date),
                        total: $total,
                        status: $status
                    })
                    
                    CREATE (c)-[:PLACES {timestamp: datetime()}]->(o)
                    
                    // Link products
                    UNWIND $items AS item
                    MATCH (p:Product {product_id: item.product_id})
                    CREATE (o)-[:CONTAINS {
                        quantity: item.quantity,
                        unit_price: item.unit_price
                    }]->(p)
                """, **data)
            
            elif operation == 'UPDATE':
                session.run("""
                    MATCH (o:Order {order_id: $order_id})
                    SET o.status = $status,
                        o.updated_at = datetime()
                """, **data)

# Usage
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    
    sync_service = GraphSyncService(
        kafka_config={'servers': ['localhost:9092']},
        neo4j_config={
            'uri': 'bolt://localhost:7687',
            'user': 'neo4j',
            'password': 'password'
        }
    )
    
    sync_service.process_messages()
```

### Pattern 3: The Hybrid Pattern ⚖️

**Best of both worlds:** Keep lightweight nodes in graph, cache frequently accessed data, federate for details.

```mermaid
graph TD
    subgraph "Application Layer"
    APP[Application]
    end
    
    subgraph "Cache Layer"
    REDIS[Redis Cache<br/>Hot Data<br/>TTL: 1 hour]
    end
    
    subgraph "Graph Layer"
    KG[Knowledge Graph<br/>Relationships + Metadata<br/>Cached attributes]
    end
    
    subgraph "Source Systems"
    DB1[(Primary Database)]
    DB2[(Data Warehouse)]
    end
    
    APP -->|1. Query| REDIS
    REDIS -->|Cache Miss| KG
    KG -->|2. Traverse relationships| KG
    KG -->|3. Fetch cached attrs| KG
    KG -->|4. Federate for details| DB1
    KG -->|4. Federate for details| DB2
    DB1 & DB2 -->|5. Update cache| REDIS
    REDIS -->|6. Return| APP
    
    style KG fill:#90EE90
    style REDIS fill:#FFE4B5
```

---

## Best Practices

### Data Modeling Best Practices 📐

```mermaid
mindmap
  root((Graph Modeling<br/>Best Practices))
    Node Design
      Use business IDs
      Keep properties simple
      Label for type
      Index lookups
    Relationship Design
      Verb-based names
      Direction matters
      Properties on edges
      Avoid deep traversals
    Performance
      Denormalize hot paths
      Pre-compute metrics
      Index everything queried
      Limit result sets
    Governance
      Track lineage
      Embed policies
      Audit changes
      Version schema
```

### 1. Node Naming & Design ✅

```cypher
// ❌ BAD: Generic labels, unclear purpose
CREATE (n:Entity {id: 123, type: 'customer', data: '{...}'})

// ✅ GOOD: Specific labels, clear properties
CREATE (c:Customer {
    customer_id: 'CUST-12345',  // Business ID
    email: 'john@example.com',
    tier: 'Gold',
    created_at: datetime(),
    // Don't store JSON blobs - flatten properties!
})

// ✅ GREAT: Multiple labels for faceted classification
CREATE (c:Customer:Person:GoldTier:EUResident {
    customer_id: 'CUST-12345',
    email: 'john@example.com',
    tier: 'Gold',
    region: 'EU',
    created_at: datetime()
})

// Now you can query:
// MATCH (c:GoldTier:EUResident) - super fast!
```

### 2. Relationship Design ✅

```cypher
// ❌ BAD: Vague relationship names
CREATE (c:Customer)-[:RELATED_TO]->(o:Order)

// ✅ GOOD: Verb-based, semantic names
CREATE (c:Customer)-[:PLACES {
    timestamp: datetime(),
    channel: 'web',
    device: 'mobile'
}]->(o:Order)

// ❌ BAD: Bidirectional when not needed
CREATE (c)-[:PLACES]->(o)
CREATE (o)-[:PLACED_BY]->(c)  // Redundant!

// ✅ GOOD: Single direction, traverse both ways
CREATE (c)-[:PLACES]->(o)
// Query both directions:
// (c)-[:PLACES]->(o)  forward
// (c)<-[:PLACES]-(o)  backward
```

### 3. Performance Optimization ⚡

```cypher
// ❌ BAD: Cartesian product (queries all combinations)
MATCH (c:Customer), (p:Product)
WHERE c.tier = 'Gold' AND p.price > 100
RETURN c, p

// ✅ GOOD: Start with smallest set
MATCH (c:Customer {tier: 'Gold'})
MATCH (c)-[:PLACES]->(:Order)-[:CONTAINS]->(p:Product)
WHERE p.price > 100
RETURN c, p

// ✅ GREAT: Use profiling to optimize
PROFILE
MATCH (c:Customer {tier: 'Gold'})
MATCH (c)-[:PLACES]->(:Order)-[:CONTAINS]->(p:Product)
WHERE p.price > 100
RETURN c, p
// Look for "db hits" and optimize high-cost operations
```

### 4. Batch Operations 📦

```cypher
// ❌ BAD: Creating nodes one by one
CREATE (c:Customer {customer_id: 'CUST-001', name: 'Alice'})
CREATE (c:Customer {customer_id: 'CUST-002', name: 'Bob'})
// ... 10,000 more times

// ✅ GOOD: Batch with UNWIND
UNWIND $customers AS customer
CREATE (c:Customer {
    customer_id: customer.customer_id,
    name: customer.name,
    email: customer.email
})

// ✅ GREAT: Use LOAD CSV for very large datasets
LOAD CSV WITH HEADERS FROM 'file:///customers.csv' AS row
CREATE (c:Customer {
    customer_id: row.customer_id,
    name: row.name,
    email: row.email
})
```

### 5. Schema Evolution 🔄

```cypher
// Add new property to existing nodes
MATCH (c:Customer)
WHERE c.lifetime_value IS NULL
SET c.lifetime_value = 0.0

// Add new label to subset
MATCH (c:Customer)
WHERE c.lifetime_value > 1000
SET c:HighValueCustomer

// Migrate relationship types
MATCH (c:Customer)-[old:BOUGHT]->(p:Product)
CREATE (c)-[new:PURCHASED {
    date: old.date,
    price: old.price
}]->(p)
DELETE old

// Always test migrations on a copy first!
```

---

## Common Pitfalls

### Pitfall 1: Treating Graphs Like Relational DBs 😱

```cypher
// ❌ DON'T DO THIS: Storing lists/arrays as separate rows
CREATE (o:Order {order_id: 'ORD-001'})
CREATE (i1:OrderItem {line: 1, product: 'Laptop', quantity: 1})
CREATE (i2:OrderItem {line: 2, product: 'Mouse', quantity: 2})
CREATE (o)-[:HAS_ITEM]->(i1)
CREATE (o)-[:HAS_ITEM]->(i2)

// ✅ DO THIS: Use proper graph structure
CREATE (o:Order {order_id: 'ORD-001'})
CREATE (p1:Product {name: 'Laptop'})
CREATE (p2:Product {name: 'Mouse'})
CREATE (o)-[:CONTAINS {quantity: 1, line: 1}]->(p1)
CREATE (o)-[:CONTAINS {quantity: 2, line: 2}]->(p2)
```

### Pitfall 2: Over-connecting Everything 🕸️

```cypher
// ❌ BAD: Creating unnecessary relationships
CREATE (c:Customer)-[:LIVES_IN]->(city:City)
CREATE (city)-[:IN_STATE]->(state:State)
CREATE (state)-[:IN_COUNTRY]->(country:Country)
CREATE (country)-[:IN_CONTINENT]->(continent:Continent)
// This is overkill for most queries!

// ✅ GOOD: Create relationships you actually query
CREATE (c:Customer {
    customer_id: 'CUST-001',
    city: 'San Francisco',
    state: 'CA',
    country: 'USA'
})
// Add geographic hierarchy only if you traverse it frequently
```

### Pitfall 3: Ignoring Indexes 🐌

```cypher
// ❌ BAD: No indexes
MATCH (c:Customer {email: 'john@example.com'})
RETURN c
// This will scan EVERY customer node!

// ✅ GOOD: Create indexes for lookups
CREATE INDEX customer_email IF NOT EXISTS
FOR (c:Customer) ON (c.email)

// Now this is fast:
MATCH (c:Customer {email: 'john@example.com'})
RETURN c
```

### Pitfall 4: Storing Large BLOBs 💾

```cypher
// ❌ DON'T: Store files/images in graph
CREATE (p:Product {
    product_id: 'PROD-001',
    name: 'Laptop',
    image: 'data:image/png;base64,iVBORw0KGgoAAAANS...'  // 2MB of data!
})

// ✅ DO: Store references, keep BLOBs external
CREATE (p:Product {
    product_id: 'PROD-001',
    name: 'Laptop',
    image_url: 's3://products/PROD-001/image.png'
})
```

---

## The Future

### What's Next for Knowledge Graphs? 🔮

```mermaid
timeline
    title Knowledge Graph Evolution
    
    2026-2027 : 🤖 LLM Integration<br/>Every LLM has a knowledge graph<br/>RAG becomes standard
    
    2027-2028 : ⚡ Real-Time Everything<br/>Sub-millisecond graph updates<br/>Streaming graph analytics
    
    2028-2029 : 🧠 Autonomous Graphs<br/>Self-organizing ontologies<br/>AI-driven schema evolution
    
    2029-2030 : 🌐 Federated Graphs<br/>Cross-organization graphs<br/>Privacy-preserving queries
    
    2030+ : 🚀 Quantum Graphs<br/>Quantum graph algorithms<br/>Exponentially faster traversals
```

### Emerging Trends 🌟

**1. Vector-Native Graphs**
```cypher
// Future: Native vector similarity in graph databases
MATCH (p:Product)
WHERE vector.similarity(p.embedding, $query_vector) > 0.8
RETURN p
ORDER BY vector.similarity(p.embedding, $query_vector) DESC
```

**2. Temporal Graphs**
```cypher
// Future: Time-traveling queries
MATCH (c:Customer {customer_id: 'CUST-001'})<AS OF '2025-01-01'>
RETURN c.tier  // What was their tier in the past?

// Track all changes
MATCH (c:Customer {customer_id: 'CUST-001'})
RETURN c.tier<HISTORY>  // All historical values
```

**3. Graph Neural Networks**
```python
# Future: GNN models trained directly on graph structure
from torch_geometric import GNN

# Train node classification on your knowledge graph
model = GNN(node_features=128, hidden_dim=64, output_dim=10)
predictions = model.predict(knowledge_graph)
```

**4. Natural Language to Cypher**
```python
# Future: AI translates English to graph queries
query_ai = GraphQueryAI(knowledge_graph)

result = query_ai.ask(
    "Show me customers who might churn in the next 30 days"
)
# AI generates:
# MATCH (c:Customer)
# WHERE NOT (c)-[:PLACES]->(:Order)
#   AND c.last_order_date < datetime() - duration({days: 180})
# RETURN c
```

---

## Phase 5: Advanced Querying & Real-World Patterns

### 5.1 Complex Query Patterns

**Pattern: Multi-hop Recommendations**

_"Show products similar to what customers like me bought"_

```cypher
MATCH (me:Customer {customer_id: $my_id})-[:PURCHASED]->(p1:Product)
MATCH (p1)-[:SIMILAR_TO]->(p2:Product)
MATCH (similar_cust:Customer)-[:PURCHASED]->(p2)
WHERE similar_cust <> me AND NOT (me)-[:PURCHASED]->(p2)
WITH p2, count(DISTINCT similar_cust) as recommendation_count
RETURN p2.name, p2.price, recommendation_count
ORDER BY recommendation_count DESC
LIMIT 10
```

**Pattern: Community Detection**

_"Find groups of related products"_

```cypher
MATCH (p1:Product)-[:SIMILAR_TO]->(p2:Product)-[:SIMILAR_TO]->(p3:Product)
WHERE p1 <> p3
RETURN 
  collect(DISTINCT p1.name) as products,
  count(*) as connection_strength
```

**Pattern: Path Finding**

_"What's the relationship between two customers?"_

```cypher
MATCH path = shortestPath((c1:Customer {id: 'CUST-001'})-[*]-(c2:Customer {id: 'CUST-002'}))
WHERE length(path) < 5  // Limit depth
RETURN path, length(path) as hops
```

**Pattern: Temporal Analysis**

_"Track how customer preferences evolved"_

```cypher
MATCH (c:Customer {customer_id: $id})-[p:PURCHASED]->(prod:Product)
WITH prod, p
ORDER BY p.date DESC
RETURN 
  prod.category,
  count(*) as purchase_count,
  max(p.date) as last_purchase,
  avg(p.price_paid) as avg_spent
```

**Pattern: Influence & Virality**

_"Which products drive the most cross-purchases?"_

```cypher
MATCH (p1:Product)<-[:PURCHASED]-(c:Customer)-[:PURCHASED]->(p2:Product)
WHERE p1 <> p2
WITH p1, p2, count(DISTINCT c) as influence_count
WITH p1, collect({product: p2.name, count: influence_count}) as influences
RETURN p1.name, influences
ORDER BY size(influences) DESC
```

### 5.2 Production Query Optimization

**Index Strategies**

```cypher
// Create indexes before high-volume queries
CREATE INDEX customer_email_idx IF NOT EXISTS
FOR (c:Customer) ON (c.email);

CREATE INDEX product_price_idx IF NOT EXISTS
FOR (p:Product) ON (p.price);

// Full-text search for natural language
CREATE FULLTEXT INDEX product_full_text IF NOT EXISTS
FOR (p:Product) ON EACH [p.name, p.description];

// Vector search (Neo4j 5.x+)
CREATE VECTOR INDEX product_embeddings_idx IF NOT EXISTS
FOR (p:Product) ON (p.embedding)
OPTIONS {indexConfig: {`vector.similarity_function`: 'cosine'}}
```

**Query Execution Plans**

```cypher
// Analyze query performance
EXPLAIN MATCH (c:Customer)-[:PURCHASED]->(p:Product)
RETURN c.name, p.name
LIMIT 100;

// Get detailed metrics
PROFILE MATCH (c:Customer)-[:PURCHASED]->(p:Product)
RETURN c.name, p.name
LIMIT 100;

// Hints for query planner
MATCH (c:Customer)-[:PURCHASED]->(p:Product)
USING INDEX c:Customer(customer_id)
WHERE c.customer_id = $id
RETURN p;
```

**Common Performance Pitfalls & Solutions**

```cypher
# ❌ BAD: Cartesian products from unrelated matches
MATCH (c:Customer)
MATCH (p:Product)
WHERE ... (creates c.count × p.count combinations!)

# ✅ GOOD: Connect everything properly
MATCH (c:Customer)-[:PURCHASED]->(p:Product)
WHERE ...

# ❌ BAD: Multiple large OPTIONAL MATCH
MATCH (c:Customer)
OPTIONAL MATCH (c)-[:PURCHASED]->(p1)
OPTIONAL MATCH (c)-[:REVIEWED]->(r1)
OPTIONAL MATCH (c)-[:WATCHED]->(w1)
OPTIONAL MATCH (c)-[:FOLLOWED]->(f1)

# ✅ GOOD: Batch into subqueries
MATCH (c:Customer {id: $id})
CALL {
  MATCH (c)-[:PURCHASED]->(p) RETURN collect(p) as purchases
} IN TRANSACTIONS
CALL {
  MATCH (c)-[:REVIEWED]->(r) RETURN collect(r) as reviews
} IN TRANSACTIONS
RETURN c, purchases, reviews
```

### 5.3 Real-World Use Cases

**Use Case 1: Customer Churn Prevention**

```python
# churn_prediction.py - Predict who will leave

from neo4j import GraphDatabase
from datetime import datetime, timedelta

class ChurnPredictor:
    """Identify customers at risk of churning"""
    
    def __init__(self, driver):
        self.driver = driver
    
    def identify_churn_risk(self, days_inactive=90):
        """Find customers inactive for N days"""
        
        with self.driver.session() as session:
            query = """
            MATCH (c:Customer)-[p:PURCHASED]->(prod)
            WITH c, max(p.date) as last_purchase
            WHERE datetime(last_purchase) < datetime() - duration({days: $days})
            WITH c, last_purchase,
                 duration.between(datetime(last_purchase), datetime()).days as inactivity
            RETURN 
              c.customer_id,
              c.name,
              c.lifetime_value,
              last_purchase,
              inactivity,
              CASE
                WHEN inactivity > 180 THEN 'HIGH_RISK'
                WHEN inactivity > 90 THEN 'MEDIUM_RISK'
                ELSE 'LOW_RISK'
              END as churn_risk
            ORDER BY inactivity DESC
            LIMIT 100
            """
            
            results = session.run(query, days=days_inactive)
            return list(results)
    
    def send_retention_offers(self, at_risk_customers):
        """Recommend retention strategies"""
        
        strategies = []
        for customer in at_risk_customers:
            risk_level = customer['churn_risk']
            ltv = customer['lifetime_value']
            
            if risk_level == 'HIGH_RISK' and ltv > 1000:
                strategies.append({
                    'customer_id': customer['customer_id'],
                    'action': 'Personal outreach + 20% discount',
                    'budget': ltv * 0.2
                })
            elif risk_level == 'HIGH_RISK':
                strategies.append({
                    'customer_id': customer['customer_id'],
                    'action': 'Email campaign + 10% discount',
                    'budget': 50
                })
            elif risk_level == 'MEDIUM_RISK':
                strategies.append({
                    'customer_id': customer['customer_id'],
                    'action': 'Recommend personalized products',
                    'budget': 0
                })
        
        return strategies
```

**Use Case 2: Fraud Detection**

```cypher
# Find suspicious patterns (high-value purchases to new addresses)
MATCH (c:Customer)-[:LIVES_AT]->(addr1:Address)
MATCH (c)-[:PURCHASED {price_paid: $high_amount}]->(p:Product)
MATCH (ship_addr:Address {id: $shipping_address})
WHERE addr1 <> ship_addr AND NOT (c)-[:LIVES_AT]->(ship_addr)
WITH c, addr1, ship_addr, p
MATCH (other:Customer)-[:LIVES_AT]->(ship_addr)
WHERE other <> c
RETURN {
  primary_customer: c.name,
  primary_address: addr1.city,
  shipping_to: ship_addr.city,
  amount: p.price,
  similar_customer: other.name,
  risk_score: 0.8
} as fraud_indicator
```

**Use Case 3: Knowledge Discovery**

```cypher
# Find unexpected connections (serendipitous discovery)
# "I didn't know {product A} goes with {product B}"

MATCH (p1:Product {category: $category})<-[:PURCHASED]-(c:Customer)-[:PURCHASED]->(p2:Product)
WHERE p1.category <> p2.category  # Cross-category purchase
WITH p1, p2, count(DISTINCT c) as co_purchase_count
WHERE co_purchase_count > 10  # Statistically significant
RETURN {
  product_a: p1.name,
  category_a: p1.category,
  product_b: p2.name,
  category_b: p2.category,
  co_purchase_frequency: co_purchase_count,
  combination_unexpectedness_score: 0.95
} as discovery
ORDER BY co_purchase_count DESC
LIMIT 20
```

### 5.4 Testing Your Knowledge Graph

```python
# test_kg.py - Production test suite

import pytest
from neo4j import GraphDatabase

class TestKnowledgeGraph:
    """Test suite for graph data quality"""
    
    @pytest.fixture
    def driver(self):
        driver = GraphDatabase.driver("bolt://localhost:7687")
        yield driver
        driver.close()
    
    def test_referential_integrity(self, driver):
        """Verify all relationships point to existing nodes"""
        
        with driver.session() as session:
            orphan_rels = session.run("""
            MATCH (a)-[r]->(b)
            WHERE b IS NULL
            RETURN count(r) as orphan_count
            """).single()
            
            assert orphan_rels['orphan_count'] == 0
    
    def test_cardinality_constraints(self, driver):
        """Verify cardinality rules (1:1, 1:N, M:N)"""
        
        with driver.session() as session:
            # Each customer should have exactly 1 LIVES_IN relationship
            result = session.run("""
            MATCH (c:Customer)-[r:LIVES_IN]->(loc)
            WITH c, count(r) as living_count
            WHERE living_count > 1
            RETURN count(c) as customers_with_multiple_homes
            """).single()
            
            assert result['customers_with_multiple_homes'] == 0
    
    def test_data_freshness(self, driver):
        """Verify data is up-to-date"""
        
        from datetime import datetime, timedelta
        
        with driver.session() as session:
            result = session.run("""
            MATCH (n)
            WHERE n.last_updated < datetime() - duration({days: 30})
            RETURN count(n) as stale_nodes
            """).single()
            
            # Alert if > 10% of data is stale
            total = session.run(
                "MATCH (n) RETURN count(n) as total"
            ).single()['total']
            
            stale_ratio = result['stale_nodes'] / total
            assert stale_ratio < 0.1, f"{stale_ratio*100:.1f}% of data is stale"
    
    def test_query_performance(self, driver):
        """Verify critical queries meet SLA"""
        
        import time
        
        with driver.session() as session:
            start = time.time()
            
            session.run("""
            MATCH (c:Customer)-[:PURCHASED]->(p:Product)
            RETURN count(*) as purchase_count
            """)
            
            elapsed = time.time() - start
            assert elapsed < 0.5, f"Query took {elapsed}s, SLA is <500ms"
```

---

## Summary

### Key Takeaways 🎯

```mermaid
mindmap
  root((Semantic<br/>Knowledge Graphs))
    What
      ERDs for AI
      Semantic relationships
      Context-rich connections
    Why
      AI understanding
      Complex queries
      Real-time insights
      Governance integration
    How
      Neo4j + Cypher
      ETL pipelines
      Semantic enrichment
      Federated queries
    Where
      LinkedIn: Jobs
      Google: Search
      Amazon: Recommendations
      Healthcare: Treatments
```

### The Journey 🗺️

```mermaid
flowchart LR
    A[Traditional<br/>Database] -->|Add| B[Relationships]
    B -->|Add| C[Semantics]
    C -->|Add| D[Inference]
    D -->|Add| E[AI/ML]
    E -->|Result| F[Intelligent<br/>Data Fabric]
    
    style A fill:#ffe1e1
    style F fill:#90EE90
```

### Remember ⭐

1. **Start Small** - Begin with core entities, expand gradually
2. **Model for Queries** - Design graph around your most common questions
3. **Think Relationships** - The connections are more valuable than the nodes
4. **Embrace Iteration** - Ontologies evolve, don't aim for perfection
5. **Measure Impact** - Track query performance and business metrics

### The Bottom Line 💰

```
Traditional ERD:
├─ Works: For OLTP applications
├─ Fails: For AI/ML, complex analytics, semantic search
└─ Future: Legacy systems only

Semantic Knowledge Graph:
├─ Works: For AI, analytics, complex queries, real-time insights
├─ Scales: To billions of nodes and edges
└─ Future: The new logical data model
```

**The semantic knowledge graph is not just a new database technology - it's a fundamentally different way of thinking about data. It's the difference between storing facts and capturing meaning. And in the age of AI, meaning is everything.** 🚀

---

## Additional Resources

### Learn More 📚

- **Neo4j Graph Academy**: Free courses on graph databases
- **GraphAcademy.neo4j.com**: Interactive tutorials
- **"Graph Databases" by Ian Robinson**: The definitive book
- **Knowledge Graph Conference**: Annual event for practitioners

### Tools & Libraries 🛠️

```python
# Popular Python libraries
pip install neo4j              # Official Neo4j driver
pip install py2neo             # Alternative Neo4j driver
pip install networkx           # Graph algorithms
pip install torch-geometric    # Graph neural networks
pip install rdflib             # RDF/SPARQL support
```

### Community 👥

- **Neo4j Community Forum**: community.neo4j.com
- **r/GraphDatabase**: Reddit community
- **Graph Database LinkedIn Group**: 50K+ members
- **Stack Overflow**: [neo4j] tag

---

**Now go build something amazing! 🚀**

*Remember: Every great knowledge graph starts with a single node and a single relationship. The key is to start and iterate.*

The book positions **semantic knowledge graphs** as the logical backbone of Data Fabric and Data Mesh.
They connect data assets, business terms, lineage, policies, and AI artifacts into a **queryable semantic layer** .

## Translation (for a data modeler)

Your ERD evolves into a **semantic graph**:

* Tables → concepts
* Foreign keys → semantic relationships
* Constraints → policies and meaning

This is the **new logical data model for AI**.

## Examples

**ERD**

```
Customer --< Order >-- Product
```

**Semantic graph**

```
Customer
  ├─ places → Order
  ├─ governed_by → GDPR_Policy
  └─ related_to → MarketingSegment
```

LLMs reason on the second, not the first.

## Key Takeaway

**The semantic graph is the ERD that AI can understand.**
