# Domain 1.x — Practical Knowledge Graph Implementation Guide

> **Purpose:** Bridges the gap between architectural theory (files 06–09) and a running production system.  
> **Audience:** Data Architects, AI Architects, Senior Engineers  
> **Pre-requisite:** Familiarity with files 06, 07, 08, 09 in this series

---

## Implementation Flow Overview

```
STEP 1: Infrastructure & Environment
         ↓
STEP 2: Project Structure & Dependencies
         ↓
STEP 3: Schema Bootstrap
         ↓
STEP 4: Sample Data & Ingestion Pipeline
         ↓
STEP 5: Security Implementation
         ↓
STEP 6: API / Consumption Layer
         ↓
STEP 7: Testing
         ↓
STEP 8: Monitoring & Observability
         ↓
STEP 9: Scaling & Production Hardening
         ↓
STEP 10: Exercises & Validation Checkpoints
```

---

## STEP 1 — Infrastructure & Environment Setup

### Why First
Nothing in any other step works without a running database. This is the foundation.

### 1.1 Docker Compose (Neo4j + Dependencies)

Create `docker-compose.yml` at the project root:

```yaml
version: "3.8"

services:
  neo4j:
    image: neo4j:5.15-enterprise
    container_name: kg_neo4j
    ports:
      - "7474:7474"   # HTTP Browser
      - "7687:7687"   # Bolt protocol
    environment:
      NEO4J_AUTH: neo4j/yourpassword
      NEO4J_PLUGINS: '["apoc", "graph-data-science"]'
      NEO4J_dbms_security_procedures_unrestricted: "apoc.*,gds.*"
      NEO4J_dbms_memory_heap_initial__size: "512m"
      NEO4J_dbms_memory_heap_max__size: "2G"
      NEO4J_dbms_memory_pagecache_size: "1G"
      NEO4J_ACCEPT_LICENSE_AGREEMENT: "yes"
    volumes:
      - neo4j_data:/data
      - neo4j_logs:/logs
      - neo4j_import:/var/lib/neo4j/import
      - neo4j_plugins:/plugins
    healthcheck:
      test: ["CMD", "cypher-shell", "-u", "neo4j", "-p", "yourpassword", "RETURN 1"]
      interval: 10s
      timeout: 5s
      retries: 10

  airflow:
    image: apache/airflow:2.8.0
    container_name: kg_airflow
    depends_on:
      neo4j:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      AIRFLOW__CORE__EXECUTOR: LocalExecutor
      AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: sqlite:////opt/airflow/airflow.db
      NEO4J_URI: bolt://neo4j:7687
      NEO4J_USER: neo4j
      NEO4J_PASSWORD: yourpassword
    volumes:
      - ./dags:/opt/airflow/dags
      - ./data:/opt/airflow/data

volumes:
  neo4j_data:
  neo4j_logs:
  neo4j_import:
  neo4j_plugins:
```

**Start the stack:**

```bash
docker compose up -d
# Verify Neo4j is healthy
docker compose ps
# Open Neo4j Browser
open http://localhost:7474
```

### 1.2 Environment Variables

Create `.env` at the project root (never commit this file):

```dotenv
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=yourpassword
NEO4J_DATABASE=neo4j

OPENAI_API_KEY=sk-...
EMBEDDING_MODEL=text-embedding-3-small

LOG_LEVEL=INFO
ENVIRONMENT=development
```

Create `.env.example` (safe to commit):

```dotenv
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=changeme
NEO4J_DATABASE=neo4j

OPENAI_API_KEY=
EMBEDDING_MODEL=text-embedding-3-small

LOG_LEVEL=INFO
ENVIRONMENT=development
```

### 1.3 Plugin Verification

After Neo4j starts, confirm APOC and GDS are loaded:

```cypher
-- Verify APOC
CALL apoc.help("apoc") YIELD name RETURN name LIMIT 5;

-- Verify GDS
CALL gds.version() YIELD version RETURN version;
```

---

## STEP 2 — Project Structure & Dependencies

### 2.1 Recommended Folder Layout

```
knowledge-graph/
├── docker-compose.yml
├── .env
├── .env.example
├── requirements.txt
├── pyproject.toml
│
├── ontology/
│   ├── ontology.yaml          # Entity + relationship schema definitions
│   ├── ontology.py            # Python dataclasses mirroring the YAML
│   └── owl/
│       └── domain.ttl         # OWL ontology in Turtle format
│
├── schema/
│   ├── schema_v1.cypher       # Constraints + indexes (idempotent)
│   └── migrations/
│       └── v2_add_temporal.cypher
│
├── data/
│   ├── seed/
│   │   ├── customers.csv
│   │   ├── products.csv
│   │   └── orders.json
│   └── raw/                   # Incoming data before ETL
│
├── ingest/
│   ├── loaders/
│   │   ├── csv_loader.py
│   │   └── json_loader.py
│   ├── entity_resolution.py
│   ├── semantic_enrichment.py
│   └── pipeline.py
│
├── dags/
│   └── kg_ingestion_dag.py    # Airflow DAG
│
├── api/
│   ├── main.py                # FastAPI app entry point
│   ├── routes/
│   │   ├── entities.py
│   │   ├── relationships.py
│   │   └── search.py
│   ├── auth.py
│   └── schemas.py             # Pydantic request/response models
│
├── queries/
│   ├── traversal.cypher
│   ├── recommendations.cypher
│   └── analytics.cypher
│
├── analytics/
│   ├── pagerank.py
│   ├── community_detection.py
│   └── path_analysis.py
│
└── tests/
    ├── conftest.py
    ├── unit/
    │   ├── test_ontology_validation.py
    │   └── test_entity_resolution.py
    └── integration/
        ├── test_schema_bootstrap.py
        └── test_ingestion_pipeline.py
```

### 2.2 `requirements.txt`

```txt
# Graph Database
neo4j==5.15.0

# Semantic Web / Ontology
rdflib==6.3.2
owlready2==0.46
SPARQLWrapper==2.0.0

# Embeddings & ML
sentence-transformers==2.6.1
scikit-learn==1.4.2
numpy==1.26.4

# Graph Analytics
networkx==3.2.1
python-louvain==0.16

# Geospatial
geopy==2.4.1
shapely==2.0.3

# API Layer
fastapi==0.110.0
uvicorn==0.27.1
pydantic==2.6.1
python-jose[cryptography]==3.3.0   # JWT auth

# Ingestion / ETL
apache-airflow==2.8.0
pandas==2.2.1
pyarrow==15.0.0

# LLM Integration
openai==1.14.0
langchain==0.1.12
langchain-neo4j==0.1.0

# Configuration & Utilities
python-dotenv==1.0.1
pyyaml==6.0.1
loguru==0.7.2

# Testing
pytest==8.1.0
pytest-asyncio==0.23.5
testcontainers[neo4j]==4.4.0
httpx==0.27.0                     # FastAPI test client
```

### 2.3 `pyproject.toml` (minimal)

```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.backends.legacy:build"

[project]
name = "knowledge-graph"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = []

[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"

[tool.ruff]
line-length = 100
```

---

## STEP 3 — Schema Bootstrap

### Why Separate From Code
Schema changes must be versioned, idempotent, and run before any data load. Running them twice must not fail.

### 3.1 `schema/schema_v1.cypher` — Constraints & Indexes

```cypher
// ============================================================
// KNOWLEDGE GRAPH — Schema v1.0
// Run command: cypher-shell -u neo4j -p <pw> < schema/schema_v1.cypher
// All statements are idempotent (CREATE IF NOT EXISTS)
// ============================================================

// --- UNIQUE CONSTRAINTS ---
CREATE CONSTRAINT customer_id_unique IF NOT EXISTS
  FOR (c:Customer) REQUIRE c.customerId IS UNIQUE;

CREATE CONSTRAINT product_sku_unique IF NOT EXISTS
  FOR (p:Product) REQUIRE p.sku IS UNIQUE;

CREATE CONSTRAINT order_id_unique IF NOT EXISTS
  FOR (o:Order) REQUIRE o.orderId IS UNIQUE;

CREATE CONSTRAINT category_slug_unique IF NOT EXISTS
  FOR (cat:Category) REQUIRE cat.slug IS UNIQUE;

CREATE CONSTRAINT brand_name_unique IF NOT EXISTS
  FOR (b:Brand) REQUIRE b.name IS UNIQUE;

// --- EXISTENCE CONSTRAINTS (Enterprise) ---
CREATE CONSTRAINT customer_name_exists IF NOT EXISTS
  FOR (c:Customer) REQUIRE c.name IS NOT NULL;

CREATE CONSTRAINT product_name_exists IF NOT EXISTS
  FOR (p:Product) REQUIRE p.name IS NOT NULL;

// --- PERFORMANCE INDEXES ---
CREATE INDEX customer_email_idx IF NOT EXISTS
  FOR (c:Customer) ON (c.email);

CREATE INDEX product_category_idx IF NOT EXISTS
  FOR (p:Product) ON (p.categorySlug);

CREATE INDEX order_status_idx IF NOT EXISTS
  FOR (o:Order) ON (o.status);

CREATE INDEX order_date_idx IF NOT EXISTS
  FOR (o:Order) ON (o.createdAt);

// --- FULL-TEXT SEARCH INDEXES ---
CREATE FULLTEXT INDEX product_search IF NOT EXISTS
  FOR (p:Product) ON EACH [p.name, p.description, p.tags];

CREATE FULLTEXT INDEX customer_search IF NOT EXISTS
  FOR (c:Customer) ON EACH [c.name, c.email];

// --- VECTOR INDEX (Neo4j 5.11+) ---
CREATE VECTOR INDEX product_embedding_idx IF NOT EXISTS
  FOR (p:Product) ON p.embedding
  OPTIONS { indexConfig: {
    `vector.dimensions`: 1536,
    `vector.similarity_function`: 'cosine'
  }};
```

### 3.2 Python Schema Runner

```python
# schema/run_schema.py
import os
from pathlib import Path
from neo4j import GraphDatabase
from dotenv import load_dotenv
from loguru import logger

load_dotenv()

def run_schema(version: str = "v1"):
    uri = os.getenv("NEO4J_URI")
    user = os.getenv("NEO4J_USER")
    password = os.getenv("NEO4J_PASSWORD")

    script_path = Path(__file__).parent / f"schema_{version}.cypher"
    statements = [
        s.strip() for s in script_path.read_text().split(";")
        if s.strip() and not s.strip().startswith("//")
    ]

    with GraphDatabase.driver(uri, auth=(user, password)) as driver:
        with driver.session() as session:
            for stmt in statements:
                try:
                    session.run(stmt)
                    logger.info(f"OK: {stmt[:60]}...")
                except Exception as e:
                    logger.error(f"FAILED: {stmt[:60]}... → {e}")
                    raise

    logger.success(f"Schema {version} applied successfully.")

if __name__ == "__main__":
    run_schema()
```

---

## STEP 4 — Sample Seed Data & Ingestion Pipeline

### 4.1 Seed Data Files

**`data/seed/customers.csv`**

```csv
customerId,name,email,tier,country,createdAt
C001,Alice Nguyen,alice@example.com,gold,US,2024-01-15
C002,Bob Patel,bob@example.com,silver,IN,2024-02-20
C003,Chen Wei,chen@example.com,platinum,SG,2024-03-10
```

**`data/seed/products.json`**

```json
[
  {"sku": "P001", "name": "GraphDB Pro License", "price": 499.00, "categorySlug": "software", "brand": "Neo4j"},
  {"sku": "P002", "name": "AI Data Architecture Book", "price": 59.99, "categorySlug": "books", "brand": "OReilly"},
  {"sku": "P003", "name": "Vector GPU Server", "price": 12999.00, "categorySlug": "hardware", "brand": "NVIDIA"}
]
```

### 4.2 CSV Loader Script

```python
# ingest/loaders/csv_loader.py
import os
import pandas as pd
from neo4j import GraphDatabase
from dotenv import load_dotenv
from loguru import logger

load_dotenv()


class CSVLoader:
    def __init__(self):
        self.driver = GraphDatabase.driver(
            os.getenv("NEO4J_URI"),
            auth=(os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD"))
        )

    def load_customers(self, filepath: str):
        df = pd.read_csv(filepath)
        records = df.to_dict("records")

        with self.driver.session() as session:
            result = session.execute_write(self._batch_create_customers, records)
        logger.info(f"Loaded {len(records)} customers.")

    @staticmethod
    def _batch_create_customers(tx, records: list[dict]):
        cypher = """
        UNWIND $records AS row
        MERGE (c:Customer {customerId: row.customerId})
        SET c.name       = row.name,
            c.email      = row.email,
            c.tier        = row.tier,
            c.country     = row.country,
            c.createdAt   = datetime(row.createdAt),
            c.updatedAt   = datetime()
        RETURN count(c) AS created
        """
        return tx.run(cypher, records=records).single()["created"]

    def close(self):
        self.driver.close()
```

### 4.3 Entity Resolution (Deduplication)

```python
# ingest/entity_resolution.py
"""
Resolve duplicate entities using fuzzy name matching.
Uses blocking on first 3 chars of name to reduce comparison space.
"""
from sentence_transformers import SentenceTransformer
import numpy as np
from loguru import logger

model = SentenceTransformer("all-MiniLM-L6-v2")
SIMILARITY_THRESHOLD = 0.92


def resolve_entities(candidates: list[dict], name_field: str = "name") -> list[tuple]:
    """
    Returns pairs (id_a, id_b) that are likely duplicates.
    candidates: list of dicts with 'id' and name_field keys.
    """
    names = [c[name_field] for c in candidates]
    embeddings = model.encode(names, normalize_embeddings=True)

    duplicates = []
    for i in range(len(candidates)):
        for j in range(i + 1, len(candidates)):
            score = float(np.dot(embeddings[i], embeddings[j]))
            if score >= SIMILARITY_THRESHOLD:
                duplicates.append((candidates[i]["id"], candidates[j]["id"], round(score, 4)))
                logger.warning(
                    f"Duplicate candidate: {candidates[i][name_field]!r} ↔ "
                    f"{candidates[j][name_field]!r} (score={score:.4f})"
                )
    return duplicates
```

### 4.4 Airflow DAG

```python
# dags/kg_ingestion_dag.py
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator

default_args = {
    "owner": "data-team",
    "retries": 2,
    "retry_delay": timedelta(minutes=5),
    "email_on_failure": True,
    "email": ["dataops@example.com"],
}

with DAG(
    dag_id="kg_ingestion_pipeline",
    default_args=default_args,
    description="Load and enrich the knowledge graph from source data",
    schedule_interval="@daily",
    start_date=datetime(2025, 1, 1),
    catchup=False,
    tags=["knowledge-graph", "ingestion"],
) as dag:

    run_schema = BashOperator(
        task_id="run_schema_bootstrap",
        bash_command="python /opt/airflow/dags/../schema/run_schema.py",
    )

    def load_customers_task():
        from ingest.loaders.csv_loader import CSVLoader
        loader = CSVLoader()
        loader.load_customers("/opt/airflow/data/seed/customers.csv")
        loader.close()

    def load_products_task():
        from ingest.loaders.json_loader import JSONLoader
        loader = JSONLoader()
        loader.load_products("/opt/airflow/data/seed/products.json")
        loader.close()

    def run_entity_resolution_task():
        import os
        from neo4j import GraphDatabase
        from ingest.entity_resolution import resolve_entities
        from dotenv import load_dotenv
        load_dotenv()

        driver = GraphDatabase.driver(
            os.getenv("NEO4J_URI"),
            auth=(os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD"))
        )
        with driver.session() as session:
            customers = session.run(
                "MATCH (c:Customer) RETURN c.customerId AS id, c.name AS name"
            ).data()
        duplicates = resolve_entities(customers)
        # TODO: merge or flag duplicate nodes
        driver.close()

    t_customers  = PythonOperator(task_id="load_customers",  python_callable=load_customers_task)
    t_products   = PythonOperator(task_id="load_products",   python_callable=load_products_task)
    t_resolution = PythonOperator(task_id="entity_resolution", python_callable=run_entity_resolution_task)

    run_schema >> [t_customers, t_products] >> t_resolution
```

---

## STEP 5 — Security Implementation

### 5.1 Neo4j Role-Based Access Control

Create scoped database users in Neo4j:

```cypher
// Run as neo4j admin user
// Create roles
CREATE ROLE graph_reader IF NOT EXISTS;
CREATE ROLE graph_writer IF NOT EXISTS;
CREATE ROLE graph_admin  IF NOT EXISTS;

// Grant permissions
GRANT TRAVERSE ON GRAPH neo4j ELEMENTS * TO graph_reader;
GRANT READ {*}  ON GRAPH neo4j ELEMENTS * TO graph_reader;

GRANT WRITE     ON GRAPH neo4j ELEMENTS * TO graph_writer;
GRANT TRAVERSE  ON GRAPH neo4j ELEMENTS * TO graph_writer;
GRANT READ {*}  ON GRAPH neo4j ELEMENTS * TO graph_writer;

GRANT ROLE graph_reader TO graph_writer;
GRANT ALL ON DATABASE neo4j TO graph_admin;

// Create application users
CREATE USER api_readonly  SET PASSWORD 'readonly_pw_here'  SET PASSWORD CHANGE NOT REQUIRED;
CREATE USER api_readwrite SET PASSWORD 'readwrite_pw_here' SET PASSWORD CHANGE NOT REQUIRED;

GRANT ROLE graph_reader TO api_readonly;
GRANT ROLE graph_writer TO api_readwrite;
```

### 5.2 JWT Authentication in the API Layer

```python
# api/auth.py
import os
from datetime import datetime, timedelta, timezone
from jose import JWTError, jwt
from fastapi import HTTPException, Depends, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

SECRET_KEY   = os.getenv("JWT_SECRET_KEY", "change-me-in-production")
ALGORITHM    = "HS256"
TOKEN_EXPIRY = 60  # minutes

security = HTTPBearer()


def create_access_token(subject: str, role: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(minutes=TOKEN_EXPIRY)
    payload = {"sub": subject, "role": role, "exp": expire}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)) -> dict:
    try:
        payload = jwt.decode(credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        )


def require_role(required_role: str):
    def checker(token: dict = Depends(verify_token)):
        if token.get("role") != required_role:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Role '{required_role}' required."
            )
        return token
    return checker
```

### 5.3 Parameterized Cypher (Injection Prevention)

**Never** interpolate user input into Cypher strings. Always use parameters:

```python
# WRONG — SQL/Cypher injection risk
query = f"MATCH (c:Customer {{name: '{user_input}'}}) RETURN c"

# CORRECT — parameterized
query = "MATCH (c:Customer {name: $name}) RETURN c"
session.run(query, name=user_input)
```

---

## STEP 6 — API / Consumption Layer

### 6.1 FastAPI App Entry Point

```python
# api/main.py
from fastapi import FastAPI
from api.routes import entities, relationships, search
from dotenv import load_dotenv

load_dotenv()

app = FastAPI(
    title="Knowledge Graph API",
    description="REST interface for querying and managing the semantic knowledge graph",
    version="1.0.0",
)

app.include_router(entities.router,       prefix="/entities",       tags=["Entities"])
app.include_router(relationships.router,  prefix="/relationships",  tags=["Relationships"])
app.include_router(search.router,         prefix="/search",         tags=["Search"])


@app.get("/health")
def health_check():
    return {"status": "ok"}
```

### 6.2 Entity Routes Example

```python
# api/routes/entities.py
from fastapi import APIRouter, Depends, HTTPException
from api.auth import verify_token
from api.db import get_session
from api.schemas import CustomerResponse, CustomerCreate
from loguru import logger

router = APIRouter()


@router.get("/{entity_type}/{entity_id}", response_model=dict)
def get_entity(
    entity_type: str,
    entity_id: str,
    token: dict = Depends(verify_token),
    session=Depends(get_session),
):
    allowed_types = {"Customer", "Product", "Order", "Category", "Brand"}
    if entity_type not in allowed_types:
        raise HTTPException(status_code=400, detail=f"Unknown entity type: {entity_type}")

    result = session.run(
        f"MATCH (n:{entity_type}) WHERE n.{entity_type.lower()}Id = $id RETURN n",
        id=entity_id,
    ).single()

    if not result:
        raise HTTPException(status_code=404, detail="Entity not found")

    return dict(result["n"])


@router.get("/{entity_type}/{entity_id}/neighbors")
def get_neighbors(
    entity_type: str,
    entity_id: str,
    depth: int = 1,
    token: dict = Depends(verify_token),
    session=Depends(get_session),
):
    if depth > 3:
        raise HTTPException(status_code=400, detail="Max traversal depth is 3")

    result = session.run(
        f"""
        MATCH path = (start:{entity_type})-[*1..{depth}]-(neighbor)
        WHERE start.{entity_type.lower()}Id = $id
        RETURN
            labels(neighbor) AS type,
            properties(neighbor) AS props,
            [r IN relationships(path) | type(r)] AS relTypes
        LIMIT 50
        """,
        id=entity_id,
    ).data()

    return result
```

### 6.3 Semantic Search Route

```python
# api/routes/search.py
from fastapi import APIRouter, Depends, Query
from sentence_transformers import SentenceTransformer
from api.auth import verify_token
from api.db import get_session

router = APIRouter()
model = SentenceTransformer("all-MiniLM-L6-v2")


@router.get("/semantic")
def semantic_search(
    q: str = Query(..., min_length=3, max_length=500),
    top_k: int = Query(10, ge=1, le=50),
    token: dict = Depends(verify_token),
    session=Depends(get_session),
):
    embedding = model.encode(q, normalize_embeddings=True).tolist()

    results = session.run(
        """
        CALL db.index.vector.queryNodes('product_embedding_idx', $k, $embedding)
        YIELD node AS p, score
        RETURN p.sku AS sku, p.name AS name, p.price AS price, round(score, 4) AS score
        ORDER BY score DESC
        """,
        k=top_k,
        embedding=embedding,
    ).data()

    return {"query": q, "results": results}
```

### 6.4 LangChain Integration (LLM → Graph)

```python
# api/routes/llm_query.py
from fastapi import APIRouter, Depends
from langchain_community.graphs import Neo4jGraph
from langchain.chains import GraphCypherQAChain
from langchain_openai import ChatOpenAI
from api.auth import verify_token
import os

router = APIRouter()


@router.post("/ask")
def ask_graph(
    question: str,
    token: dict = Depends(verify_token),
):
    graph = Neo4jGraph(
        url=os.getenv("NEO4J_URI"),
        username=os.getenv("NEO4J_USER"),
        password=os.getenv("NEO4J_PASSWORD"),
    )

    llm = ChatOpenAI(model="gpt-4o", temperature=0)
    chain = GraphCypherQAChain.from_llm(llm, graph=graph, verbose=True)

    return {"answer": chain.invoke(question)["result"]}
```

---

## STEP 7 — Testing

### 7.1 `tests/conftest.py` — Shared Fixtures

```python
# tests/conftest.py
import pytest
from testcontainers.neo4j import Neo4jContainer
from neo4j import GraphDatabase


@pytest.fixture(scope="session")
def neo4j_container():
    """Spin up an ephemeral Neo4j instance for integration tests."""
    with Neo4jContainer("neo4j:5.15-community") as container:
        yield container


@pytest.fixture(scope="session")
def neo4j_driver(neo4j_container):
    driver = GraphDatabase.driver(
        neo4j_container.get_connection_url(),
        auth=("neo4j", neo4j_container.NEO4J_ADMIN_PASSWORD),
    )
    yield driver
    driver.close()


@pytest.fixture(scope="function")
def clean_db(neo4j_driver):
    """Wipe the database before each test."""
    with neo4j_driver.session() as session:
        session.run("MATCH (n) DETACH DELETE n")
    yield
```

### 7.2 Unit Test — Ontology Validation

```python
# tests/unit/test_ontology_validation.py
import pytest
from ontology.ontology import CustomerSchema, validate_node


def test_valid_customer_passes_validation():
    node = {"customerId": "C001", "name": "Alice", "email": "alice@example.com", "tier": "gold"}
    assert validate_node("Customer", node) is True


def test_missing_required_field_raises():
    node = {"customerId": "C002", "email": "bob@example.com"}  # missing 'name'
    with pytest.raises(ValueError, match="name"):
        validate_node("Customer", node)


def test_invalid_tier_value_raises():
    node = {"customerId": "C003", "name": "Chen", "email": "chen@example.com", "tier": "diamond"}
    with pytest.raises(ValueError, match="tier"):
        validate_node("Customer", node)
```

### 7.3 Integration Test — Schema Bootstrap

```python
# tests/integration/test_schema_bootstrap.py
import pytest
from schema.run_schema import run_schema


def test_schema_applies_without_error(neo4j_driver, clean_db):
    """Schema script must be idempotent — run twice without error."""
    run_schema(version="v1")
    run_schema(version="v1")  # second run must not fail


def test_unique_constraint_enforced(neo4j_driver, clean_db):
    run_schema(version="v1")
    with neo4j_driver.session() as session:
        session.run("CREATE (c:Customer {customerId: 'C001', name: 'Alice', email: 'a@b.com'})")
        with pytest.raises(Exception, match="already exists"):
            session.run("CREATE (c:Customer {customerId: 'C001', name: 'Duplicate', email: 'dup@b.com'})")
```

### 7.4 Integration Test — Ingestion Pipeline

```python
# tests/integration/test_ingestion_pipeline.py
import pytest
from ingest.loaders.csv_loader import CSVLoader


def test_customer_load_creates_nodes(neo4j_driver, clean_db, tmp_path):
    # Arrange: write a temp CSV
    csv_file = tmp_path / "customers.csv"
    csv_file.write_text(
        "customerId,name,email,tier,country,createdAt\n"
        "C001,Alice,alice@ex.com,gold,US,2024-01-01\n"
        "C002,Bob,bob@ex.com,silver,IN,2024-02-01\n"
    )

    # Act
    loader = CSVLoader()
    loader.load_customers(str(csv_file))
    loader.close()

    # Assert
    with neo4j_driver.session() as session:
        count = session.run("MATCH (c:Customer) RETURN count(c) AS n").single()["n"]
    assert count == 2


def test_customer_merge_is_idempotent(neo4j_driver, clean_db, tmp_path):
    csv_file = tmp_path / "customers.csv"
    csv_file.write_text(
        "customerId,name,email,tier,country,createdAt\n"
        "C001,Alice,alice@ex.com,gold,US,2024-01-01\n"
    )

    loader = CSVLoader()
    loader.load_customers(str(csv_file))
    loader.load_customers(str(csv_file))  # second load must not duplicate
    loader.close()

    with neo4j_driver.session() as session:
        count = session.run("MATCH (c:Customer) RETURN count(c) AS n").single()["n"]
    assert count == 1
```

---

## STEP 8 — Monitoring & Observability

### 8.1 Query Performance Profiling

Use `EXPLAIN` (estimated plan, no execution) and `PROFILE` (actual execution stats):

```cypher
-- Estimated query plan (no data touched)
EXPLAIN
MATCH (c:Customer {tier: 'gold'})-[:PLACED]->(o:Order)
WHERE o.createdAt > datetime('2024-01-01')
RETURN c.name, count(o) AS orders;

-- Actual execution with row counts and db hits
PROFILE
MATCH (c:Customer {tier: 'gold'})-[:PLACED]->(o:Order)
WHERE o.createdAt > datetime('2024-01-01')
RETURN c.name, count(o) AS orders;
```

Key metrics to watch in the PROFILE output:

| Metric | Target | Action if High |
|---|---|---|
| `db hits` | < 10,000 for typical queries | Add index on filter property |
| `rows` at NodeByLabelScan | Should be 0; use IndexSeek | Add index on label+property |
| `estimated rows` vs `actual rows` | Should be close | Update statistics: `CALL db.stats.collect()` |

### 8.2 Graph Health Metrics Script

```python
# analytics/graph_health.py
import os
from neo4j import GraphDatabase
from loguru import logger
from dotenv import load_dotenv

load_dotenv()


def run_health_check():
    driver = GraphDatabase.driver(
        os.getenv("NEO4J_URI"),
        auth=(os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD"))
    )

    checks = {
        "total_nodes":         "MATCH (n) RETURN count(n) AS value",
        "total_relationships": "MATCH ()-[r]->() RETURN count(r) AS value",
        "orphan_nodes":        "MATCH (n) WHERE NOT (n)--() RETURN count(n) AS value",
        "customers":           "MATCH (c:Customer) RETURN count(c) AS value",
        "products":            "MATCH (p:Product) RETURN count(p) AS value",
        "orders":              "MATCH (o:Order) RETURN count(o) AS value",
    }

    with driver.session() as session:
        for metric, query in checks.items():
            value = session.run(query).single()["value"]
            logger.info(f"{metric:30s}: {value:>10,}")

    driver.close()


if __name__ == "__main__":
    run_health_check()
```

### 8.3 Structured Logging

```python
# ingest/pipeline.py (logging pattern)
from loguru import logger
import sys

logger.remove()
logger.add(sys.stdout, format="{time:ISO8601} | {level:<8} | {name}:{line} | {message}")
logger.add(
    "logs/pipeline_{time:YYYY-MM-DD}.log",
    rotation="00:00",
    retention="30 days",
    level="WARNING",
    serialize=True,   # JSON format for log aggregation tools
)
```

---

## STEP 9 — Scaling & Production Hardening

### 9.1 Neo4j Causal Cluster (Minimal Setup)

```yaml
# docker-compose.cluster.yml (3-node cluster)
services:
  neo4j-core1:
    image: neo4j:5.15-enterprise
    environment:
      NEO4J_AUTH: neo4j/yourpassword
      NEO4J_ACCEPT_LICENSE_AGREEMENT: "yes"
      NEO4J_dbms_mode: CORE
      NEO4J_causal__clustering_minimum__core__cluster__size__at__formation: 3
      NEO4J_causal__clustering_initial__discovery__members: >
        neo4j-core1:5000,neo4j-core2:5000,neo4j-core3:5000
      NEO4J_PLUGINS: '["apoc","graph-data-science"]'
    ports: ["7474:7474", "7687:7687"]

  neo4j-core2:
    image: neo4j:5.15-enterprise
    environment:
      NEO4J_AUTH: neo4j/yourpassword
      NEO4J_ACCEPT_LICENSE_AGREEMENT: "yes"
      NEO4J_dbms_mode: CORE
      NEO4J_causal__clustering_minimum__core__cluster__size__at__formation: 3
      NEO4J_causal__clustering_initial__discovery__members: >
        neo4j-core1:5000,neo4j-core2:5000,neo4j-core3:5000

  neo4j-core3:
    image: neo4j:5.15-enterprise
    environment:
      NEO4J_AUTH: neo4j/yourpassword
      NEO4J_ACCEPT_LICENSE_AGREEMENT: "yes"
      NEO4J_dbms_mode: CORE
      NEO4J_causal__clustering_minimum__core__cluster__size__at__formation: 3
      NEO4J_causal__clustering_initial__discovery__members: >
        neo4j-core1:5000,neo4j-core2:5000,neo4j-core3:5000
```

### 9.2 Read Replica Routing

```python
# api/db.py — Route reads to replicas, writes to leader
import os
from neo4j import GraphDatabase

_driver = None

def get_driver():
    global _driver
    if _driver is None:
        _driver = GraphDatabase.driver(
            os.getenv("NEO4J_URI"),
            auth=(os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD")),
            max_connection_pool_size=50,
        )
    return _driver

def get_session(write: bool = False):
    driver = get_driver()
    access_mode = "WRITE" if write else "READ"
    return driver.session(default_access_mode=access_mode)
```

### 9.3 Backup Procedure

```bash
# Full database backup (offline-safe hot backup with enterprise)
docker exec kg_neo4j neo4j-admin database dump neo4j \
  --to-path=/backups/neo4j-$(date +%Y%m%d).dump

# Restore
docker exec kg_neo4j neo4j-admin database load neo4j \
  --from-path=/backups/neo4j-20260101.dump \
  --overwrite-destination=true
```

### 9.4 Query Guard (Timeouts & Memory Limits)

Add to `neo4j.conf`:

```properties
# Terminate queries running longer than 30 seconds
db.transaction.timeout=30s

# Heap memory limit per transaction
dbms.memory.transaction.global_max_size=512m

# Max connections
dbms.connector.bolt.thread_pool_max_size=400
```

---

## STEP 10 — Exercises & Validation Checkpoints

Use these to confirm each step was implemented correctly before moving to the next.

---

### Checkpoint 1 — Infrastructure

- [ ] `docker compose up -d` starts without errors
- [ ] Neo4j Browser accessible at `http://localhost:7474`
- [ ] APOC verified: `CALL apoc.help("apoc")` returns results
- [ ] GDS verified: `CALL gds.version()` returns a version number

---

### Checkpoint 2 — Schema

- [ ] `python schema/run_schema.py` completes with no errors
- [ ] Running it a second time still completes (idempotent)
- [ ] In Neo4j Browser: `:schema` shows all expected constraints and indexes
- [ ] Duplicate insert test: inserting two nodes with the same `customerId` raises a constraint violation

---

### Checkpoint 3 — Ingestion

- [ ] `customers.csv` loaded: `MATCH (c:Customer) RETURN count(c)` = 3
- [ ] `products.json` loaded: `MATCH (p:Product) RETURN count(p)` = 3
- [ ] MERGE idempotency: running the loader twice produces the same node count
- [ ] Entity resolution script runs without exception

---

### Checkpoint 4 — API

- [ ] `uvicorn api.main:app --reload` starts on port 8000
- [ ] `GET /health` returns `{"status": "ok"}`
- [ ] POST to `/auth/token` returns a valid JWT
- [ ] `GET /entities/Customer/C001` returns Alice's node data
- [ ] `GET /entities/Customer/C001` without a token returns `401`
- [ ] `GET /search/semantic?q=graph+database` returns ranked products

---

### Checkpoint 5 — Tests

- [ ] `pytest tests/unit/` — all unit tests pass
- [ ] `pytest tests/integration/` — all integration tests pass (uses testcontainers)
- [ ] `pytest --cov=.` — coverage report generated

---

### Lab Exercise A — Model a New Domain

> **Goal:** Practice graph modeling from scratch.

1. Choose a domain: **Hospital** (Patients, Doctors, Treatments, Medications, Departments)
2. Use Arrows.app (`https://arrows.app`) to visually model the graph
3. Export to Cypher and add constraints/indexes to `schema/schema_v2.cypher`
4. Write a loader that ingests 5 sample patients from a CSV
5. Write a Cypher query: *"Find all medications prescribed to patients over 60 who are treated by cardiologists"*

---

### Lab Exercise B — RAG Integration

> **Goal:** Wire the knowledge graph to an LLM.

1. Embed all `Product` node descriptions and store vectors in `p.embedding`
2. Attach a `Context` node to each `Product` with: `valid_from`, `tenant_id`, `required_role`
3. Write a query that retrieves products by vector similarity **and** enforces context gating (tenant + role)
4. Expose the query via the `/ask` LangChain endpoint
5. Test: ask *"What AI infrastructure products cost under $15,000?"* and verify the answer respects tenant isolation

---

### Lab Exercise C — Graph Analytics

> **Goal:** Apply GDS algorithms to the loaded graph.

1. Run PageRank on the full graph: `CALL gds.pageRank.stream('my-graph')` — which nodes are most influential?
2. Detect communities with Louvain: `CALL gds.louvain.stream('my-graph')` — how many communities form?
3. Find the shortest path between `C001` and `P003` via relationships
4. Visualize the community structure in Neo4j Bloom

---

## Quick Reference Card

| Task | Command / File |
|---|---|
| Start infrastructure | `docker compose up -d` |
| Run schema bootstrap | `python schema/run_schema.py` |
| Load seed data | `python ingest/pipeline.py --seed` |
| Start API server | `uvicorn api.main:app --reload --port 8000` |
| Run all tests | `pytest tests/` |
| Graph health check | `python analytics/graph_health.py` |
| Open Neo4j Browser | `http://localhost:7474` |
| Open Airflow UI | `http://localhost:8080` |
| Backup database | See Step 9.3 |
| Profile a slow query | Prefix with `PROFILE` in Neo4j Browser |

---

## Related Files in This Series

| File | Focus |
|---|---|
| [06-Domain-1.1-semantic-knowledge-graphs.md](06-Domain-1.1-semantic-knowledge-graphs.md) | Ontology design, ERD evolution, semantic enrichment |
| [07-Domain-1.1-STUDY_GUIDE_CONTEXT_GRAPHS.md](07-Domain-1.1-STUDY_GUIDE_CONTEXT_GRAPHS.md) | Context Graphs, RAG access control, temporal/authority/trust |
| [08-Domain-1.2-graph-modeling-requirements.md](08-Domain-1.2-graph-modeling-requirements.md) | Node/relationship design, anti-patterns, YAML ontology |
| [09-Domain-1.3-advanced-semantic-architecture.md](09-Domain-1.3-advanced-semantic-architecture.md) | OWL, SPARQL, geospatial, graph analytics algorithms |
| **10-Domain-1.x (this file)** | **End-to-end runnable implementation flow** |
