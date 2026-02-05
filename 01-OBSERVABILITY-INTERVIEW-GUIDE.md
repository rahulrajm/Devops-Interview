# Full-Stack Observability Platform - Interview Deep-Dive Guide

## Project Context - The Story You'll Tell

**Company Profile:** Large e-commerce/fintech platform

| Metric | Value |
|--------|-------|
| Kubernetes Nodes | 1,200+ across 3 regions (US-East, EU-West, APAC) |
| Microservices | 400+ services |
| Pods | 2,500+ running pods |
| Peak Traffic | 1.2M requests/second during sales events |
| Log Volume | 15TB/day |
| Metrics | 50M active time series |
| Traces | 500M spans/day |

**Business Driver:** Previous monitoring was fragmented - Nagios for infra, scattered app logs, no distributed tracing. During a Black Friday incident, MTTR was 4+ hours due to lack of correlation between systems.

---

## Part 1: The Three Pillars of Observability

Before diving into architecture, you must understand what we're building and why. Observability has three core pillars, each serving a distinct purpose:

### 1.1 Logs (What Happened)

**Definition:** Timestamped, immutable records of discrete events that occurred in your system.

**Example Log Entry:**
```
2024-01-15T10:23:45Z ERROR PaymentService: Transaction failed for user_id=12345, reason=insufficient_funds
```

**Use Cases:**
- Debugging specific errors
- Audit trails for compliance (PCI, SOC2, HIPAA)
- Forensic analysis after incidents
- Security investigation

**Challenge at Scale:**
- A single microservice can generate 10GB/day
- With 400 services: 400 × 10GB = 4TB/day minimum
- During incidents, log volume can spike 10x

**Key Insight for Interview:**
"Logs tell you WHAT happened. They're the forensic evidence. But they don't tell you how often it happened or how it relates to other services."

---

### 1.2 Metrics (How Much / How Many)

**Definition:** Numeric measurements collected at regular intervals, stored as time series.

**Example Metric:**
```
http_request_duration_seconds{service="payment", method="POST", status="500"} 0.234
```

**Anatomy of a Metric:**

```
http_request_duration_seconds{service="payment", method="POST", status="500"} 0.234
│                             │                                                │
│                             │                                                └── Value
│                             └── Labels (key-value pairs for dimensions)
└── Metric name
```

**Metric Types:**

| Type | Description | Example |
|------|-------------|---------|
| Counter | Only increases (or resets) | Total HTTP requests |
| Gauge | Can go up or down | Current memory usage |
| Histogram | Distribution of values | Request latency percentiles |
| Summary | Similar to histogram, pre-calculated | Request latency quantiles |

**Use Cases:**
- Real-time alerting
- Dashboard visualization
- Capacity planning
- SLO/SLA tracking

**Challenge at Scale - Cardinality:**
- Each unique combination of labels = 1 time series
- Example: 4 methods × 9 status codes × 50 endpoints × 5 services = 9,000 series
- Add `user_id` (millions of users) = cardinality explosion

**Key Insight for Interview:**
"Metrics tell you HOW MUCH is happening. They're your early warning system. But they don't give you the detail of what went wrong."

---

### 1.3 Traces (The Journey)

**Definition:** End-to-end record of a request's path through a distributed system.

**Example Trace:**
```
User Click → API Gateway → Auth Service → Payment Service → Database → Response
     │            │              │               │              │
   Span A      Span B         Span C          Span D        Span E
     └────────────────────────────────────────────────────────────┘
                            One Trace (shared trace_id)
```

**Trace Components:**

| Component | Description |
|-----------|-------------|
| Trace | Complete journey of a request (collection of spans) |
| Span | Single unit of work (one service call) |
| trace_id | Unique identifier shared by all spans in a trace |
| span_id | Unique identifier for this specific span |
| parent_span_id | Links child span to its parent |

**Use Cases:**
- Latency analysis (where is the bottleneck?)
- Dependency mapping (what calls what?)
- Error propagation (where did it fail?)
- Cross-service debugging

**Challenge at Scale:**
- At 1M requests/second = 86.4 billion spans/day
- Each span: ~500 bytes
- Raw storage: 43TB/day just for traces
- MUST sample intelligently

**Key Insight for Interview:**
"Traces tell you THE JOURNEY. They connect the dots between services. They answer 'why was this request slow?' by showing you exactly where time was spent."

---

## Part 2: Log Pipeline Architecture Deep-Dive

### 2.1 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LOG PIPELINE                                       │
│                                                                              │
│   ┌──────────────┐     ┌──────────────┐     ┌──────────────┐                │
│   │  Kubernetes  │     │    Kafka     │     │   Logstash   │                │
│   │    Nodes     │     │   Cluster    │     │   Cluster    │                │
│   │   (1,200)    │     │  (15 nodes)  │     │  (24 nodes)  │                │
│   │              │     │              │     │              │                │
│   │ ┌──────────┐ │     │              │     │              │                │
│   │ │Fluentbit │─┼────▶│   Topic:     │────▶│   Parse &    │                │
│   │ │DaemonSet │ │     │    logs      │     │   Enrich     │                │
│   │ └──────────┘ │     │              │     │              │                │
│   └──────────────┘     └──────────────┘     └──────────────┘                │
│                                                    │                         │
│                                                    ▼                         │
│                        ┌─────────────────────────────────────────────┐      │
│                        │            ELASTICSEARCH CLUSTER             │      │
│                        │                                              │      │
│                        │   ┌─────────┐  ┌─────────┐  ┌─────────┐    │      │
│                        │   │   HOT   │  │  WARM   │  │  COLD   │    │      │
│                        │   │ 7 days  │─▶│ 30 days │─▶│ 90 days │    │      │
│                        │   │  NVMe   │  │   HDD   │  │   S3    │    │      │
│                        │   └─────────┘  └─────────┘  └─────────┘    │      │
│                        │                                              │      │
│                        └─────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 2.2 Component 1: Fluentbit (Log Collector)

#### What is Fluentbit?

Fluentbit is a lightweight, high-performance log processor and forwarder written in C. Think of it as a "log vacuum cleaner" that runs on every Kubernetes node.

#### Why Fluentbit Instead of Fluentd?

| Aspect | Fluentbit | Fluentd |
|--------|-----------|---------|
| Memory Footprint | ~10MB | ~100MB |
| Language | C | Ruby |
| Plugin Ecosystem | Fewer (but sufficient) | Extensive |
| Best For | Edge/Node collection | Aggregation layer |
| CPU Usage | Minimal | Higher |

**Scale Impact:**
At 1,200 nodes, choosing Fluentbit over Fluentd saves:
```
1,200 nodes × 90MB difference = 108GB RAM cluster-wide
```

#### How Fluentbit Works - Step by Step

**Step 1: INPUT (Tail)**
```
Fluentbit watches: /var/log/containers/*.log

These are symlinks created by Kubernetes:
/var/log/containers/payment-abc123_production_payment.log
    └── Links to: /var/log/pods/production_payment-abc123_uid/payment/0.log

Container runtime (containerd/Docker) writes JSON per line:
{"log":"ERROR: Connection refused\n","stream":"stderr","time":"2024-01-15T10:23:45.123Z"}
```

**Step 2: PARSER**
```
Fluentbit parses the JSON wrapper:

Input:  {"log":"ERROR: Payment failed","stream":"stderr","time":"..."}
Output: {
  message: "ERROR: Payment failed",
  stream: "stderr",
  time: "2024-01-15T10:23:45.123Z"
}

Also extracts Kubernetes metadata from the filename:
- pod_name: payment-abc123
- namespace: production
- container_name: payment
```

**Step 3: FILTER**
```
Apply transformations:
- Add labels from Kubernetes API (service name, version)
- Parse nested JSON in log message
- Redact sensitive data (PII, secrets)
- Drop debug logs in production
```

**Step 4: BUFFER (This is where OOM happens!)**
```
Logs are held in memory before sending:

WHY BUFFER EXISTS:
- Network might be slow or unavailable
- Downstream (Kafka) might be temporarily down
- Batching improves network efficiency (fewer TCP connections)

THE PROBLEM:
- If output is slow, buffer grows indefinitely
- Default Fluentbit: NO LIMIT on buffer growth
- During log spikes: buffer can grow to gigabytes
```

**Step 5: OUTPUT**
```
Send buffered logs to Kafka:
- TCP connection with acknowledgment
- Retries on failure
- Batches multiple logs per request
```

---

### 2.3 Deep Dive: Fluentbit OOM Issue

#### The Problem Visualized

**Normal Operation:**
```
┌──────────┐    100 logs/sec    ┌──────────┐    100 logs/sec    ┌───────┐
│ Container│ ──────────────────▶│ Fluentbit│ ──────────────────▶│ Kafka │
└──────────┘                    │          │                    └───────┘
                                │ Buffer:  │
                                │  ~10MB   │  ← Buffer stays small
                                └──────────┘
                                
INPUT rate = OUTPUT rate → Buffer stable
```

**During Spike (Deployment, Incident, or Attack):**
```
┌──────────┐  10,000 logs/sec   ┌──────────┐    100 logs/sec    ┌───────┐
│ Container│ ──────────────────▶│ Fluentbit│ ──────────────────▶│ Kafka │
└──────────┘                    │          │    (network        └───────┘
                                │ Buffer:  │     limited)
                                │ GROWING! │
                                │  10MB... │
                                │ 100MB... │
                                │ 500MB... │
                                │  2GB...  │
                                │ OOM KILL!│
                                └──────────┘

INPUT rate >> OUTPUT rate → Buffer grows unbounded!
```

#### Why Kubernetes Kills the Pod

```
Node: 64GB RAM total
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│   │ App Pod A   │  │ App Pod B   │  │ Fluentbit   │            │
│   │ Limit: 4GB  │  │ Limit: 8GB  │  │ Limit: 512MB│            │
│   │ Using: 3GB  │  │ Using: 7GB  │  │ Using: 2GB! │ ← OVER     │
│   └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

When Fluentbit exceeds 512MB limit:

1. Linux cgroup memory controller detects violation
2. Kernel OOM killer selects Fluentbit (over limit)
3. Sends SIGKILL (immediate termination, no graceful shutdown)
4. All buffered logs are LOST (they were only in memory)
5. Kubernetes restarts Fluentbit
6. Logs from the 15-20 seconds of restart = GAP in data
```

#### The Solution: Filesystem-Based Buffering

```yaml
[SERVICE]
    # WHERE to store overflow logs
    storage.path              /var/log/flb-storage/
    
    # HOW to sync to disk
    # "normal" = OS decides when to flush (fast, small risk of loss on power failure)
    # "full" = flush every write (slow but safe)
    storage.sync              normal
    
    # Skip checksum validation for speed (we trust local disk)
    storage.checksum          off
    
    # Maximum memory for backlog chunks waiting to be sent
    # If exceeded, OLDEST chunks are dropped (not newest)
    storage.backlog.mem_limit 100M
    
    # Maximum chunks (log batches) to keep in memory
    # Each chunk ≈ 2MB, so 256 chunks ≈ 512MB max
    storage.max_chunks_up     256

[INPUT]
    Name              tail
    Path              /var/log/containers/*.log
    
    # THE KEY SETTING:
    # "filesystem" = when memory buffer is full, write to disk
    # "memory" = all in memory (dangerous at scale)
    storage.type      filesystem
    
    # Maximum memory buffer PER INPUT
    # When exceeded, logs overflow to disk
    Mem_Buf_Limit     50MB
```

#### How the Solution Works

```
WITH SOLUTION - Same spike scenario:

┌──────────┐  10,000 logs/sec   ┌───────────────────────────┐
│ Container│ ──────────────────▶│        Fluentbit          │
└──────────┘                    │                           │
                                │  Memory Buffer: 50MB (CAP)│
                                │         │                 │
                                │         ▼ overflow        │
                                │  ┌────────────────────┐   │
                                │  │    Disk Buffer     │   │
                                │  │ /var/log/flb-stor/ │   │
                                │  │   (can grow to GB) │   │
                                │  └────────────────────┘   │
                                │         │                 │
                                │         ▼ drain when      │
                                │           output catches  │
                                │           up              │
                                └───────────────────────────┘
                                          │
                                          ▼ 100 logs/sec
                                      ┌───────┐
                                      │ Kafka │
                                      └───────┘

RESULT:
- Memory stays capped at 50MB + overhead
- Excess logs go to disk (disk space is cheap and abundant)
- No data loss (disk buffer persists across restarts)
- When Kafka catches up, disk buffer drains
- Pod never gets OOM killed
```

#### Results After Implementation

| Metric | Before | After |
|--------|--------|-------|
| OOM kills per week | 15-20 | 0 |
| Log gaps during spikes | 15-20 minutes | <30 seconds |
| Data loss during Kafka maintenance | 100% of buffer | 0% |
| Memory usage stability | Spikes to 2GB+ | Stable at 100-150MB |

---

### 2.4 Component 2: Kafka (Message Queue)

#### What is Kafka?

Apache Kafka is a distributed event streaming platform. Think of it as a "highway system" for data:
- Logs enter the highway
- Get organized into lanes (topics/partitions)
- Consumers pick them up at their own pace

#### Why Kafka Between Fluentbit and Logstash?

**Without Kafka (Direct Connection):**
```
┌──────────┐      ┌──────────┐
│Fluentbit │──────│ Logstash │
│ Node 1   │      │          │ ← Single point of failure
│Fluentbit │──────│          │ ← If Logstash restarts, logs lost
│ Node 2   │      │          │ ← 1200 connections = connection overload
│ ...      │      │          │
│Fluentbit │──────│          │
│ Node 1200│      └──────────┘
└──────────┘

PROBLEMS:
1. Logstash restart = log loss (no buffer)
2. 1,200 TCP connections to single Logstash = overload
3. Can't scale Logstash without reconfiguring all Fluentbit
4. No replay capability if parsing bug discovered
```

**With Kafka (Decoupled Architecture):**
```
┌──────────┐      ┌─────────────────┐      ┌──────────┐
│Fluentbit │      │     KAFKA       │      │ Logstash │
│ Node 1   │──┐   │                 │   ┌──│ Node 1   │
│Fluentbit │──┼──▶│ Topic: logs     │◀──┼──│ Node 2   │
│ Node 2   │──┤   │ Partitions: 120 │   ├──│ Node 3   │
│ ...      │──┤   │ Retention: 24h  │   ├──│ ...      │
│Fluentbit │──┘   │                 │   └──│ Node 24  │
│ Node 1200│      └─────────────────┘      └──────────┘
└──────────┘

BENEFITS:
1. BUFFER: Kafka holds 24h of logs - Logstash can restart safely
2. SCALE: Add more Logstash nodes without changing Fluentbit config
3. BACKPRESSURE: If Logstash is slow, Kafka absorbs the spike
4. REPLAY: Can reprocess old logs if parsing bug found
5. DECOUPLE: Producers don't know/care about consumers
```

#### Kafka Architecture Explained

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              KAFKA CLUSTER                                   │
│                                                                              │
│  Topic: "logs"                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                                                                         │ │
│  │  Partition 0    Partition 1    Partition 2    ...    Partition 119     │ │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────┐          ┌─────────┐         │ │
│  │  │ msg 0   │   │ msg 0   │   │ msg 0   │          │ msg 0   │         │ │
│  │  │ msg 1   │   │ msg 1   │   │ msg 1   │          │ msg 1   │         │ │
│  │  │ msg 2   │   │ msg 2   │   │ msg 2   │          │ msg 2   │         │ │
│  │  │  ...    │   │  ...    │   │  ...    │          │  ...    │         │ │
│  │  │ msg N   │   │ msg N   │   │ msg N   │          │ msg N   │         │ │
│  │  └─────────┘   └─────────┘   └─────────┘          └─────────┘         │ │
│  │                                                                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  WHY 120 PARTITIONS?                                                        │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Each partition = ordered, immutable sequence of messages                 │
│  • Each partition can have ONLY ONE consumer per consumer group             │
│  • We have: 24 Logstash nodes × 5 threads each = 120 parallel consumers     │
│  • 120 partitions = maximum parallelism for our consumer count              │
│  • More partitions = more parallelism (but diminishing returns)             │
│                                                                              │
│  Brokers (15 servers - our hardware):                                       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐           ┌─────────┐                 │
│  │Broker 0 │ │Broker 1 │ │Broker 2 │    ...    │Broker 14│                 │
│  │─────────│ │─────────│ │─────────│           │─────────│                 │
│  │P0 (L)   │ │P1 (L)   │ │P2 (L)   │           │P14 (L)  │                 │
│  │P1 (R)   │ │P2 (R)   │ │P0 (R)   │           │P13 (R)  │                 │
│  │P2 (R)   │ │P0 (R)   │ │P1 (R)   │           │P12 (R)  │                 │
│  └─────────┘ └─────────┘ └─────────┘           └─────────┘                 │
│                                                                              │
│  (L) = Leader: Handles all reads/writes for this partition                 │
│  (R) = Replica: Copy for fault tolerance                                    │
│                                                                              │
│  REPLICATION FACTOR: 3                                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Each partition exists on 3 different brokers                             │
│  • 1 leader (handles all reads/writes)                                      │
│  • 2 followers (continuously replicate from leader)                         │
│  • If leader dies → one follower automatically becomes new leader           │
│  • Zero downtime, zero data loss                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Key Kafka Concepts for Interview

**Consumer Groups:**
```
Consumer Group: "logstash-production"

┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  Partition 0 ─────────────────▶ Logstash Node 1, Thread 1        │
│  Partition 1 ─────────────────▶ Logstash Node 1, Thread 2        │
│  Partition 2 ─────────────────▶ Logstash Node 1, Thread 3        │
│  ...                                                             │
│  Partition 119 ───────────────▶ Logstash Node 24, Thread 5       │
│                                                                  │
│  RULE: Each partition → exactly ONE consumer in a group          │
│        Each consumer can handle MULTIPLE partitions              │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Offset Management:**
```
Partition 0:
┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
│  0  │  1  │  2  │  3  │  4  │  5  │  6  │  7  │ ← Offset numbers
└─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
                    ↑                       ↑
                    │                       │
              Consumer offset          Latest message
              (last committed)

If Logstash crashes after processing offset 3:
→ Restarts and continues from offset 4
→ No data loss, no duplicate processing (exactly-once semantics)
```

---

### 2.5 Component 3: Logstash (Log Processor)

#### What is Logstash?

Logstash is an ETL (Extract, Transform, Load) pipeline for logs:
- **Extract:** Consume logs from Kafka
- **Transform:** Parse, enrich, normalize
- **Load:** Send to Elasticsearch

#### Why Not Parse in Fluentbit?

| Consideration | Fluentbit | Logstash |
|--------------|-----------|----------|
| Instances | 1,200 (every node) | 24 (centralized) |
| Memory budget | 50-100MB | 4-8GB |
| Complex parsing | Too resource-intensive | Designed for it |
| Update pattern | Rolling update to all nodes | Update 24 pods |
| GeoIP database | 200MB × 1,200 = 240GB | 200MB × 24 = 4.8GB |

#### Logstash Pipeline Deep Dive

```ruby
# ============================================================
# STAGE 1: INPUT - Consume from Kafka
# ============================================================
input {
  kafka {
    # Connect to Kafka cluster
    bootstrap_servers => "kafka-1:9092,kafka-2:9092,kafka-3:9092"
    
    # Which topic to consume
    topics => ["logs"]
    
    # Consumer group name - identifies this set of consumers
    # Kafka tracks offsets per group
    group_id => "logstash-production"
    
    # How many threads per Logstash node
    # 24 nodes × 5 threads = 120 consumers = 120 partitions
    consumer_threads => 5
    
    # Add Kafka metadata to each event
    # Useful for debugging: which partition, offset, etc.
    decorate_events => true
    
    # What to do when consumer group has no saved offset?
    # "earliest" = start from beginning of topic
    # "latest" = only new messages from now
    auto_offset_reset => "earliest"
  }
}

# ============================================================
# STAGE 2: FILTER - Parse and Transform
# ============================================================
filter {
  
  # ──────────────────────────────────────────────────────────
  # Step 2a: Parse JSON wrapper from Kubernetes/containerd
  # ──────────────────────────────────────────────────────────
  json {
    source => "message"
    target => "parsed"
  }
  # Input:  {"log":"actual message","stream":"stdout","time":"..."}
  # Result: parsed.log, parsed.stream, parsed.time fields created
  
  # ──────────────────────────────────────────────────────────
  # Step 2b: GROK - Pattern matching for unstructured logs
  # ──────────────────────────────────────────────────────────
  # GROK = "Grand Regular Expression Omniscient Knowledge"
  # It's regex with named captures and reusable patterns
  
  if [parsed][log] =~ /^\d{4}-\d{2}-\d{2}/ {
    grok {
      match => { 
        "[parsed][log]" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{DATA:service} - %{GREEDYDATA:message}"
      }
      
      # PATTERN BREAKDOWN:
      # 
      # %{TIMESTAMP_ISO8601:timestamp}
      #    ↑                 ↑
      #    Pattern name      Field to store match
      # 
      # TIMESTAMP_ISO8601 expands to regex:
      # \d{4}-\d{2}-\d{2}[T ]\d{2}:\d{2}:\d{2}(\.\d+)?(Z|[+-]\d{2}:\d{2})?
      #
      # Common patterns:
      # LOGLEVEL = (TRACE|DEBUG|INFO|WARN|ERROR|FATAL)
      # DATA = .*? (non-greedy, stops at first boundary)
      # GREEDYDATA = .* (greedy, matches everything)
      # IP = (\d{1,3}\.){3}\d{1,3}
      # NUMBER = \d+(\.\d+)?
    }
  }
  
  # ──────────────────────────────────────────────────────────
  # Step 2c: Enrich with GeoIP (for access logs)
  # ──────────────────────────────────────────────────────────
  if [client_ip] {
    geoip {
      source => "client_ip"
      target => "geo"
      # Adds: geo.country_name, geo.city_name, 
      #       geo.location.lat, geo.location.lon
      # Uses MaxMind database (updated weekly)
    }
  }
  
  # ──────────────────────────────────────────────────────────
  # Step 2d: Add computed fields and clean up
  # ──────────────────────────────────────────────────────────
  mutate {
    add_field => {
      "environment" => "production"
      "pipeline_version" => "2.1.0"
    }
    
    # Remove fields we don't need (saves storage)
    remove_field => ["@version", "agent", "ecs", "host"]
  }
  
  # ──────────────────────────────────────────────────────────
  # Step 2e: Date parsing - CRITICAL for time-series queries
  # ──────────────────────────────────────────────────────────
  date {
    match => ["timestamp", "ISO8601", "yyyy-MM-dd HH:mm:ss"]
    target => "@timestamp"
    
    # WHY THIS MATTERS:
    # Without this: logs indexed by PROCESSING time
    # With this: logs indexed by ACTUAL EVENT time
    #
    # If Logstash is 2 hours behind:
    # - Without: log from 10:00 appears at 12:00 in Kibana
    # - With: log from 10:00 appears at 10:00 in Kibana
  }
}

# ============================================================
# STAGE 3: OUTPUT - Send to Elasticsearch
# ============================================================
output {
  elasticsearch {
    # Connect to coordinating nodes (not data nodes directly)
    hosts => ["es-coord-1:9200", "es-coord-2:9200"]
    
    # Dynamic index name based on date
    # Creates: logs-2024.01.15, logs-2024.01.16, etc.
    index => "logs-%{+YYYY.MM.dd}"
    
    # Document ID for deduplication
    # If same ID sent twice, second overwrites first
    document_id => "%{[@metadata][kafka][key]}"
    
    # PERFORMANCE TUNING:
    bulk_size => 5000         # Docs per bulk request
    flush_size => 1000        # Buffer before forcing flush
    idle_flush_time => 5      # Seconds to wait before flush
    
    # Retry settings for resilience
    retry_on_conflict => 3
    retry_max_items => 500
  }
}
```

---

### 2.6 Component 4: Elasticsearch (Log Storage)

#### What is Elasticsearch?

Elasticsearch is a distributed search and analytics engine built on Apache Lucene. It stores logs in a way that makes full-text search extremely fast - milliseconds even with billions of documents.

#### Cluster Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          ELASTICSEARCH CLUSTER                                   │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                         MASTER NODES (9 total)                              │ │
│  │                                                                             │ │
│  │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                        │ │
│  │   │  Master 1   │  │  Master 2   │  │  Master 3   │   (3 per region)       │ │
│  │   │  (ELECTED)  │  │  (standby)  │  │  (standby)  │                        │ │
│  │   └─────────────┘  └─────────────┘  └─────────────┘                        │ │
│  │                                                                             │ │
│  │   ROLE: Cluster coordination only (no data storage)                        │ │
│  │   • Maintains cluster state (which shards on which nodes)                  │ │
│  │   • Handles node join/leave events                                         │ │
│  │   • Allocates shards to data nodes                                         │ │
│  │                                                                             │ │
│  │   WHY 9 MASTERS?                                                           │ │
│  │   • Quorum voting prevents split-brain                                     │ │
│  │   • Quorum = (N/2) + 1 = 5 for 9 nodes                                     │ │
│  │   • Can lose 4 masters and still elect leader                              │ │
│  │   • 3 per region: can lose entire region and still have quorum             │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                      COORDINATING NODES (6 total)                           │ │
│  │                                                                             │ │
│  │   ┌─────────────┐  ┌─────────────┐                                         │ │
│  │   │   Coord 1   │  │   Coord 2   │   (2 per region)                        │ │
│  │   └─────────────┘  └─────────────┘                                         │ │
│  │                                                                             │ │
│  │   ROLE: Query routing and result aggregation                               │ │
│  │   • Receives search requests from Kibana/Grafana                           │ │
│  │   • Scatters query to relevant data nodes                                  │ │
│  │   • Gathers partial results and merges them                                │ │
│  │   • No data storage (protects data nodes from query storms)                │ │
│  │                                                                             │ │
│  │   WHY SEPARATE COORDINATING NODES?                                         │ │
│  │   • Heavy aggregations can use lots of CPU/memory                          │ │
│  │   • Isolates query load from indexing load                                 │ │
│  │   • If query overloads node, data nodes still function                     │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                           DATA NODES                                        │ │
│  │                                                                             │ │
│  │   ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │   │  HOT NODES (18 total, 6 per region)                                  │  │ │
│  │   │                                                                      │  │ │
│  │   │  Hardware: 64 cores, 256GB RAM, 8TB NVMe SSD                        │  │ │
│  │   │  Data: Last 7 days of logs                                          │  │ │
│  │   │  Purpose: Fast indexing + frequent queries                          │  │ │
│  │   │                                                                      │  │ │
│  │   │  WHY "HOT"?                                                          │  │ │
│  │   │  • New data arrives here first (high write throughput needed)       │  │ │
│  │   │  • 80% of queries hit last 24-48 hours (most accessed)              │  │ │
│  │   │  • NVMe SSD: 1M+ IOPS, essential for concurrent read/write          │  │ │
│  │   │  • High RAM: keeps hot indices in memory for fast search            │  │ │
│  │   └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                              ↓ ILM moves after 7 days                       │ │
│  │   ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │   │  WARM NODES (18 total, 6 per region)                                 │  │ │
│  │   │                                                                      │  │ │
│  │   │  Hardware: 32 cores, 128GB RAM, 24TB HDD (spinning disk)            │  │ │
│  │   │  Data: 7-30 days old                                                │  │ │
│  │   │  Purpose: Occasional queries, cheaper storage                       │  │ │
│  │   │                                                                      │  │ │
│  │   │  WHY "WARM"?                                                         │  │ │
│  │   │  • No writes (read-only after move from hot)                        │  │ │
│  │   │  • Can use HDD: cheaper, sequential reads still fast                │  │ │
│  │   │  • Force-merged to 1 segment: faster queries                        │  │ │
│  │   │  • Shrunk from 12 shards to 1: simpler queries                      │  │ │
│  │   └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                              ↓ ILM moves after 30 days                      │ │
│  │   ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │   │  COLD NODES (9 total, 3 per region)                                  │  │ │
│  │   │                                                                      │  │ │
│  │   │  Hardware: 16 cores, 64GB RAM, 48TB HDD                             │  │ │
│  │   │  Data: 30-90 days old                                               │  │ │
│  │   │  Purpose: Rare queries, compliance retention                        │  │ │
│  │   │                                                                      │  │ │
│  │   │  SEARCHABLE SNAPSHOTS:                                               │  │ │
│  │   │  • Primary data stored in S3 (pennies per GB per month)             │  │ │
│  │   │  • Local cache for recently accessed data                           │  │ │
│  │   │  • On query: fetch from S3 → cache → respond                        │  │ │
│  │   │  • 95% cost reduction vs keeping full data on disk                  │  │ │
│  │   └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                              ↓ ILM deletes after 90 days                    │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

### 2.7 Deep Dive: ILM (Index Lifecycle Management)

#### What is ILM?

ILM is Elasticsearch's automated data tiering system. It moves indices through phases (hot → warm → cold → delete) based on rules you define.

#### Why Do We Need ILM?

**Without ILM:**
```
Day 1:  logs-2024.01.01  (15TB on hot nodes)
Day 2:  logs-2024.01.02  (15TB on hot nodes)
...
Day 10: logs-2024.01.10  (15TB on hot nodes)

Total: 10 × 15TB = 150TB on hot nodes
Hot node capacity: 18 nodes × 8TB = 144TB

PROBLEM: Out of space on day 10!
```

**With ILM:**
```
Day 1:  logs-2024.01.01  (HOT tier)
Day 8:  logs-2024.01.01  → moves to WARM tier
Day 31: logs-2024.01.01  → moves to COLD tier (S3)
Day 91: logs-2024.01.01  → DELETED

Hot tier only holds 7 days: 7 × 15TB = 105TB
This fits in 144TB capacity!
```

#### Complete ILM Policy Explained

```json
PUT _ilm/policy/logs-policy
{
  "policy": {
    "phases": {
      
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "40GB",
            "max_age": "12h",
            "max_docs": 500000000
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": {
            "number_of_shards": 1
          },
          "forcemerge": {
            "max_num_segments": 1
          },
          "allocate": {
            "require": {
              "data": "warm"
            }
          },
          "set_priority": {
            "priority": 50
          }
        }
      },
      
      "cold": {
        "min_age": "30d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "s3-logs-repository"
          },
          "allocate": {
            "require": {
              "data": "cold"
            }
          },
          "set_priority": {
            "priority": 0
          }
        }
      },
      
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

#### Each Setting Explained in Detail

**ROLLOVER - Hot Phase:**

| Setting | Value | Why |
|---------|-------|-----|
| max_size | 40GB | ES performance degrades with shards >50GB. 40GB gives headroom. |
| max_age | 12h | Even low-traffic indices get rotated. Ensures ILM phases work on schedule. |
| max_docs | 500M | Backup limit. Rarely hit if size limit is set correctly. |
| priority | 100 | Highest priority for shard recovery after cluster restart. |

**SHRINK - Warm Phase:**

```
BEFORE SHRINK:
┌───────────┬───────────┬───────────┬─────────────┐
│  Shard 0  │  Shard 1  │  Shard 2  │   ...×12    │
│   3.3GB   │   3.3GB   │   3.3GB   │             │
└───────────┴───────────┴───────────┴─────────────┘
Total: 12 shards × 3.3GB = 40GB
Reason for 12: write parallelism (12 concurrent writers)

AFTER SHRINK:
┌──────────────────────────────────────────────────┐
│                     Shard 0                       │
│                      40GB                         │
└──────────────────────────────────────────────────┘
Total: 1 shard × 40GB = 40GB
Reason: no more writes, simpler = faster reads
```

**FORCEMERGE - Warm Phase:**

```
WHAT ARE SEGMENTS?

ES writes to "segments" (immutable Lucene files)
Each write creates new segment
Background merge combines small segments

BEFORE FORCEMERGE:
┌─────────────────────────────────────────────────────────┐
│                        Shard 0                          │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ... (50+)    │
│  │ Seg │ │ Seg │ │ Seg │ │ Seg │ │ Seg │               │
│  │  1  │ │  2  │ │  3  │ │  4  │ │  5  │               │
│  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘               │
└─────────────────────────────────────────────────────────┘
Each search must check ALL segments = slow

AFTER FORCEMERGE to 1 segment:
┌─────────────────────────────────────────────────────────┐
│                        Shard 0                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │                    Segment 1                      │  │
│  │                 (all data merged)                 │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
Search checks 1 segment = 30-50% faster

WHY ONLY FOR WARM/COLD:
Forcemerge is CPU-intensive and blocks writes
OK for read-only indices, NOT for hot indices with ongoing writes
```

**SEARCHABLE SNAPSHOTS - Cold Phase:**

```
TRADITIONAL COLD STORAGE:
┌───────────────────────────────────────────────────────────────┐
│                         Cold Node                              │
│   ┌─────────────────────────────────────────────────────┐     │
│   │                  Full Index Data                     │     │
│   │                      40GB                            │     │
│   │             (all on local disk)                      │     │
│   └─────────────────────────────────────────────────────┘     │
│                                                                │
│   Cost: 48TB HDD × $0.03/GB/month = $1,440/month per node     │
└───────────────────────────────────────────────────────────────┘

SEARCHABLE SNAPSHOTS:
┌───────────────────────────────────────────────────────────────┐
│                         Cold Node                              │
│   ┌──────────────────┐                                        │
│   │    Local Cache   │   Only 5-10% of index                  │
│   │      2-4GB       │   (recently accessed data)             │
│   └──────────────────┘                                        │
│            ↕ fetch on demand                                   │
│   ┌────────────────────────────────────────────────────────┐  │
│   │                        S3                               │  │
│   │               Full snapshot (40GB)                      │  │
│   │          Cost: $0.023/GB/month = $0.92/index           │  │
│   └────────────────────────────────────────────────────────┘  │
│                                                                │
│   Total cost: 90% cheaper than full local storage             │
└───────────────────────────────────────────────────────────────┘
```

#### ILM Rollover Visualization

```
Index Alias: "logs-write" (points to active index for writing)

Day 1 Morning:
┌─────────────────────┐
│ logs-000001         │ ← "logs-write" alias points here
│ Size: 0 GB          │   All new logs go here
│ Shards: 12          │
│ Phase: hot          │
└─────────────────────┘

Day 1 Evening (approaching 40GB limit):
┌─────────────────────┐
│ logs-000001         │ ← Still writing here
│ Size: 38 GB         │   Almost at max_size
│ Shards: 12          │
└─────────────────────┘

Day 1 Night (ROLLOVER triggered at 40GB):
┌─────────────────────┐     ┌─────────────────────┐
│ logs-000001         │     │ logs-000002         │ ← "logs-write" points here now
│ Size: 40 GB         │     │ Size: 0 GB          │   New logs go here
│ Shards: 12          │     │ Shards: 12          │
│ Status: Read-only   │     │ Phase: hot          │
│ Phase: hot          │     └─────────────────────┘
└─────────────────────┘

Day 8 (ILM moves logs-000001 to warm):
┌─────────────────────┐  (on WARM nodes now)
│ logs-000001         │
│ Size: 8 GB          │ ← Shrunk! (better compression)
│ Shards: 1           │ ← Shrunk from 12
│ Segments: 1         │ ← Force merged
│ Phase: warm         │
└─────────────────────┘
```

---

## Part 3: Key Metrics to Memorize

| Metric | Value | Why It Matters |
|--------|-------|----------------|
| Kubernetes Nodes | 1,200 | Scale reference - shows you handled large clusters |
| Microservices | 400+ | Complexity indicator - many moving parts |
| Pods | 2,500 | Container density - ~2 pods per node average |
| Peak RPS | 1.2M | Traffic scale - high throughput requirements |
| Log Volume | 15TB/day | Storage challenge - not trivial to manage |
| Time Series | 50M | Prometheus scale - cardinality management critical |
| Spans/day | 500M | Tracing volume - sampling strategy required |
| MTTR Before | 4.2 hours | Business impact - slow incident response |
| MTTR After | 18 minutes | Your achievement - 14x improvement |
| Cost Savings | 73% | Business value - tiering reduced costs |
| Alert False Positive Before | 34% | Alert fatigue problem |
| Alert False Positive After | 6% | Tuned alerting system |

---

## Quick Reference Card

### When Someone Asks "Why X Instead of Y?"

| Question | Answer |
|----------|--------|
| Why Fluentbit over Fluentd? | 10x less memory at scale (10MB vs 100MB per node) |
| Why Kafka between collectors and processors? | Decoupling, buffering, replay capability, independent scaling |
| Why VictoriaMetrics over Thanos? | Simpler operations, better compression, single binary components |
| Why Prometheus still exists if you have VM? | Prometheus does scraping, VM does storage. Separation of concerns. |
| Why separate master/coordinating/data nodes? | Failure isolation, dedicated resources, no query storm affecting indexing |
| Why Hot/Warm/Cold tiers? | 73% cost reduction. Match storage cost to access frequency. |
| Why tail-based sampling for traces? | Head-based drops interesting traces. Tail keeps errors and slow requests. |

