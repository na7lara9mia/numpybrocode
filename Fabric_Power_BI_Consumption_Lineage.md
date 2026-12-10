# Microsoft Fabric and Power BI consumption data lineage

This design follows a Bronze → Silver → Gold architecture. It traces capacity consumption to semantic model operations, then identifies the reports, users and DAX queries involved where telemetry supports that link.

**Keep measured CU seconds separate from estimated attribution.** Report views, query executions and capacity consumption windows have different grains. A report view can generate many queries, and one operation can contribute to several consumption windows.

## 1. End-to-end consumption data lineage

```mermaid
flowchart TD
    subgraph S["01 · Data sources"]
        A["Fabric capacity operation events"]
        B["Workspace Monitoring"]
        C["Power BI Activity Events"]
        D["Performance Analyzer"]
    end
    subgraph I["02 · Ingestion"]
        E["Real-Time Hub → Eventstream"]
        F["Eventhouse → KQL"]
        G["REST API → Python notebook"]
        H["Manual JSON export"]
    end
    subgraph BR["03 · Bronze Lakehouse"]
        BA["raw_capacity_operations"]
        BB["raw_semantic_model_logs"]
        BC["raw_activity_events"]
        BD["raw_visual_performance"]
    end
    subgraph SI["04 · Silver Lakehouse"]
        SA["CU and throttling by window"]
        SB["DAX, CPU and memory by request"]
        SC["Users and report views"]
        SD["Visual rendering and timing"]
    end
    subgraph GO["05 · Gold Warehouse"]
        GA["ft_capacity_consumption"]
        GB["ft_query_execution"]
        GC["ft_report_usage"]
        GD["ft_visual_performance"]
        GE["Shared dimensions"]
    end
    A --> E --> BA --> SA --> GA
    B --> F --> BB --> SB --> GB
    C --> G --> BC --> SC --> GC
    D --> H --> BD --> SD --> GD
    GA & GB & GC & GD & GE --> M["Power BI monitoring semantic model"]
    M --> R["Consumption dashboard"]
    classDef bronze fill:#92400e,color:#fff
    classDef silver fill:#475569,color:#fff
    classDef gold fill:#facc15,color:#172033
    classDef report fill:#047857,color:#fff
    class BA,BB,BC,BD bronze
    class SA,SB,SC,SD silver
    class GA,GB,GC,GD,GE gold
    class M,R report
```

Automate the first three paths. Use Performance Analyzer for controlled visual benchmarks. A separate metadata scan supplies shared dimensions and report-to-model lineage.

## 2. Data sources and ingestion strategy

These frequencies are suggested starting points.

| Source | Extraction | Frequency | Information collected |
|---|---|---|---|
| Fabric capacity operation events | Eventstream | Streaming | CU, duration, throttling, operation, item |
| Workspace Monitoring | KQL via notebook | Every 5 minutes | DAX, CPU, memory, execution details |
| Power BI Activity Events | REST API | Every 30 minutes | Users, report views, report IDs |
| Power BI metadata scanner | REST API | Daily | Workspaces, reports, semantic models, lineage |
| Performance Analyzer | JSON ingestion | During testing | Visual names, DAX, rendering duration |

### A. Capacity consumption

In **Real-Time Hub → Fabric events → Fabric capacity operation events**, create an Eventstream for the capacity. Configuration requires capacity administrator access. Keep the event consumer in the same region as the source.

Preserve these fields when available.

```text
capacityId
capacitySku
workspaceId
workspaceName
itemId
operationId
operationName
capacityUnitMs
operationStartTime
windowStartTime
utilizationType
status
```

Convert CU milliseconds to CU seconds for each window.

```sql
capacityUnitMs / 1000.0 AS cu_seconds
```

Keep the operation start time and smoothed window start time separate. Use the former to investigate execution and the latter to explain capacity utilization.

Microsoft Learn · [Create the eventstream](https://learn.microsoft.com/en-us/fabric/real-time-hub/create-streams-fabric-capacity-operation-events) · [Explore capacity operation events](https://learn.microsoft.com/en-us/fabric/real-time-hub/explore-fabric-capacity-operation-events)

### B. Semantic model execution

In the workspace hosting the semantic model, enable Workspace Monitoring and turn on data collection. Query the Eventhouse table `SemanticModelLogs`. Collection begins when enabled and does not backfill earlier events.

```text
Timestamp
CapacityId
WorkspaceId
ItemId
ItemName
OperationId
OperationName
CorrelationId
ExecutingUser
ApplicationName
ApplicationContext
CpuTimeMs
DurationMs
EventText
```

| Event | Purpose |
|---|---|
| QueryBegin | Query start |
| QueryEnd | DAX query and execution duration |
| ExecutionMetrics | CPU, memory and engine statistics |
| CommandBegin | Command start |
| CommandEnd | Refresh and processing commands |
| DirectQueryEnd | DirectQuery execution analysis |
| Error | Execution failures |

In semantic model logs, `OperationId` is the XMLA request identifier. Keep the raw application context and extract the report ID when present.

Microsoft Learn · [Configure monitoring](https://learn.microsoft.com/en-us/fabric/fundamentals/enable-workspace-monitoring) · [Semantic model log schema](https://learn.microsoft.com/en-us/fabric/enterprise/powerbi/semantic-model-operations)

### C. Report usage

Use the Power BI Admin REST API and filter for `ViewReport`. Access requires a Fabric administrator or an appropriately configured service principal. Query one UTC day at a time, follow continuation tokens and deduplicate by event ID.

```http
GET https://api.powerbi.com/v1.0/myorg/admin/activityevents
```

Retain these fields when populated.

```text
Id
CreationTime
Activity
UserId
WorkspaceId
ReportId
ReportName
DatasetId
ActivityId
RequestId
ConsumptionMethod
```

Microsoft Learn · [Get Activity Events](https://learn.microsoft.com/en-us/rest/api/power-bi/admin/get-activity-events) · [Metadata scanning](https://learn.microsoft.com/en-us/fabric/governance/metadata-scanning-overview)

### D. Visual benchmarks

In Power BI Online, select **Edit → View → Performance Analyzer → Start recording**. Refresh visuals, reproduce the interaction and export the JSON. Store the capture with its report version, test scenario and UTC timestamp. Treat each recording as a benchmark sample.

Microsoft Learn · [Performance Analyzer](https://learn.microsoft.com/en-us/power-bi/create-reports/performance-analyzer)

## 3. How consumption data correlates

```mermaid
flowchart TD
    A["User opens a report"] --> B["Activity Events"]
    B --> M["Report usage fact"]
    A --> C["Report page loads"]
    C --> D["Headcount"] & E["Structure matrix"] & F["Employment rate"]
    D & E & F --> G["Semantic model engine"]
    G --> H["QueryEnd · DAX and duration"]
    G --> I["ExecutionMetrics · CPU and memory"]
    G --> J["Capacity operation events · CU"]
    H & I --> K["Query execution fact"]
    J --> L["Capacity consumption fact"]
    K -. "Validate operation mapping" .-> L
    M & K & L --> N["Monitoring semantic model"]
```

| Source A | Source B | Candidate key | Reliability |
|---|---|---|---|
| QueryEnd | ExecutionMetrics | ItemId + OperationId | High after checking cardinality |
| Semantic model logs | Model metadata | ItemId = DatasetId | High |
| Activity Events | Report metadata | ReportId | High |
| Activity Events | Model metadata | DatasetId | High when populated |
| QueryEnd | Report metadata | ReportId from ApplicationContext | Conditional |
| Capacity events | Semantic model logs | ItemId + OperationId | Requires validation |
| Activity Events | Individual DAX queries | Request context, user and timestamp | Conditional |
| Performance Analyzer | Model logs | Query fingerprint and execution context | Approximate |

Validate operation identifiers against known executions before assigning CU to reports. A timestamp or user match alone cannot prove which report generated a query.

## 4. Gold dimensional model

Use shared dimensions to filter the facts. The diagram shows the core relationships. Map missing report identifiers to an unknown dimension member so unattributed queries remain visible.

```mermaid
erDiagram
    DIM_CAPACITY ||--o{ FT_CAPACITY_CONSUMPTION : hosts
    DIM_WORKSPACE ||--o{ FT_CAPACITY_CONSUMPTION : contains
    DIM_SEMANTIC_MODEL ||--o{ FT_CAPACITY_CONSUMPTION : consumes
    DIM_DATE ||--o{ FT_CAPACITY_CONSUMPTION : dates
    DIM_SEMANTIC_MODEL ||--o{ FT_QUERY_EXECUTION : executes
    DIM_REPORT ||--o{ FT_QUERY_EXECUTION : generates
    DIM_USER ||--o{ FT_QUERY_EXECUTION : requests
    DIM_QUERY ||--o{ FT_QUERY_EXECUTION : identifies
    DIM_DATE ||--o{ FT_QUERY_EXECUTION : dates
    DIM_REPORT ||--o{ FT_REPORT_USAGE : receives
    DIM_USER ||--o{ FT_REPORT_USAGE : views
    DIM_DATE ||--o{ FT_REPORT_USAGE : dates
    DIM_REPORT ||--o{ FT_VISUAL_PERFORMANCE : contains
    DIM_VISUAL ||--o{ FT_VISUAL_PERFORMANCE : renders
    DIM_DATE ||--o{ FT_VISUAL_PERFORMANCE : dates
```

### Fact tables

| Fact table | Grain | Measures |
|---|---|---|
| ft_capacity_consumption | Operation × consumption window | CU seconds, throttling delay |
| ft_query_execution | Individual query execution | CPU, duration, memory, result rows |
| ft_report_usage | Individual report activity | View count |
| ft_visual_performance | Visual × benchmark execution | DAX, display and other duration |
| ft_refresh_execution | Semantic model refresh execution | CPU, memory, duration, status |

### Dimensions

| Dimension | Main attributes |
|---|---|
| dim_capacity | Capacity ID, name, SKU |
| dim_workspace | Workspace ID, name, environment |
| dim_semantic_model | Dataset ID, name, storage mode |
| dim_report | Report ID, name, workspace |
| dim_visual | Visual ID, title, type, page |
| dim_user | User ID, principal name, user type |
| dim_query | Query hash, DAX text, normalized DAX |
| dim_date | Calendar attributes |
| dim_time | Hour, minute, 30-second interval |
| dim_operation | Operation name, utilization type |

## 5. Handling CU attribution

```mermaid
flowchart TD
    A["ft_capacity_consumption"] --> C["Validate identifiers and cardinality"]
    B["ft_query_execution"] --> C
    C --> D{"Unique validated match?"}
    D -- Yes --> E["Exact attribution"]
    D -- No --> F{"Enough evidence for an estimate?"}
    F -- Yes --> G["Estimated attribution"]
    F -- No --> H["Unattributed consumption"]
    E & G & H --> I["ft_consumption_attribution"]
    style E fill:#15803d,color:#fff
    style G fill:#b45309,color:#fff
    style H fill:#b91c1c,color:#fff
```

Example Fabric Warehouse table for storing allocation results.

```sql
CREATE TABLE monitoring.ft_consumption_attribution
(
    capacity_operation_id    VARCHAR(100),
    query_operation_id       VARCHAR(100),
    semantic_model_sk        BIGINT,
    report_sk                BIGINT,
    user_sk                  BIGINT,
    query_sk                 BIGINT,
    visual_sk                BIGINT,
    date_sk                  INT,
    window_start_time        DATETIME2(6),
    attributed_cu_seconds    DECIMAL(28,6),
    attribution_weight       DECIMAL(18,10),
    attribution_method       VARCHAR(50),
    attribution_status       VARCHAR(30),
    ingestion_timestamp      DATETIME2(6)
)
```

For every source operation and window, ensure weights sum to 1, including any unattributed share. Reconcile allocated CU seconds to the original measured total. Keep the measured and allocated totals in separate measures to avoid counting consumption twice.

## 6. Monitoring dashboard

The following drill-down uses the RH environment as an example. Show report and user detail only where supported by the captured evidence.

```mermaid
flowchart TD
    A["F64 capacity · Total CU"] --> B["Workspace · RH Production"]
    B --> C["Semantic model · RH Gold"]
    C --> D["Interactive consumption"] & E["Background consumption"]
    D --> F["Report"] --> H["User"] --> I["DAX query"] --> K["CPU, memory and duration"]
    F -.-> J["Visual benchmark"]
    E --> G["Refresh execution"] --> L["Processing details"]
    classDef main fill:#0f766e,color:#fff
    classDef interactive fill:#1d4ed8,color:#fff
    classDef background fill:#9333ea,color:#fff
    class A,B,C main
    class D,F,H,I,J,K interactive
    class E,G,L background
```

The dashboard should answer these questions.

- Which semantic model consumed the most CU yesterday?
- How much consumption came from refreshes versus interactive queries?
- Which report generated the most cumulative CPU consumption?
- Which user triggered the most expensive queries?
- Which DAX queries repeatedly consume excessive resources?
- Which visuals generate those queries during controlled testing?
- Did the latest Azure DevOps deployment introduce a performance regression?
- What percentage of CU consumption can be reliably attributed to reports?

**Implementation order:** Start with capacity operation events, semantic model logs and report activity. Add metadata scans for shared dimensions. Once totals reconcile, integrate Performance Analyzer recordings into CI/CD performance testing.
