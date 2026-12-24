# Data Engineering & AI Systems Roadmap

This roadmap defines two connected learning tracks:

- **Core track — Data Engineering:** the primary foundation and career path.
- **Specialization track — AI Engineering:** a staged extension for building practical AI-powered applications and data systems.

The tracks are intentionally not studied at full intensity in parallel. The Data Engineering foundations come first; AI topics are introduced when their prerequisites are in place.

# Part I — Core Data Engineering Track

## Stage 01 — Computer and database foundations

**Goal:** Understand how computers, operating systems, data, databases, and relational database systems fit together.

- Computer fundamentals: CPU, memory, storage, files, processes.
- Operating-system and command-line basics.
- Data versus information; structured and unstructured data.
- Database concepts and database management systems (DBMS).
- Relational model: tables, rows, columns, schemas, keys.
- RDBMS concepts and SQL Server architecture at an introductory level.
- SQL Server installation concepts, SSMS, databases, and basic navigation.
- Primary keys, foreign keys, and referential integrity.

**Exit evidence:** Explain the role of a DBMS and relational model, inspect a database in SSMS, and identify tables, keys, and relationships.

## Stage 02 — SQL: beginner to advanced

**Goal:** Retrieve, modify, and reason about relational data confidently.

### Core SQL
- Data types and NULL.
- DDL, DML, and the purpose of common SQL statements.
- CREATE, ALTER, DROP.
- INSERT, UPDATE, DELETE.
- SELECT, aliases, expressions.
- WHERE, comparison and logical operators.
- IN, BETWEEN, LIKE, IS NULL.
- ORDER BY, DISTINCT, TOP.

### Querying and aggregation
- String, numeric, and date functions.
- Type conversion and CASE.
- Aggregate functions.
- GROUP BY and HAVING.
- JOIN: INNER, LEFT, RIGHT, FULL, CROSS, and self joins.
- Set operators: UNION, UNION ALL, INTERSECT, EXCEPT.
- Subqueries and correlated subqueries.
- Common Table Expressions (CTEs) and recursive CTEs.
- Window functions: OVER, PARTITION BY, ORDER BY, ranking, offsets, and frames.

### SQL Server programming and reliability
- Views.
- Stored procedures and parameters.
- Variables and control-of-flow basics.
- Transactions and ACID concepts.
- TRY/CATCH and error handling.
- Temporary tables and table variables.
- Dynamic SQL concepts and safe parameterization.

**Exit evidence:** Solve multi-table analytical problems, write readable queries, explain query results, and build a small SQL-based solution.

## Stage 03 — Database design and normalization

**Goal:** Design relational databases that preserve data integrity and are maintainable.

- Requirements and entity identification.
- Entities, attributes, relationships, and cardinality.
- ER diagrams.
- Candidate, primary, alternate, and foreign keys.
- Constraints and referential integrity.
- Functional dependencies.
- First, Second, and Third Normal Forms (1NF, 2NF, 3NF).
- BCNF and denormalization concepts.
- OLTP versus OLAP design considerations.

**Exit evidence:** Design and implement a relational schema from requirements; justify keys, constraints, and normalization choices.

## Stage 04 — SQL performance and database operations

**Goal:** Diagnose and improve query and database performance using evidence.

- Index fundamentals.
- Clustered and nonclustered indexes.
- Composite and covering indexes; included columns.
- Index trade-offs and write overhead.
- Execution plans: operators, scans, seeks, joins.
- Statistics and cardinality estimation concepts.
- SARGability and query-writing practices.
- Query optimization and performance tuning workflow.
- Transactions, locking, blocking, and deadlocks.
- Backup, restore, and recovery fundamentals.
- Database maintenance and security basics.

**Exit evidence:** Compare execution plans and measured query behavior before and after a justified change.

## Stage 05 — Python for data work

**Goal:** Use Python to automate data tasks and work with databases and files.

- Python environment, interpreter, scripts, and notebooks.
- Variables, primitive types, operators, and conversions.
- Conditions, loops, and functions.
- Lists, tuples, dictionaries, and sets.
- Comprehensions and basic iteration patterns.
- Modules, packages, and virtual environments.
- Exceptions and logging fundamentals.
- File handling.
- CSV, JSON, and working with paths.
- Object-oriented programming essentials.
- Practical data handling with pandas and NumPy as needed.
- Connecting Python to SQL Server.
- Parameterized queries and safe database interaction.
- Testing and code organization basics.

**Exit evidence:** Build a Python program that reads files, validates/transforms records, and safely loads data into SQL Server.

## Stage 06 — Data Engineering foundations

**Goal:** Understand the lifecycle and operational requirements of data pipelines.

- Data Engineering roles and system architecture.
- Data sources and ingestion patterns.
- ETL versus ELT.
- Extraction, transformation, and loading.
- Batch versus streaming processing.
- Full loads and incremental loads.
- Idempotency and rerun safety.
- Data validation and quality checks.
- Schema changes and data contracts.
- Logging, monitoring, retries, and failure handling.
- Reliability, maintainability, and documentation.

**Exit evidence:** Implement a small repeatable pipeline with validation, logging, and safe reruns.

## Stage 07 — Data warehousing and data modeling

**Goal:** Build analytical data structures for reporting and downstream use.

- Data warehouse, data lake, and lakehouse concepts.
- OLTP and OLAP workloads.
- Analytical requirements and dimensional modeling.
- Fact and dimension tables.
- Grain, measures, and dimensions.
- Star and snowflake schemas.
- Surrogate and natural keys.
- Slowly Changing Dimensions (SCD), including Types 1 and 2.
- Staging, integration, and presentation layers.
- Data marts and semantic/reporting layers.

**Exit evidence:** Design and populate a dimensional model from operational source data and validate its analytical outputs.

## Stage 08 — Engineering tools and distributed processing

**Goal:** Use common tools to version, package, orchestrate, and scale data workflows.

- Git and GitHub: commits, branches, merges, pull requests, ignore rules.
- Linux shell and command-line navigation.
- Environment variables and configuration management.
- Docker fundamentals and containers.
- Workflow orchestration concepts.
- Apache Airflow: DAGs, tasks, dependencies, scheduling, retries.
- Apache Spark fundamentals.
- Distributed processing, partitions, shuffles, and execution concepts.
- Testing, deployment, and pipeline observability.

**Exit evidence:** Version and run a documented multi-step data workflow; orchestrate it and explain its execution behavior.

## Stage 09 — Cloud data platforms

**Goal:** Understand and implement cloud-based data storage and processing patterns.

- Cloud computing fundamentals: compute, storage, networking, identity.
- Cloud security and cost awareness.
- Azure storage and data lake concepts.
- Azure Data Factory and pipeline orchestration.
- Microsoft Fabric concepts and data workloads.
- Cloud data architecture and service integration.
- Monitoring, permissions, and cost controls.

**Exit evidence:** Design and document a small cloud-oriented data architecture and implement a practical workflow when suitable access is available.

## Stage 10 — End-to-end projects and job readiness

**Goal:** Demonstrate practical engineering ability through complete, well-documented projects.

- Source-to-target requirements and architecture.
- Data ingestion and transformation.
- SQL Server warehouse and dimensional model.
- Python pipeline components.
- Orchestration and operational checks.
- Data quality tests and failure scenarios.
- Power BI or another reporting layer.
- Architecture diagrams and setup instructions.
- Reproducible sample data and safe configuration.
- GitHub portfolio curation.
- Technical CV and LinkedIn project descriptions.
- Junior Data Engineer interview preparation.

**Exit evidence:** Deliver at least one reproducible end-to-end project, explain its architecture and trade-offs, and demonstrate the ability to troubleshoot it.

# Part II — AI Engineering Specialization

**Purpose:** Extend data engineering skills into the design and operation of AI-powered applications, especially applications grounded in reliable business data.

This is an applied engineering track, not a commitment to become an AI researcher or train foundation models from scratch. It begins after Python fundamentals and the initial data engineering foundation are established. Some modules can be studied alongside later core stages when prerequisites are met.

## AI-01 — AI, machine-learning, and responsible-use foundations

- AI, machine learning, deep learning, and generative AI: distinctions and use cases.
- Training, inference, models, tokens, context windows, and APIs.
- Practical statistics and probability needed to interpret model behavior.
- Data quality, bias, privacy, and responsible AI fundamentals.
- Choosing between deterministic software, an existing model API, and custom ML.

**Exit evidence:** Explain the main AI approaches and select a reasonable approach for a defined problem.

## AI-02 — Practical machine-learning fundamentals

- Supervised and unsupervised learning.
- Regression, classification, clustering, and anomaly detection.
- Train, validation, and test datasets.
- Feature preparation and leakage.
- Baseline models and common evaluation metrics.
- Introductory scikit-learn workflows.
- Overfitting, underfitting, and generalization.

**Exit evidence:** Train and evaluate a small model on a suitable dataset and explain its limitations.

## AI-03 — LLM application development

- Calling model APIs from Python.
- Prompt structure and instruction design.
- Structured outputs and schema validation.
- Tool/function calling concepts.
- Context-window limits, token use, latency, and cost.
- Managing keys and secrets safely.
- Deterministic application logic around probabilistic model outputs.

**Exit evidence:** Build a small Python application that calls a model API, validates its output, and handles errors safely.

## AI-04 — Embeddings, retrieval, and vector search

- Text preprocessing and chunking strategies.
- Embeddings and semantic similarity.
- Vector search and metadata filtering.
- Vector indexes and vector database concepts.
- Hybrid retrieval and keyword search.
- Updating and governing searchable knowledge sources.

**Exit evidence:** Build a small retrieval workflow and evaluate whether it retrieves relevant source material.

## AI-05 — Retrieval-Augmented Generation (RAG)

- RAG architecture and data flow.
- Document ingestion, parsing, chunking, embedding, and indexing.
- Retrieval, reranking, context construction, and generation.
- Grounded responses, citations, and refusal behavior.
- Retrieval and answer-quality evaluation.
- Access control, data isolation, prompt injection, and sensitive-data risks.

**Exit evidence:** Build and evaluate a RAG application over a controlled knowledge source; document failure cases and safeguards.

## AI-06 — AI agents and tool integration

- Agents versus fixed workflows.
- Tool use and function calling.
- State, memory, planning, and orchestration concepts.
- Human approval and bounded autonomy.
- Multi-step workflow reliability and failure handling.
- Security boundaries and least-privilege tool access.

**Exit evidence:** Build a constrained agent or tool-using workflow with explicit permissions, observable steps, and safe failure behavior.

## AI-07 — Deployment, monitoring, and LLMOps

- Packaging and deploying AI-backed applications.
- Versioning prompts, models, datasets, and application code.
- Evaluation datasets and regression testing.
- Monitoring quality, latency, cost, and errors.
- Tracing and observability.
- Security, privacy, rate limits, and operational controls.
- CI/CD and rollback considerations for AI applications.

**Exit evidence:** Deploy a small AI application and demonstrate repeatable evaluation and basic monitoring.

## Optional advanced branch — Deep learning and custom model development

This branch is pursued only when a target role or project requires it.

- Linear algebra, calculus, and probability in greater depth.
- Neural networks and backpropagation.
- PyTorch fundamentals.
- Training and fine-tuning concepts.
- Transformer architecture and deeper NLP.
- GPU use and experiment tracking.

It is not a mandatory prerequisite for building API-based LLM applications or practical RAG systems.

# Part III — Integrated portfolio direction

The strongest portfolio projects should connect both tracks rather than present disconnected demos.

Possible progression:

1. **Data platform project:** ingest, validate, transform, and warehouse business data.
2. **Analytics project:** expose trustworthy warehouse outputs through Power BI.
3. **AI knowledge assistant:** build a RAG application over approved project documentation or business data.
4. **Production-minded extension:** add evaluation, access controls, logging, cost monitoring, and deployment documentation.

The AI project must use data the learner is authorized to access. Never publish private records, credentials, or confidential business information.

# Completion policy

A topic is not marked **Completed** merely because its material was read. Completion requires:

1. A clear explanation in the learner's own words.
2. A practical exercise or implementation.
3. A review of mistakes, limitations, and edge cases.
4. Evidence saved in this repository when appropriate.

The core Data Engineering sequence remains the priority. AI specialization work is introduced at the appropriate prerequisite gates and must not repeatedly interrupt the core learning sequence.
