# Production Scenarios and Step-by-Step Debugging Guide

This document contains detailed real-world scenarios you can discuss in interviews. Each scenario includes the symptoms, investigation steps, root cause, and resolution.

---

## Scenario 1: Black Friday Checkout Failures

### The Story Setup

"It was Black Friday 2023. At 9:47 AM, our checkout success rate dropped from 99.5% to 85%. Revenue impact: $2M per hour. Here's how we debugged it in 18 minutes."

### Initial Symptoms (What We Saw in Grafana)

```
DASHBOARD OBSERVATIONS:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  checkout_success_rate                                                      │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │ 99.5% ──────────────────╲                                          │    │
│  │                          ╲                                         │    │
│  │                           ╲────────────── 85%                      │    │
│  │                                                                    │    │
│  │  9:00    9:15    9:30    9:45    10:00    10:15                   │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  payment_service_latency_p99                                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                                        ╱───────── 8.2 seconds      │    │
│  │                                      ╱                             │    │
│  │ 200ms ─────────────────────────────╱                              │    │
│  │                                                                    │    │
│  │  9:00    9:15    9:30    9:45    10:00    10:15                   │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  CONFUSING SIGNALS:                                                        │
│  • payment_service_error_rate: 0.1% (normal!)                             │
│  • All health checks: GREEN                                                │
│  • payment_service CPU/Memory: Normal                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

INITIAL CONFUSION:
"Payment service latency spiked, but no errors? Health checks passing?
 How can checkout fail if payment succeeds?"
```

### Investigation Step 1: Distributed Trace Analysis

```
ACTION: Grabbed a failed checkout trace from Tempo

TRACE VIEW:
┌─────────────────────────────────────────────────────────────────────────────┐
│ Trace ID: abc123-def456-ghi789                                              │
│ Duration: 8.2 seconds                                                       │
│ Status: ERROR (from gateway)                                                │
│                                                                             │
│ Timeline:                                                                   │
│ ────────────────────────────────────────────────────────────────────────── │
│                                                                             │
│ ├─ API Gateway [50ms]                                                       │
│ │   operation: POST /api/v1/checkout                                        │
│ │   status: 504 Gateway Timeout          ← TIMEOUT, not error              │
│ │   │                                                                       │
│ │   └─ Payment Service [7.8 seconds!]                                       │
│ │       operation: ProcessPayment                                           │
│ │       status: 200 OK                   ← SUCCESS but too late            │
│ │       │                                                                   │
│ │       ├─ Validate Card [100ms]                                            │
│ │       │   status: OK                                                      │
│ │       │                                                                   │
│ │       └─ Process Transaction [7.5 seconds!!]                              │
│ │           status: OK                                                      │
│ │           ← WHERE IS THE TIME GOING?                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

INSIGHT #1:
"The payment service SUCCEEDED! It took 7.8 seconds.
 But API Gateway timeout is 5 seconds.
 Gateway timed out, customer saw error, but payment actually went through!
 
 This explains:
 - checkout_success_rate DOWN (gateway returned 504)
 - payment_error_rate NORMAL (payment service returned 200)
 - health checks GREEN (services are running fine, just slow)"
```

### Investigation Step 2: Why Was Payment Slow?

```
ACTION: Expanded the "Process Transaction" span to see child spans

DEEPER TRACE VIEW:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ └─ Process Transaction [7.5 seconds]                                        │
│     │                                                                       │
│     ├─ Fraud Check API Call [7.2 seconds!!]    ← FOUND THE BOTTLENECK      │
│     │   service: fraud-detection-service                                    │
│     │   status: 200 OK                                                      │
│     │                                                                       │
│     ├─ Charge Card [150ms]                                                  │
│     │   status: OK                                                          │
│     │                                                                       │
│     └─ Update Order [50ms]                                                  │
│         status: OK                                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

INSIGHT #2:
"The 7.5 second delay is from the Fraud Check API call.
 Fraud detection service is responding, but taking 7+ seconds.
 Normal response time for fraud check: 500ms."
```

### Investigation Step 3: Why Was Fraud Check Slow?

```
ACTION: Checked fraud-detection-service metrics in Grafana

FRAUD SERVICE DASHBOARD:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  fraud_check_queue_depth                                                    │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                                          ╱───────── 52,000         │    │
│  │                                        ╱                           │    │
│  │ 100 (normal) ─────────────────────────╱                            │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  fraud_check_workers_active                                                │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │ 10/10 ─────────────────────────────────────────────── 10/10        │    │
│  │ (all workers busy, can't scale - at pod limit)                     │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  fraud_model_inference_time_seconds                                        │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                        ╱─────────────────────── 1.5 seconds        │    │
│  │                      ╱                                             │    │
│  │ 500ms ──────────────╱                                              │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

INSIGHT #3:
"Queue depth exploded from 100 to 52,000!
 All 10 workers are busy.
 ML model inference time: jumped from 500ms to 1.5 seconds.
 
 Something changed in the ML model!"
```

### Investigation Step 4: What Changed?

```
ACTION: Checked deployment history and fraud service logs

DEPLOYMENT HISTORY (from ArgoCD):
┌─────────────────────────────────────────────────────────────────────────────┐
│ fraud-detection-service                                                     │
│                                                                             │
│ 9:15 AM - Deployed version 2.4.1                                           │
│           Commit: "Update fraud model to v3 with improved accuracy"        │
│           Author: ml-team                                                   │
└─────────────────────────────────────────────────────────────────────────────┘

LOGS FROM FRAUD SERVICE (Kibana query):
┌─────────────────────────────────────────────────────────────────────────────┐
│ kubernetes.namespace: production                                            │
│ kubernetes.labels.app: fraud-detection-service                             │
│ @timestamp: [9:15 AM to now]                                               │
│                                                                             │
│ Results:                                                                    │
│ ───────────────────────────────────────────────────────────────────────── │
│ 9:16:01 INFO Model loaded: fraud_model_v3.pkl (size: 2.1GB)               │
│ 9:16:02 INFO Model warm-up complete, first inference: 1.4 seconds         │
│ 9:45:23 WARN Queue depth exceeding threshold: 1000                        │
│ 9:47:15 WARN Queue depth critical: 10000                                  │
│ 9:48:01 WARN Workers saturated, all 10/10 busy                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

ROOT CAUSE IDENTIFIED:
"ML team deployed new fraud model (v3) at 9:15 AM.
 New model is more accurate but 3x slower (1.5s vs 0.5s inference).
 During normal traffic: handled fine (slight queue buildup).
 During Black Friday traffic spike: queue exploded.
 
 The new model couldn't keep up with Black Friday volume."
```

### Resolution Steps

```
IMMEDIATE (9:50 AM - 10:05 AM):
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. Scale fraud service: 10 → 50 replicas                                   │
│    kubectl scale deployment fraud-detection-service --replicas=50          │
│                                                                             │
│ 2. Result: Queue started draining, latency improving                       │
│    - 9:55 AM: queue depth 30,000                                           │
│    - 10:00 AM: queue depth 5,000                                           │
│    - 10:05 AM: queue depth 200 (normal)                                    │
│                                                                             │
│ 3. Checkout success rate recovered to 99.2%                                │
└─────────────────────────────────────────────────────────────────────────────┘

SHORT-TERM (same day):
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. Added circuit breaker to payment service:                               │
│    - If fraud check queue > 5000: skip fraud check, allow transaction      │
│    - Log for manual review later                                           │
│    - Trade-off: small fraud risk vs. massive revenue loss                  │
│                                                                             │
│ 2. Increased API Gateway timeout for checkout: 5s → 15s                    │
│    - Better to wait longer than show error                                 │
│                                                                             │
│ 3. Added alert: fraud_check_queue_depth > 1000 for 2 minutes              │
└─────────────────────────────────────────────────────────────────────────────┘

LONG-TERM (next sprint):
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. ML team optimized model: 1.5s → 600ms inference                        │
│    - Used model quantization                                               │
│    - Moved to GPU inference                                                │
│                                                                             │
│ 2. Implemented async fraud check:                                          │
│    - Payment proceeds immediately                                          │
│    - Fraud check runs in background                                        │
│    - Suspicious transactions flagged for review                            │
│                                                                             │
│ 3. Load testing requirement added:                                         │
│    - All ML model changes must pass 10x normal load test                   │
│    - Before deploying to production                                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Interview Talking Points

```
TIMELINE SUMMARY:
- 9:47 AM: Alert fired (checkout success rate dropped)
- 9:52 AM: Identified payment latency via trace (5 minutes)
- 9:58 AM: Found fraud check bottleneck via trace (6 minutes)
- 10:02 AM: Identified model change via logs + deploy history (4 minutes)
- 10:05 AM: Resolution deployed (3 minutes)
- TOTAL: 18 minutes to resolution

WITHOUT OBSERVABILITY:
- Would have checked payment service first (no issues there)
- Then database (no issues)
- Then network (no issues)
- Eventually might find fraud service after hours
- ML model change would take even longer to discover
- Estimated time: 4-6 hours

WHY TRACES WERE CRITICAL:
"Metrics told us payment was slow, but not WHY.
 Logs showed queue warnings, but we needed context.
 Traces showed the EXACT call chain and where time was spent.
 Without traces, we'd be guessing."
```

---

## Scenario 2: Memory Leak Causing Cascade Failures

### The Story Setup

"We had a subtle memory leak in our user service that only manifested under specific conditions. It took weeks to find because traditional monitoring didn't catch it. Here's how observability finally revealed the issue."

### Initial Symptoms

```
PATTERN OBSERVED OVER 3 WEEKS:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Every 3-4 days, at seemingly random times:                                │
│                                                                             │
│  1. user-service pods restart (1-2 at a time)                             │
│  2. 5 minutes later: dependent services start timing out                   │
│  3. 10 minutes later: recovery, everything normal                          │
│  4. No pattern in time of day, traffic, or deployments                    │
│                                                                             │
│  ATTEMPTED DEBUGGING:                                                      │
│  • Checked pod restart reasons: OOMKilled                                  │
│  • Memory limit: 4GB, should be enough                                     │
│  • Normal memory usage: 2-2.5GB                                            │
│  • No memory spike visible in 1-hour Grafana view                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Investigation Step 1: Extended Time Range Analysis

```
ACTION: Looked at 7-day memory trend instead of 1-hour

GRAFANA MEMORY CHART (7 days):
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  user_service_memory_bytes (pod user-service-abc123)                       │
│                                                                             │
│  4GB ─────────────────────────────────────── limit ─────────────────────   │
│                                                    ╱                        │
│  3GB                                             ╱                          │
│                                                ╱                            │
│  2.5GB ───────────────────────────────────────                              │
│              ↑ restart          ↑ restart         ↑ restart (OOM)          │
│              │                  │                 │                         │
│  2GB ────────┴──────────────────┴─────────────────┘                         │
│                                                                             │
│       Mon      Tue      Wed      Thu      Fri      Sat      Sun            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

PATTERN DISCOVERED:
"Memory grows slowly: ~100MB per day.
 Starts at 2GB after restart.
 Reaches 4GB limit after 3-4 days.
 OOM kill, restart, cycle repeats.
 
 This is a MEMORY LEAK, but so slow we missed it in short time windows."
```

### Investigation Step 2: Correlation with Specific Operations

```
ACTION: Correlated memory growth with specific endpoints

CREATED GRAFANA QUERY:
rate(container_memory_working_set_bytes{pod=~"user-service.*"}[1h])
correlated with:
rate(http_requests_total{service="user-service"}[1h]) by (endpoint)

FINDING:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Memory growth rate CORRELATES with:                                       │
│                                                                             │
│  Endpoint                      Correlation    Requests/day                 │
│  ─────────────────────────────────────────────────────────────────────    │
│  POST /api/users/avatar        0.92           ~50,000                      │
│  GET /api/users/{id}           0.03           ~2,000,000                   │
│  POST /api/users/login         0.01           ~500,000                     │
│                                                                             │
│  The avatar upload endpoint has 0.92 correlation with memory growth!      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Investigation Step 3: Deep Dive into Avatar Upload

```
ACTION: Added detailed logging and traces to avatar upload path

TRACE ANALYSIS (avatar upload request):
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ POST /api/users/avatar                                                      │
│ │                                                                           │
│ ├─ Parse multipart form [5ms]                                              │
│ │   form_size: 2.5MB                                                       │
│ │                                                                           │
│ ├─ Resize image [150ms]                                                    │
│ │   library: sharp                                                         │
│ │   input_size: 2.5MB                                                      │
│ │   output_size: 50KB                                                      │
│ │   ← NO buffer.release() CALL LOGGED                                      │
│ │                                                                           │
│ ├─ Upload to S3 [200ms]                                                    │
│ │   status: success                                                        │
│ │                                                                           │
│ └─ Update database [10ms]                                                  │
│     status: success                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

ADDED CUSTOM METRIC:
process_image_buffers_allocated (gauge)

OBSERVED:
Each avatar upload: buffers_allocated += 1
After upload: buffers_allocated stays same (should decrease!)

CONFIRMED: Image processing buffers not being released.
```

### Root Cause Code Analysis

```javascript
// BEFORE (buggy code):
async function processAvatar(file) {
  const buffer = await sharp(file.buffer)
    .resize(200, 200)
    .jpeg({ quality: 80 })
    .toBuffer();
  
  await uploadToS3(buffer);
  await updateDatabase(userId, s3Url);
  
  // BUG: Original file.buffer never released!
  // Node.js garbage collector doesn't immediately free it
  // Sharp also holds internal references
  return { success: true };
}

// AFTER (fixed code):
async function processAvatar(file) {
  const inputBuffer = file.buffer;
  
  try {
    const outputBuffer = await sharp(inputBuffer)
      .resize(200, 200)
      .jpeg({ quality: 80 })
      .toBuffer();
    
    await uploadToS3(outputBuffer);
    await updateDatabase(userId, s3Url);
    
    return { success: true };
  } finally {
    // Explicitly clear references
    file.buffer = null;
    // Force sharp to release its internal cache
    sharp.cache(false);
    sharp.cache(true);
  }
}
```

### Why Traditional Monitoring Missed It

```
REASON 1: Time Scale
┌─────────────────────────────────────────────────────────────────────────────┐
│ Default dashboards show 1-6 hours                                          │
│ Memory grew 100MB/day = 4MB/hour                                           │
│ In 1-hour view: 4MB change looks like noise                               │
│ Need 3-7 day view to see the trend                                         │
└─────────────────────────────────────────────────────────────────────────────┘

REASON 2: No Per-Endpoint Memory Attribution
┌─────────────────────────────────────────────────────────────────────────────┐
│ We only had total memory metrics                                           │
│ Couldn't attribute memory to specific code paths                          │
│ Needed custom metrics per endpoint                                         │
└─────────────────────────────────────────────────────────────────────────────┘

REASON 3: OOM Kills Reset Evidence
┌─────────────────────────────────────────────────────────────────────────────┐
│ After OOM kill, memory returns to baseline                                 │
│ Each restart "hides" the problem                                           │
│ Without long-term trends, looked like random restarts                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Resolution and Prevention

```
IMMEDIATE FIX:
1. Fixed the buffer release bug in code
2. Deployed new version
3. Memory stayed stable at 2GB for 2+ weeks

MONITORING IMPROVEMENTS:
1. Added 7-day memory trend dashboard
2. Created alert: memory growth > 50MB/day sustained for 24h
3. Added custom metrics for buffer allocations per endpoint

PREVENTION:
1. Load testing now runs for 48 hours (was 1 hour)
2. Memory profiling added to CI/CD pipeline
3. Mandatory sharp.cache() cleanup in code review checklist
```

---

## Scenario 3: Kafka Consumer Lag Causing 6-Hour Log Delay

### The Story Setup

"We noticed that logs in Kibana were 6 hours behind real-time. During an incident, we were debugging with 6-hour-old logs - essentially blind. Here's how we diagnosed and fixed it."

### Initial Symptoms

```
OBSERVED IN KIBANA:
┌─────────────────────────────────────────────────────────────────────────────┐
│ Current time: 3:00 PM                                                       │
│ Latest log in Kibana: 9:00 AM (6 hours ago!)                               │
│                                                                             │
│ User Report:                                                                │
│ "I can see my service is throwing errors in real-time logs,                │
│  but Kibana shows nothing from the last 6 hours."                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Investigation Step 1: Check Each Pipeline Component

```
ACTION: Verified each component in order

COMPONENT CHECK:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ 1. Fluentbit → Kafka:                                                      │
│    Metric: fluentbit_output_records_total                                  │
│    Status: ✓ Increasing normally                                           │
│    Conclusion: Logs ARE reaching Kafka                                     │
│                                                                             │
│ 2. Kafka:                                                                   │
│    Metric: kafka_topic_partition_current_offset{topic="logs"}              │
│    Status: ✓ Increasing normally                                           │
│    Conclusion: Kafka IS receiving logs                                     │
│                                                                             │
│ 3. Kafka Consumer Lag:                                                      │
│    Metric: kafka_consumer_group_lag{group="logstash-production"}           │
│    Status: ✗ LAG = 850,000,000 messages!!                                  │
│    Conclusion: Logstash is 850 MILLION messages behind!                    │
│                                                                             │
│ 4. Logstash → Elasticsearch:                                               │
│    Metric: logstash_events_out_total                                       │
│    Status: ✓ Processing, but slowly                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

BOTTLENECK IDENTIFIED: Logstash cannot keep up with log volume.
```

### Investigation Step 2: Why Is Logstash Slow?

```
ACTION: Checked Logstash internal metrics

LOGSTASH PIPELINE METRICS:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ Pipeline: main                                                              │
│                                                                             │
│ events.in:          500,000/minute (incoming from Kafka)                   │
│ events.filtered:    100,000/minute (processed through filters)             │
│ events.out:         100,000/minute (sent to Elasticsearch)                 │
│                                                                             │
│ OBSERVATION:                                                                │
│ Input rate (500K) >> Output rate (100K)                                    │
│ 5:1 ratio = falling further behind every minute!                           │
│                                                                             │
│ Filter durations:                                                           │
│ ┌───────────────────────────────────────────────────────────────────────┐  │
│ │ Filter               │ Avg Duration │ % of Total │ Events/sec        │  │
│ │ ─────────────────────────────────────────────────────────────────── │  │
│ │ grok (json logs)     │ 0.5ms        │ 5%         │ 50,000           │  │
│ │ grok (access logs)   │ 1.2ms        │ 12%        │ 30,000           │  │
│ │ grok (xml logs)      │ 45ms         │ 80%        │ 800 ← BOTTLENECK │  │
│ │ geoip                │ 0.3ms        │ 3%         │ 60,000           │  │
│ └───────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

ROOT CAUSE: XML log parsing is 45ms per event!
One slow filter blocking entire pipeline.
```

### Investigation Step 3: Understanding the XML Problem

```
THE XML GROK PATTERN:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ grok {                                                                      │
│   match => {                                                                │
│     "message" => "<%{DATA:xml_tag}>%{GREEDYDATA:content}</%{DATA}>"        │
│   }                                                                         │
│ }                                                                           │
│                                                                             │
│ PROBLEM:                                                                    │
│ • GREEDYDATA with XML = catastrophic backtracking                          │
│ • Regex engine tries thousands of combinations                             │
│ • Complex XML can take 100ms+ per log line                                 │
│                                                                             │
│ EXAMPLE BAD LOG:                                                            │
│ <response><data><item><name>...</name></item>...100 more items...</data>   │
│                                                                             │
│ Regex backtracking explodes with nested tags!                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Solution Implementation

```
SOLUTION 1: Separate Pipelines by Log Type
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ BEFORE (single pipeline):                                                  │
│                                                                             │
│ Kafka[logs] ──► Logstash ──┬── grok(json)  ──┐                            │
│                            ├── grok(access) ─┤                             │
│                            └── grok(xml) ────┴──► Elasticsearch            │
│                                    ↑                                        │
│                              BLOCKS ALL!                                    │
│                                                                             │
│ AFTER (separate pipelines):                                                │
│                                                                             │
│ Kafka[logs-json] ──► Logstash-JSON ──► ES     (24 nodes, fast)            │
│ Kafka[logs-access] ─► Logstash-Access ► ES    (12 nodes, medium)          │
│ Kafka[logs-xml] ────► Logstash-XML ───► ES    (6 nodes, slow but isolated)│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

CONFIGURATION:

# Fluentbit routing (fluentbit.conf)
[FILTER]
    Name    rewrite_tag
    Match   kube.*
    Rule    $log ^<\?xml  logs-xml  false   # XML logs → separate topic
    Rule    $log ^{       logs-json false   # JSON logs → separate topic
    Rule    $log .*       logs-access true  # Everything else → access

[OUTPUT]
    Name    kafka
    Match   logs-json
    Topic   logs-json

[OUTPUT]
    Name    kafka
    Match   logs-xml
    Topic   logs-xml

[OUTPUT]
    Name    kafka
    Match   logs-access
    Topic   logs-access
```

```
SOLUTION 2: Fixed the XML Grok Pattern
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ BEFORE (catastrophic backtracking):                                        │
│ grok {                                                                      │
│   match => { "message" => "<%{DATA}>%{GREEDYDATA}</%{DATA}>" }             │
│ }                                                                           │
│                                                                             │
│ AFTER (use xml filter instead of grok):                                    │
│ xml {                                                                       │
│   source => "message"                                                       │
│   target => "parsed_xml"                                                    │
│   store_xml => false        # Don't store raw XML                          │
│   force_array => false                                                      │
│ }                                                                           │
│                                                                             │
│ Performance: 45ms → 2ms per event (22x faster!)                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```
SOLUTION 3: Added Consumer Lag Alerting
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # prometheus-rules.yaml                                                    │
│ - alert: KafkaConsumerLagHigh                                              │
│   expr: kafka_consumer_group_lag > 100000                                  │
│   for: 5m                                                                   │
│   labels:                                                                   │
│     severity: warning                                                       │
│   annotations:                                                              │
│     summary: "Kafka consumer lag high on {{ $labels.group }}"              │
│     description: "Consumer group {{ $labels.group }} has {{ $value }}      │
│                   messages lag"                                             │
│                                                                             │
│ - alert: KafkaConsumerLagCritical                                          │
│   expr: kafka_consumer_group_lag > 1000000                                 │
│   for: 5m                                                                   │
│   labels:                                                                   │
│     severity: critical                                                      │
│   annotations:                                                              │
│     summary: "Kafka consumer lag critical - logs delayed!"                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Results

```
BEFORE:
• Single Logstash pipeline processing 100K events/minute
• XML logs blocking entire pipeline
• 6-hour lag during peak times
• Unable to debug real-time issues

AFTER:
• Separate pipelines: JSON (500K/min), Access (200K/min), XML (50K/min)
• No cross-contamination between log types
• Lag reduced from 6 hours to <30 seconds
• XML logs slightly delayed but don't affect others
• Added proactive alerting on consumer lag
```

---

## Scenario 4: Cardinality Explosion Crashing Prometheus

### The Story Setup

"A single deployment brought down our entire metrics system. Prometheus crashed with OOM, and we lost alerting for 2 hours. Here's what happened and how we prevent it now."

### The Incident

```
TIMELINE:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ 10:00 AM - Developer deploys "payment-service" version 2.3.0              │
│ 10:15 AM - Prometheus memory: 64GB → 128GB (limit)                        │
│ 10:16 AM - Prometheus pod OOMKilled                                        │
│ 10:17 AM - All alerts stop firing (no Prometheus = no alerting)           │
│ 10:18 AM - Prometheus restarts, immediately OOMKilled again               │
│ 10:19 AM - Kubernetes gives up, pod in CrashLoopBackOff                   │
│                                                                             │
│ NO ALERTING FOR 2 HOURS while we debugged!                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Investigation

```
ACTION: Checked what changed at 10:00 AM

GIT DIFF for payment-service 2.3.0:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ + // Added for debugging transaction issues                                │
│ + const requestIdLabel = request.headers['x-request-id'];                  │
│ +                                                                           │
│   httpRequestDuration.observe({                                            │
│     method: req.method,                                                     │
│     path: req.path,                                                         │
│     status: res.statusCode,                                                │
│ +   request_id: requestIdLabel    // NEW LABEL!                            │
│   }, duration);                                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

THE PROBLEM:
request_id is UNIQUE for every request!
At 10,000 requests/second = 36 MILLION unique request_ids per hour
Each unique label combination = 1 time series
36 million new time series created in 1 hour!
```

### The Math of Cardinality

```
BEFORE THE CHANGE:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ http_request_duration_seconds                                              │
│                                                                             │
│ Labels:                                                                     │
│ • method: GET, POST, PUT, DELETE (4 values)                               │
│ • path: /api/*, ~50 endpoints (50 values)                                 │
│ • status: 200, 201, 400, 401, 404, 500, 502, 503 (8 values)              │
│                                                                             │
│ Cardinality = 4 × 50 × 8 = 1,600 time series                              │
│                                                                             │
│ Memory per series: ~200 bytes base + samples                              │
│ Total memory: ~1.6MB (negligible)                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

AFTER THE CHANGE:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ http_request_duration_seconds                                              │
│                                                                             │
│ Labels:                                                                     │
│ • method: 4 values                                                         │
│ • path: 50 values                                                          │
│ • status: 8 values                                                         │
│ • request_id: 36,000,000 unique values per hour!                          │
│                                                                             │
│ Cardinality = 4 × 50 × 8 × 36,000,000 = 57,600,000,000 possible series!   │
│                                                                             │
│ In practice: 36M new series per hour actually created                      │
│ Memory: 36M × 200 bytes = 7.2 GB per hour GROWTH                          │
│                                                                             │
│ After 1 hour: 7.2 GB                                                       │
│ After 2 hours: 14.4 GB                                                     │
│ ... until Prometheus OOM at 128 GB limit                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Multi-Layer Prevention Solution

```
LAYER 1: ADMISSION CONTROLLER (Prevent at Deploy Time)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ apiVersion: admissionregistration.k8s.io/v1                                │
│ kind: ValidatingWebhookConfiguration                                       │
│ metadata:                                                                   │
│   name: metrics-cardinality-validator                                      │
│ webhooks:                                                                   │
│   - name: validate-metrics.example.com                                     │
│     rules:                                                                  │
│       - operations: ["CREATE", "UPDATE"]                                   │
│         resources: ["deployments", "statefulsets"]                         │
│     clientConfig:                                                           │
│       service:                                                              │
│         name: cardinality-validator                                        │
│         namespace: monitoring                                               │
│         path: "/validate"                                                  │
│                                                                             │
│ WHAT IT DOES:                                                              │
│ 1. Before any deployment, scrapes /metrics from staging version           │
│ 2. Counts unique values per label                                          │
│ 3. REJECTS deployment if any label has >1000 unique values                │
│ 4. Returns error: "Label 'request_id' has high cardinality"               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LAYER 2: RELABELING (Drop at Scrape Time)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # prometheus.yaml scrape config                                            │
│ metric_relabel_configs:                                                    │
│   # Drop known dangerous labels                                            │
│   - source_labels: [__name__]                                              │
│     regex: '.*'                                                             │
│     action: labeldrop                                                       │
│     regex: 'request_id|trace_id|span_id|session_id|user_id'               │
│                                                                             │
│ WHAT IT DOES:                                                              │
│ Even if code has high-cardinality labels, Prometheus strips them          │
│ at scrape time before storing                                              │
│                                                                             │
│ BEFORE:                                                                     │
│ http_requests{method="GET", request_id="abc123"} 1                        │
│ http_requests{method="GET", request_id="def456"} 1                        │
│                                                                             │
│ AFTER (request_id dropped):                                                │
│ http_requests{method="GET"} 2  (aggregated)                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LAYER 3: ALERTS ON CARDINALITY GROWTH
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ - alert: PrometheusHighCardinality                                         │
│   expr: |                                                                   │
│     prometheus_tsdb_head_series > 55000000                                 │
│   for: 5m                                                                   │
│   labels:                                                                   │
│     severity: warning                                                       │
│   annotations:                                                              │
│     summary: "Prometheus cardinality growing rapidly"                      │
│     description: "Current series: {{ $value }}. Investigate new metrics." │
│                                                                             │
│ - alert: PrometheusCardinalitySpike                                        │
│   expr: |                                                                   │
│     rate(prometheus_tsdb_head_series[10m]) > 10000                         │
│   for: 5m                                                                   │
│   labels:                                                                   │
│     severity: critical                                                      │
│   annotations:                                                              │
│     summary: "Cardinality spiking - possible high-cardinality metric!"    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LAYER 4: TEAM EDUCATION
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ LABELS NEVER TO USE:                                                       │
│ ❌ request_id (unique per request)                                         │
│ ❌ user_id (millions of users)                                             │
│ ❌ trace_id, span_id (unique per trace)                                    │
│ ❌ session_id (unique per session)                                         │
│ ❌ timestamp (infinite values)                                             │
│ ❌ email, username, IP (high cardinality)                                  │
│                                                                             │
│ LABELS OKAY TO USE:                                                        │
│ ✓ method (GET, POST, PUT, DELETE)                                         │
│ ✓ status_code (200, 400, 500, etc.)                                       │
│ ✓ endpoint (bounded set)                                                   │
│ ✓ region (us-east, eu-west, etc.)                                         │
│ ✓ service_name (known set)                                                │
│ ✓ version (bounded set)                                                    │
│                                                                             │
│ RULE OF THUMB:                                                             │
│ If a label can have more than 100 unique values, DON'T use it!            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 5: Secret Leak in Logs (Compliance Emergency)

### The Story Setup

"During a PCI compliance audit, auditors found credit card numbers in Elasticsearch. This was a P0 incident with potential fines in the millions. Here's how we discovered it, contained it, and prevented future leaks."

### The Discovery

```
AUDIT FINDING:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ PCI Auditor Report:                                                         │
│                                                                             │
│ "During our review of log storage, we executed the following query:        │
│                                                                             │
│   Kibana Query: message:*4111*1111*1111*                                   │
│                                                                             │
│   Results: 847 log entries containing what appear to be                    │
│            credit card numbers in plain text.                              │
│                                                                             │
│   Example found:                                                            │
│   'Payment request body: {card_number: 4111111111111111,                   │
│    cvv: 123, expiry: 12/25}'                                               │
│                                                                             │
│   Finding: CRITICAL - PCI DSS Requirement 3.4 violation                    │
│            (Render PAN unreadable wherever stored)"                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Immediate Containment (First 4 Hours)

```
STEP 1: Identify All Affected Indices
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # Elasticsearch query to find affected indices                             │
│ GET _all/_search                                                            │
│ {                                                                           │
│   "query": {                                                                │
│     "regexp": {                                                             │
│       "message": "[0-9]{4}[- ]?[0-9]{4}[- ]?[0-9]{4}[- ]?[0-9]{4}"        │
│     }                                                                       │
│   },                                                                        │
│   "aggs": {                                                                 │
│     "indices": {                                                            │
│       "terms": { "field": "_index" }                                       │
│     }                                                                       │
│   }                                                                         │
│ }                                                                           │
│                                                                             │
│ RESULT: 23 indices over past 90 days contained PAN data                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

STEP 2: Delete Affected Documents (with legal approval)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # After getting legal sign-off on data deletion                            │
│ POST logs-*/_delete_by_query                                               │
│ {                                                                           │
│   "query": {                                                                │
│     "regexp": {                                                             │
│       "message": "[0-9]{4}[- ]?[0-9]{4}[- ]?[0-9]{4}[- ]?[0-9]{4}"        │
│     }                                                                       │
│   }                                                                         │
│ }                                                                           │
│                                                                             │
│ RESULT: Deleted 12,847 documents                                           │
│                                                                             │
│ ALSO: Deleted S3 snapshots containing the data                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

STEP 3: Identify Source of Leak
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ Query: Which services logged PAN data?                                     │
│                                                                             │
│ Service                    Count    Root Cause                             │
│ ─────────────────────────────────────────────────────────────────────     │
│ payment-gateway            8,234    Logger.debug(request.body)            │
│ order-service              3,891    Exception includes request context    │
│ fraud-check                  722    Logging input for ML debugging        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Defense in Depth Solution

```
LAYER 1: FLUENTBIT LUA FILTER (First line of defense)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # fluentbit.conf                                                           │
│ [FILTER]                                                                    │
│     Name    lua                                                             │
│     Match   *                                                               │
│     Script  /fluent-bit/scripts/sanitize.lua                               │
│     Call    sanitize                                                        │
│                                                                             │
│ # sanitize.lua                                                              │
│ function sanitize(tag, timestamp, record)                                  │
│     for key, value in pairs(record) do                                     │
│         if type(value) == "string" then                                    │
│             -- Mask credit card numbers (with or without spaces/dashes)   │
│             record[key] = string.gsub(value,                               │
│                 "%d%d%d%d[%s%-]?%d%d%d%d[%s%-]?%d%d%d%d[%s%-]?%d%d%d%d",   │
│                 "****-****-****-****")                                     │
│                                                                             │
│             -- Mask SSN                                                     │
│             record[key] = string.gsub(value,                               │
│                 "%d%d%d[%s%-]?%d%d[%s%-]?%d%d%d%d",                        │
│                 "***-**-****")                                             │
│                                                                             │
│             -- Mask CVV (3-4 digits labeled as CVV)                        │
│             record[key] = string.gsub(value,                               │
│                 '["\']?cvv["\']?%s*[:=]%s*["\']?%d%d%d%d?["\']?',          │
│                 'cvv: ***')                                                 │
│         end                                                                 │
│     end                                                                     │
│     return 2, timestamp, record  -- 2 = modified record                   │
│ end                                                                         │
│                                                                             │
│ EXAMPLE:                                                                    │
│ INPUT:  "Payment: {card: 4111111111111111, cvv: 123}"                     │
│ OUTPUT: "Payment: {card: ****-****-****-****, cvv: ***}"                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LAYER 2: LOGSTASH FINGERPRINTING (Second line of defense)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # logstash.conf                                                            │
│ filter {                                                                    │
│   # If Fluentbit somehow missed it, Logstash catches it                   │
│   mutate {                                                                  │
│     gsub => [                                                               │
│       "message", "\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}",                │
│       "[REDACTED_PAN]"                                                      │
│     ]                                                                       │
│   }                                                                         │
│                                                                             │
│   # Hash sensitive fields for fraud investigation (can't reverse)          │
│   fingerprint {                                                             │
│     source => ["card_number_last4", "email"]                               │
│     target => "[@metadata][user_fingerprint]"                              │
│     method => "SHA256"                                                      │
│     key => "${FINGERPRINT_SECRET_KEY}"                                     │
│   }                                                                         │
│ }                                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LAYER 3: ELASTICSEARCH INGEST PIPELINE (Third line of defense)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ PUT _ingest/pipeline/pii-redaction                                         │
│ {                                                                           │
│   "description": "Final PII redaction before indexing",                    │
│   "processors": [                                                           │
│     {                                                                       │
│       "gsub": {                                                             │
│         "field": "message",                                                │
│         "pattern": "\\d{4}[\\s-]?\\d{4}[\\s-]?\\d{4}[\\s-]?\\d{4}",       │
│         "replacement": "[PAN_REDACTED]",                                   │
│         "ignore_missing": true                                             │
│       }                                                                     │
│     },                                                                      │
│     {                                                                       │
│       "script": {                                                           │
│         "source": """                                                       │
│           if (ctx.message != null && ctx.message.contains('[PAN_REDACTED]')) {
│             ctx._redaction_applied = true;                                 │
│             ctx._redaction_timestamp = new Date().toString();              │
│           }                                                                 │
│         """                                                                 │
│       }                                                                     │
│     }                                                                       │
│   ]                                                                         │
│ }                                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

LAYER 4: PROACTIVE DETECTION (Alerting on leaks)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ # Elasticsearch Watcher (runs every hour)                                  │
│ PUT _watcher/watch/pii-detection                                           │
│ {                                                                           │
│   "trigger": { "schedule": { "interval": "1h" } },                         │
│   "input": {                                                                │
│     "search": {                                                             │
│       "request": {                                                          │
│         "indices": ["logs-*"],                                             │
│         "body": {                                                           │
│           "query": {                                                        │
│             "bool": {                                                       │
│               "should": [                                                   │
│                 { "regexp": { "message": "[0-9]{16}" } },                  │
│                 { "match": { "message": "card_number" } },                 │
│                 { "match": { "message": "cvv" } }                          │
│               ]                                                             │
│             }                                                               │
│           }                                                                 │
│         }                                                                   │
│       }                                                                     │
│     }                                                                       │
│   },                                                                        │
│   "condition": {                                                            │
│     "compare": { "ctx.payload.hits.total": { "gt": 0 } }                  │
│   },                                                                        │
│   "actions": {                                                              │
│     "notify_security": {                                                    │
│       "slack": {                                                            │
│         "message": "🚨 Potential PII detected in logs!"                   │
│       }                                                                     │
│     }                                                                       │
│   }                                                                         │
│ }                                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Results and Compliance

```
OUTCOME:
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│ ✓ All historical PAN data deleted within 24 hours                         │
│ ✓ 4-layer defense implemented within 1 week                               │
│ ✓ Passed PCI re-audit 3 months later                                      │
│ ✓ Zero PII incidents in subsequent 2 years                                │
│                                                                             │
│ AUDIT REPORT IMPROVEMENT:                                                  │
│ • Before: "Critical finding - PAN stored in clear text"                   │
│ • After: "Satisfactory - Multiple PII controls in place"                  │
│                                                                             │
│ BONUS OUTCOMES:                                                            │
│ • Developers now use structured logging with explicit PII fields          │
│ • Code review checklist includes PII logging check                        │
│ • Automated scanning in CI/CD for logger.debug(request.body) patterns    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference: Debugging Decision Tree

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         INCIDENT DEBUGGING FLOWCHART                        │
│                                                                             │
│                              SYMPTOM DETECTED                               │
│                                    │                                        │
│                    ┌───────────────┼───────────────┐                       │
│                    │               │               │                        │
│                    ▼               ▼               ▼                        │
│              Error Rate      Latency High     Service Down                 │
│                    │               │               │                        │
│                    ▼               ▼               ▼                        │
│              ┌─────────┐    ┌─────────────┐ ┌─────────────┐                │
│              │ Check   │    │ Check Trace │ │ Check Pods  │                │
│              │ Logs    │    │ (Tempo)     │ │ (kubectl)   │                │
│              │(Kibana) │    └─────────────┘ └─────────────┘                │
│              └─────────┘          │               │                        │
│                    │              ▼               ▼                        │
│                    │        Which span     OOMKilled?                      │
│                    │        is slow?       CrashLoop?                      │
│                    │              │               │                        │
│                    ▼              ▼               ▼                        │
│              ┌─────────────────────────────────────────┐                   │
│              │         Check Metrics (Grafana)         │                   │
│              │                                         │                   │
│              │  CPU? Memory? Disk? Network? Queue?    │                   │
│              └─────────────────────────────────────────┘                   │
│                              │                                             │
│                              ▼                                             │
│              ┌─────────────────────────────────────────┐                   │
│              │          Correlate with Changes         │                   │
│              │                                         │                   │
│              │  • Recent deployments (ArgoCD)         │                   │
│              │  • Config changes (Git history)        │                   │
│              │  • Infrastructure changes (Terraform)  │                   │
│              │  • Traffic patterns (unusual spike?)   │                   │
│              └─────────────────────────────────────────┘                   │
│                              │                                             │
│                              ▼                                             │
│                         ROOT CAUSE                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Interview Phrases to Remember

| Scenario | Key Phrase |
|----------|-----------|
| Black Friday | "Traces showed the exact call chain - metrics told us WHERE was slow, traces told us WHY" |
| Memory Leak | "We needed 7-day trends, not 1-hour dashboards - the leak was too slow to see short-term" |
| Kafka Lag | "One slow filter blocked the entire pipeline - we isolated by log type" |
| Cardinality | "One label with unique values per request created 36 million time series in an hour" |
| PII Leak | "Defense in depth - 4 layers of redaction, because any single layer can fail" |
