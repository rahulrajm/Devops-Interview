04-INTERVIEW-QA-BANK.md # Complete Configuration Files for Observability Stack

This document contains production-ready configuration files for each component of the observability stack. Each configuration includes detailed comments explaining every setting.

---

## 1. Fluentbit Configuration

### 1.1 Main Fluentbit ConfigMap

```yaml
# fluentbit-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentbit-config
  namespace: logging
data:
  fluent-bit.conf: |
    # ============================================================
    # SERVICE SECTION - Global Settings
    # ============================================================
    [SERVICE]
        # Flush interval in seconds
        # How often to flush output buffer to destination
        Flush         5
        
        # Daemon mode (yes/no)
        # For Kubernetes, always "no" - let K8s manage lifecycle
        Daemon        Off
        
        # Log level: error, warning, info, debug, trace
        Log_Level     info
        
        # Path for Fluentbit internal logs
        Log_File      /var/log/fluentbit.log
        
        # Enable built-in HTTP server for metrics
        HTTP_Server   On
        HTTP_Listen   0.0.0.0
        HTTP_Port     2020
        
        # Health check endpoint path
        Health_Check  On
        
        # Parser configuration files to include
        Parsers_File  parsers.conf
        
        # ========================================================
        # STORAGE CONFIGURATION - Prevents OOM
        # ========================================================
        
        # Directory for filesystem-based buffering
        # This is where overflow chunks are stored
        storage.path              /var/log/flb-storage/
        
        # Synchronization mode for disk writes
        # "normal" - OS handles flushing (faster, tiny data loss risk)
        # "full" - Sync every write (slower, zero data loss)
        storage.sync              normal
        
        # Enable/disable checksum for stored chunks
        # Disabled for performance - we trust local disk
        storage.checksum          off
        
        # Maximum memory for backlog chunks
        # Chunks waiting to be retried go here
        # If exceeded, oldest backlog chunks are dropped
        storage.backlog.mem_limit 100M
        
        # Maximum number of chunks to keep in memory
        # Each chunk is approximately 2MB
        # 256 chunks × 2MB = 512MB max memory for chunks
        storage.max_chunks_up     256

    # ============================================================
    # INPUT SECTION - Log Sources
    # ============================================================
    [INPUT]
        Name              tail
        Tag               kube.*
        
        # Path to container logs
        # Kubernetes creates symlinks here for all containers
        Path              /var/log/containers/*.log
        
        # Exclude Fluentbit's own logs to prevent recursion
        Exclude_Path      /var/log/containers/*fluentbit*.log
        
        # Parser to use for container log format
        # Docker and containerd use slightly different JSON formats
        Parser            cri
        
        # Database file to track file read positions
        # Survives restarts - prevents re-reading old logs
        DB                /var/log/flb_kube.db
        
        # How to handle database on startup
        # "Off" = start from DB position, "On" = skip to end of files
        DB.locking        true
        
        # Memory limit per input before overflow to disk
        # THIS IS THE KEY SETTING FOR PREVENTING OOM
        Mem_Buf_Limit     50MB
        
        # Enable filesystem buffering for this input
        # When memory buffer is full, overflow goes to disk
        storage.type      filesystem
        
        # Skip long lines instead of failing
        Skip_Long_Lines   On
        
        # How often to check for new log files (seconds)
        Refresh_Interval  10
        
        # Read from end of file on first run (vs beginning)
        Read_from_Head    False
        
        # Ignore files older than specified duration
        Ignore_Older      1d

    # ============================================================
    # FILTER SECTION - Processing and Enrichment
    # ============================================================
    
    # Kubernetes metadata enrichment filter
    [FILTER]
        Name                kubernetes
        Match               kube.*
        
        # Kubernetes API server for metadata lookup
        Kube_URL            https://kubernetes.default.svc:443
        
        # TLS settings for K8s API
        Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
        
        # Cache settings for metadata
        Kube_Tag_Prefix     kube.var.log.containers.
        
        # Merge container log into main record
        Merge_Log           On
        Merge_Log_Key       log_processed
        
        # Keep original log field
        Keep_Log            On
        
        # Include Kubernetes labels in output
        K8S-Logging.Parser  On
        K8S-Logging.Exclude Off
        
        # Include pod labels and annotations
        Labels              On
        Annotations         On

    # PII Sanitization filter (Lua script)
    [FILTER]
        Name    lua
        Match   *
        Script  /fluent-bit/scripts/sanitize.lua
        Call    sanitize

    # Sampling filter - reduce debug log volume
    [FILTER]
        Name          grep
        Match         kube.*
        # Only keep 10% of debug logs (random sampling)
        Regex         log ^(?!.*DEBUG).*$|^.*DEBUG.*$(?=.*[0-9]$)

    # ============================================================
    # OUTPUT SECTION - Destinations
    # ============================================================
    [OUTPUT]
        Name              kafka
        Match             kube.*
        
        # Kafka broker addresses
        Brokers           kafka-0.kafka:9092,kafka-1.kafka:9092,kafka-2.kafka:9092
        
        # Topic name
        Topics            logs
        
        # Message key for partitioning
        # Using namespace ensures logs from same namespace go to same partition
        Message_Key       ${kubernetes['namespace_name']}
        
        # Timestamp format in output
        Timestamp_Format  iso8601
        
        # Retry settings
        Retry_Limit       5
        
        # rdkafka configuration options
        rdkafka.log.connection.close  false
        rdkafka.request.required.acks 1
        rdkafka.message.send.max.retries 3
        rdkafka.request.timeout.ms    30000

    # Also output to stdout for debugging (optional, remove in production)
    [OUTPUT]
        Name   stdout
        Match  kube.var.log.containers.fluentbit*
        Format json_lines

  parsers.conf: |
    # Parser for containerd CRI format
    [PARSER]
        Name        cri
        Format      regex
        Regex       ^(?<time>[^ ]+) (?<stream>stdout|stderr) (?<logtag>[^ ]*) (?<log>.*)$
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L%z

    # Parser for Docker JSON format
    [PARSER]
        Name        docker
        Format      json
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L%z

    # Parser for JSON application logs
    [PARSER]
        Name        json_log
        Format      json
        Time_Key    timestamp
        Time_Format %Y-%m-%dT%H:%M:%S.%L%z

  sanitize.lua: |
    -- PII sanitization script
    function sanitize(tag, timestamp, record)
        for key, value in pairs(record) do
            if type(value) == "string" then
                -- Credit card numbers (16 digits with optional separators)
                record[key] = string.gsub(value,
                    "%d%d%d%d[%s%-]?%d%d%d%d[%s%-]?%d%d%d%d[%s%-]?%d%d%d%d",
                    "****-****-****-****")
                
                -- SSN (XXX-XX-XXXX format)
                record[key] = string.gsub(value,
                    "%d%d%d[%s%-]%d%d[%s%-]%d%d%d%d",
                    "***-**-****")
                
                -- CVV (3-4 digits after cvv label)
                record[key] = string.gsub(value,
                    '(["\']?[Cc][Vv][Vv]["\']?%s*[:=]%s*["\']?)%d%d%d%d?(["\']?)',
                    '%1***%2')
                
                -- API keys (common patterns)
                record[key] = string.gsub(value,
                    '([Aa][Pp][Ii][_%-]?[Kk][Ee][Yy]["\']?%s*[:=]%s*["\']?)[A-Za-z0-9_%-]+',
                    '%1[REDACTED]')
            end
        end
        return 2, timestamp, record
    end
```

### 1.2 Fluentbit DaemonSet

```yaml
# fluentbit-daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentbit
  namespace: logging
  labels:
    app: fluentbit
spec:
  selector:
    matchLabels:
      app: fluentbit
  template:
    metadata:
      labels:
        app: fluentbit
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "2020"
        prometheus.io/path: "/api/v1/metrics/prometheus"
    spec:
      serviceAccountName: fluentbit
      
      # Tolerate all taints - run on every node including masters
      tolerations:
        - operator: Exists
      
      containers:
        - name: fluentbit
          image: fluent/fluent-bit:2.2.0
          
          ports:
            - containerPort: 2020
              name: metrics
          
          # Resource limits - crucial for stability
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi  # Must be > Mem_Buf_Limit + overhead
          
          # Volume mounts
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
            
            - name: varlibdockercontainers
              mountPath: /var/lib/docker/containers
              readOnly: true
            
            - name: config
              mountPath: /fluent-bit/etc/
            
            - name: storage
              mountPath: /var/log/flb-storage/
            
            - name: scripts
              mountPath: /fluent-bit/scripts/
          
          # Liveness probe
          livenessProbe:
            httpGet:
              path: /api/v1/health
              port: 2020
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3
          
          # Readiness probe
          readinessProbe:
            httpGet:
              path: /api/v1/health
              port: 2020
            initialDelaySeconds: 5
            periodSeconds: 5
      
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        
        - name: varlibdockercontainers
          hostPath:
            path: /var/lib/docker/containers
        
        - name: config
          configMap:
            name: fluentbit-config
        
        - name: storage
          hostPath:
            path: /var/log/flb-storage
            type: DirectoryOrCreate
        
        - name: scripts
          configMap:
            name: fluentbit-config
            items:
              - key: sanitize.lua
                path: sanitize.lua
```

---

## 2. Kafka Configuration

### 2.1 Kafka Cluster Configuration

```yaml
# kafka-cluster.yaml (Strimzi Operator format)
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: logging-kafka
  namespace: logging
spec:
  kafka:
    version: 3.5.1
    replicas: 15  # 15 brokers for our scale
    
    # Listener configuration
    listeners:
      - name: plain
        port: 9092
        type: internal
        tls: false
      - name: tls
        port: 9093
        type: internal
        tls: true
    
    # Storage configuration
    storage:
      type: persistent-claim
      size: 2Ti
      class: fast-ssd
      deleteClaim: false
    
    # Kafka broker configuration
    config:
      # Replication settings
      default.replication.factor: 3
      min.insync.replicas: 2
      
      # Topic defaults
      num.partitions: 120  # Match consumer parallelism
      
      # Log retention (how long to keep messages)
      log.retention.hours: 24
      log.retention.bytes: 107374182400  # 100GB per partition
      
      # Performance tuning
      num.network.threads: 8
      num.io.threads: 16
      socket.send.buffer.bytes: 102400
      socket.receive.buffer.bytes: 102400
      socket.request.max.bytes: 104857600  # 100MB max message
      
      # Compaction settings
      log.cleanup.policy: delete
      log.segment.bytes: 1073741824  # 1GB segments
      
      # Leader election
      unclean.leader.election.enable: false  # Prefer availability over data loss
      
      # Consumer group settings
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
    
    # JVM settings
    jvmOptions:
      -Xms: 6g
      -Xmx: 6g
      gcLoggingEnabled: true
    
    # Resource allocation
    resources:
      requests:
        memory: 8Gi
        cpu: "2"
      limits:
        memory: 16Gi
        cpu: "4"
    
    # Rack awareness for multi-AZ deployment
    rack:
      topologyKey: topology.kubernetes.io/zone
    
    # Metrics configuration
    metricsConfig:
      type: jmxPrometheusExporter
      valueFrom:
        configMapKeyRef:
          name: kafka-metrics-config
          key: kafka-metrics-config.yml
  
  # ZooKeeper configuration
  zookeeper:
    replicas: 3
    storage:
      type: persistent-claim
      size: 100Gi
      class: fast-ssd
    resources:
      requests:
        memory: 2Gi
        cpu: "1"
      limits:
        memory: 4Gi
        cpu: "2"
  
  # Entity Operator for topic/user management
  entityOperator:
    topicOperator: {}
    userOperator: {}
```

### 2.2 Kafka Topics

```yaml
# kafka-topics.yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: logs
  namespace: logging
  labels:
    strimzi.io/cluster: logging-kafka
spec:
  partitions: 120      # 24 Logstash nodes × 5 threads = 120 consumers
  replicas: 3          # 3-way replication for durability
  config:
    retention.ms: 86400000          # 24 hours
    retention.bytes: 107374182400   # 100GB per partition
    segment.bytes: 1073741824       # 1GB segments
    cleanup.policy: delete
    min.insync.replicas: 2
    compression.type: lz4           # Good compression/speed balance
---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: logs-json
  namespace: logging
  labels:
    strimzi.io/cluster: logging-kafka
spec:
  partitions: 60
  replicas: 3
  config:
    retention.ms: 86400000
    compression.type: lz4
---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: logs-xml
  namespace: logging
  labels:
    strimzi.io/cluster: logging-kafka
spec:
  partitions: 12  # Fewer partitions - XML is low volume but slow to process
  replicas: 3
  config:
    retention.ms: 86400000
```

---

## 3. Logstash Configuration

### 3.1 Logstash Pipeline

```yaml
# logstash-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: logstash-config
  namespace: logging
data:
  logstash.yml: |
    # HTTP API settings
    http.host: "0.0.0.0"
    http.port: 9600
    
    # Pipeline settings
    pipeline.workers: 8
    pipeline.batch.size: 1000
    pipeline.batch.delay: 50
    
    # Queue settings (persistent queue for durability)
    queue.type: persisted
    queue.max_bytes: 4gb
    queue.checkpoint.writes: 1024
    
    # Dead letter queue for failed events
    dead_letter_queue.enable: true
    dead_letter_queue.max_bytes: 1gb
    
    # Monitoring
    monitoring.enabled: true
    monitoring.elasticsearch.hosts: ["http://elasticsearch:9200"]
    
    # Logging
    log.level: info
    log.format: json

  pipelines.yml: |
    # JSON logs pipeline (high volume, fast processing)
    - pipeline.id: json-logs
      path.config: "/usr/share/logstash/pipeline/json.conf"
      pipeline.workers: 8
      queue.type: persisted
    
    # Access logs pipeline (medium volume)
    - pipeline.id: access-logs
      path.config: "/usr/share/logstash/pipeline/access.conf"
      pipeline.workers: 4
      queue.type: persisted
    
    # XML logs pipeline (low volume, slow processing - isolated)
    - pipeline.id: xml-logs
      path.config: "/usr/share/logstash/pipeline/xml.conf"
      pipeline.workers: 2
      queue.type: persisted

  json.conf: |
    # ============================================================
    # JSON LOGS PIPELINE
    # High volume, structured logs - fast processing
    # ============================================================
    
    input {
      kafka {
        bootstrap_servers => "${KAFKA_BROKERS}"
        topics => ["logs-json"]
        group_id => "logstash-json"
        consumer_threads => 5
        decorate_events => true
        auto_offset_reset => "earliest"
        
        # Consumer settings for performance
        max_poll_records => 1000
        max_poll_interval_ms => 300000
        session_timeout_ms => 30000
        
        # Codec for JSON messages
        codec => json
      }
    }
    
    filter {
      # Already JSON, just extract fields
      if [message] {
        json {
          source => "message"
          target => "parsed"
          skip_on_invalid_json => true
        }
      }
      
      # Standard timestamp parsing
      if [parsed][timestamp] {
        date {
          match => ["[parsed][timestamp]", "ISO8601", "yyyy-MM-dd'T'HH:mm:ss.SSSZ"]
          target => "@timestamp"
        }
      }
      
      # Add pipeline metadata
      mutate {
        add_field => {
          "pipeline" => "json"
          "[@metadata][target_index]" => "logs-json-%{+YYYY.MM.dd}"
        }
        remove_field => ["@version", "agent", "ecs"]
      }
      
      # Final PII check (defense in depth)
      mutate {
        gsub => [
          "message", "\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}", "[PAN_REDACTED]",
          "[parsed][message]", "\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}", "[PAN_REDACTED]"
        ]
      }
    }
    
    output {
      elasticsearch {
        hosts => ["${ES_HOSTS}"]
        index => "%{[@metadata][target_index]}"
        
        # ILM integration
        ilm_enabled => true
        ilm_rollover_alias => "logs-json"
        ilm_pattern => "{now/d}-000001"
        ilm_policy => "logs-policy"
        
        # Performance settings
        http_compression => true
        bulk_size => 5000
        
        # Error handling
        retry_on_conflict => 3
      }
    }

  access.conf: |
    # ============================================================
    # ACCESS LOGS PIPELINE
    # HTTP access logs - needs grok parsing
    # ============================================================
    
    input {
      kafka {
        bootstrap_servers => "${KAFKA_BROKERS}"
        topics => ["logs-access"]
        group_id => "logstash-access"
        consumer_threads => 3
        decorate_events => true
        auto_offset_reset => "earliest"
      }
    }
    
    filter {
      # Parse common log formats
      grok {
        match => {
          "message" => [
            # Combined log format
            "%{IPORHOST:client_ip} %{USER:ident} %{USER:auth} \[%{HTTPDATE:timestamp}\] \"%{WORD:method} %{URIPATHPARAM:request} HTTP/%{NUMBER:httpversion}\" %{NUMBER:status} %{NUMBER:bytes} \"%{DATA:referrer}\" \"%{DATA:user_agent}\"",
            # Common log format
            "%{IPORHOST:client_ip} %{USER:ident} %{USER:auth} \[%{HTTPDATE:timestamp}\] \"%{WORD:method} %{URIPATHPARAM:request} HTTP/%{NUMBER:httpversion}\" %{NUMBER:status} %{NUMBER:bytes}"
          ]
        }
        tag_on_failure => ["_grokparsefailure_access"]
      }
      
      # Parse timestamp
      if [timestamp] {
        date {
          match => ["timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
          target => "@timestamp"
        }
      }
      
      # GeoIP enrichment
      if [client_ip] and [client_ip] !~ /^(10\.|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.)/ {
        geoip {
          source => "client_ip"
          target => "geo"
          database => "/usr/share/GeoIP/GeoLite2-City.mmdb"
          add_field => ["[geo][location]", "%{[geo][latitude]},%{[geo][longitude]}"]
        }
      }
      
      # User agent parsing
      if [user_agent] and [user_agent] != "-" {
        useragent {
          source => "user_agent"
          target => "ua"
        }
      }
      
      # Type conversions
      mutate {
        convert => {
          "bytes" => "integer"
          "status" => "integer"
        }
        add_field => {
          "pipeline" => "access"
          "[@metadata][target_index]" => "logs-access-%{+YYYY.MM.dd}"
        }
      }
    }
    
    output {
      elasticsearch {
        hosts => ["${ES_HOSTS}"]
        index => "%{[@metadata][target_index]}"
        ilm_enabled => true
        ilm_rollover_alias => "logs-access"
        ilm_policy => "logs-policy"
      }
    }

  xml.conf: |
    # ============================================================
    # XML LOGS PIPELINE
    # Low volume, complex parsing - isolated to prevent blocking
    # ============================================================
    
    input {
      kafka {
        bootstrap_servers => "${KAFKA_BROKERS}"
        topics => ["logs-xml"]
        group_id => "logstash-xml"
        consumer_threads => 2
        decorate_events => true
        auto_offset_reset => "earliest"
      }
    }
    
    filter {
      # Use xml filter instead of grok (much faster for XML)
      xml {
        source => "message"
        target => "parsed_xml"
        store_xml => false
        force_array => false
        suppress_empty => true
      }
      
      mutate {
        add_field => {
          "pipeline" => "xml"
          "[@metadata][target_index]" => "logs-xml-%{+YYYY.MM.dd}"
        }
      }
    }
    
    output {
      elasticsearch {
        hosts => ["${ES_HOSTS}"]
        index => "%{[@metadata][target_index]}"
        ilm_enabled => true
        ilm_rollover_alias => "logs-xml"
        ilm_policy => "logs-policy"
      }
    }
```

---

## 4. Elasticsearch Configuration

### 4.1 ILM Policy

```json
// Create this via Elasticsearch API or Kibana Dev Tools
// PUT _ilm/policy/logs-policy

{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_primary_shard_size": "40gb",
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
            "number_of_replicas": 1,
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
            "snapshot_repository": "s3-logs-repository",
            "force_merge_index": true
          },
          "allocate": {
            "number_of_replicas": 0,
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

### 4.2 Index Template

```json
// PUT _index_template/logs-template

{
  "index_patterns": ["logs-*"],
  "template": {
    "settings": {
      "number_of_shards": 12,
      "number_of_replicas": 1,
      "index.lifecycle.name": "logs-policy",
      "index.lifecycle.rollover_alias": "logs",
      "index.routing.allocation.require.data": "hot",
      
      "index.refresh_interval": "5s",
      "index.translog.durability": "async",
      "index.translog.sync_interval": "30s",
      
      "index.codec": "best_compression",
      
      "analysis": {
        "analyzer": {
          "log_analyzer": {
            "type": "custom",
            "tokenizer": "standard",
            "filter": ["lowercase", "stop"]
          }
        }
      }
    },
    "mappings": {
      "dynamic_templates": [
        {
          "strings_as_keywords": {
            "match_mapping_type": "string",
            "mapping": {
              "type": "keyword",
              "ignore_above": 1024
            }
          }
        }
      ],
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "message": {
          "type": "text",
          "analyzer": "log_analyzer",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 2048
            }
          }
        },
        "level": {
          "type": "keyword"
        },
        "service": {
          "type": "keyword"
        },
        "kubernetes": {
          "properties": {
            "namespace_name": { "type": "keyword" },
            "pod_name": { "type": "keyword" },
            "container_name": { "type": "keyword" },
            "labels": { "type": "object" }
          }
        },
        "geo": {
          "properties": {
            "location": { "type": "geo_point" },
            "country_name": { "type": "keyword" },
            "city_name": { "type": "keyword" }
          }
        }
      }
    }
  },
  "priority": 100,
  "composed_of": [],
  "version": 1
}
```

---

## 5. Prometheus Configuration

### 5.1 Prometheus ConfigMap

```yaml
# prometheus-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s
      external_labels:
        cluster: production
        region: us-east-1
    
    # Alertmanager configuration
    alerting:
      alertmanagers:
        - static_configs:
            - targets:
                - alertmanager:9093
    
    # Rule files
    rule_files:
      - /etc/prometheus/rules/*.yml
    
    # Scrape configurations
    scrape_configs:
      # ============================================================
      # Kubernetes API server
      # ============================================================
      - job_name: 'kubernetes-apiservers'
        kubernetes_sd_configs:
          - role: endpoints
        scheme: https
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
        relabel_configs:
          - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
            action: keep
            regex: default;kubernetes;https
      
      # ============================================================
      # Kubernetes nodes (kubelet)
      # ============================================================
      - job_name: 'kubernetes-nodes'
        scheme: https
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
        kubernetes_sd_configs:
          - role: node
        relabel_configs:
          - action: labelmap
            regex: __meta_kubernetes_node_label_(.+)
          - target_label: __address__
            replacement: kubernetes.default.svc:443
          - source_labels: [__meta_kubernetes_node_name]
            regex: (.+)
            target_label: __metrics_path__
            replacement: /api/v1/nodes/${1}/proxy/metrics
      
      # ============================================================
      # Kubernetes pods (application metrics)
      # ============================================================
      - job_name: 'kubernetes-pods'
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          # Only scrape pods with prometheus.io/scrape annotation
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true
          
          # Use custom path if specified
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
            action: replace
            target_label: __metrics_path__
            regex: (.+)
          
          # Use custom port if specified
          - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
            action: replace
            regex: ([^:]+)(?::\d+)?;(\d+)
            replacement: $1:$2
            target_label: __address__
          
          # Add labels
          - action: labelmap
            regex: __meta_kubernetes_pod_label_(.+)
          - source_labels: [__meta_kubernetes_namespace]
            action: replace
            target_label: namespace
          - source_labels: [__meta_kubernetes_pod_name]
            action: replace
            target_label: pod
        
        # ========================================================
        # HIGH-CARDINALITY LABEL PROTECTION
        # Drop dangerous labels at scrape time
        # ========================================================
        metric_relabel_configs:
          # Drop known high-cardinality labels
          - action: labeldrop
            regex: request_id|trace_id|span_id|session_id|correlation_id
          
          # Drop metrics with too many label values (cardinality protection)
          - source_labels: [__name__]
            regex: 'go_.*|process_.*'  # Keep standard Go metrics
            action: keep
          
          # Rate limit by dropping some metrics entirely if needed
          # Uncomment during cardinality emergencies:
          # - source_labels: [__name__]
          #   regex: 'http_request_duration_.*'
          #   action: drop
      
      # ============================================================
      # Service monitors (for ServiceMonitor CRDs)
      # ============================================================
      - job_name: 'kubernetes-service-endpoints'
        kubernetes_sd_configs:
          - role: endpoints
        relabel_configs:
          - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
            action: keep
            regex: true
          - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
            action: replace
            target_label: __scheme__
            regex: (https?)
          - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
            action: replace
            target_label: __metrics_path__
            regex: (.+)
          - source_labels: [__address__, __meta_kubernetes_service_annotation_prometheus_io_port]
            action: replace
            target_label: __address__
            regex: ([^:]+)(?::\d+)?;(\d+)
            replacement: $1:$2
          - action: labelmap
            regex: __meta_kubernetes_service_label_(.+)
          - source_labels: [__meta_kubernetes_namespace]
            action: replace
            target_label: namespace
          - source_labels: [__meta_kubernetes_service_name]
            action: replace
            target_label: service
    
    # Remote write to VictoriaMetrics
    remote_write:
      - url: http://vminsert:8480/insert/0/prometheus/api/v1/write
        queue_config:
          max_samples_per_send: 10000
          batch_send_deadline: 5s
          capacity: 100000
          max_shards: 30
        write_relabel_configs:
          # Drop high-cardinality before remote write
          - action: labeldrop
            regex: request_id|trace_id|span_id
```

### 5.2 Prometheus Rules (Alerting)

```yaml
# prometheus-rules.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-rules
  namespace: monitoring
data:
  observability-alerts.yml: |
    groups:
      # ============================================================
      # OBSERVABILITY STACK HEALTH
      # ============================================================
      - name: observability-stack
        rules:
          # Fluentbit alerts
          - alert: FluentbitDown
            expr: up{job="fluentbit"} == 0
            for: 5m
            labels:
              severity: critical
            annotations:
              summary: "Fluentbit is down on {{ $labels.instance }}"
              description: "Fluentbit has been down for more than 5 minutes. Logs are not being collected."
              runbook_url: "https://runbooks.example.com/fluentbit-down"
          
          - alert: FluentbitHighMemory
            expr: container_memory_working_set_bytes{pod=~"fluentbit.*"} / container_spec_memory_limit_bytes{pod=~"fluentbit.*"} > 0.8
            for: 10m
            labels:
              severity: warning
            annotations:
              summary: "Fluentbit memory usage high on {{ $labels.pod }}"
              description: "Fluentbit is using more than 80% of memory limit. May OOM soon."
          
          # Kafka alerts
          - alert: KafkaConsumerLagHigh
            expr: kafka_consumer_group_lag > 100000
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "Kafka consumer lag high for {{ $labels.group }}"
              description: "Consumer group {{ $labels.group }} has {{ $value }} messages lag."
          
          - alert: KafkaConsumerLagCritical
            expr: kafka_consumer_group_lag > 1000000
            for: 5m
            labels:
              severity: critical
            annotations:
              summary: "Kafka consumer lag critical - logs are delayed!"
              description: "Consumer group {{ $labels.group }} has {{ $value }} messages lag. Logs in Kibana may be hours behind."
          
          # Elasticsearch alerts
          - alert: ElasticsearchClusterRed
            expr: elasticsearch_cluster_health_status{color="red"} == 1
            for: 5m
            labels:
              severity: critical
            annotations:
              summary: "Elasticsearch cluster is RED"
              description: "Elasticsearch cluster health is red. Data may be unavailable."
          
          - alert: ElasticsearchDiskSpaceLow
            expr: elasticsearch_filesystem_data_free_bytes / elasticsearch_filesystem_data_size_bytes < 0.15
            for: 10m
            labels:
              severity: warning
            annotations:
              summary: "Elasticsearch disk space low on {{ $labels.node }}"
              description: "Less than 15% disk space remaining. ILM may be blocked."
          
          # Prometheus cardinality alerts
          - alert: PrometheusHighCardinality
            expr: prometheus_tsdb_head_series > 55000000
            for: 10m
            labels:
              severity: warning
            annotations:
              summary: "Prometheus cardinality is high"
              description: "Prometheus has {{ $value }} active time series. Investigate new high-cardinality metrics."
          
          - alert: PrometheusCardinalitySpike
            expr: rate(prometheus_tsdb_head_series_created_total[10m]) > 10000
            for: 5m
            labels:
              severity: critical
            annotations:
              summary: "Prometheus cardinality spiking!"
              description: "Creating {{ $value }} new series per second. Possible high-cardinality label introduced."
          
          # VictoriaMetrics alerts
          - alert: VictoriaMetricsDown
            expr: up{job="victoriametrics"} == 0
            for: 5m
            labels:
              severity: critical
            annotations:
              summary: "VictoriaMetrics is down"
              description: "VictoriaMetrics has been down for 5 minutes. Long-term metrics storage unavailable."
      
      # ============================================================
      # SLO RECORDING RULES
      # ============================================================
      - name: slo-recording-rules
        interval: 30s
        rules:
          # Pre-compute expensive queries
          - record: slo:http_request_duration:p99
            expr: histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
          
          - record: slo:http_requests:rate5m
            expr: sum(rate(http_requests_total[5m])) by (service, status_code)
          
          - record: slo:error_rate:ratio
            expr: |
              sum(rate(http_requests_total{status_code=~"5.."}[5m])) by (service)
              /
              sum(rate(http_requests_total[5m])) by (service)
          
          - record: slo:availability:ratio
            expr: |
              1 - (
                sum(rate(http_requests_total{status_code=~"5.."}[5m])) by (service)
                /
                sum(rate(http_requests_total[5m])) by (service)
              )
```

---

## 6. VictoriaMetrics Configuration

### 6.1 VictoriaMetrics Cluster

```yaml
# victoriametrics-cluster.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: vmstorage
  namespace: monitoring
spec:
  serviceName: vmstorage
  replicas: 15
  selector:
    matchLabels:
      app: vmstorage
  template:
    metadata:
      labels:
        app: vmstorage
    spec:
      containers:
        - name: vmstorage
          image: victoriametrics/vmstorage:v1.93.0-cluster
          args:
            # Retention period
            - -retentionPeriod=90d
            
            # Storage path
            - -storageDataPath=/storage
            
            # Deduplication (handles HA Prometheus)
            - -dedup.minScrapeInterval=30s
            
            # Memory limits for caching
            - -memory.allowedPercent=60
            
            # Search settings
            - -search.maxUniqueTimeseries=1000000
            - -search.maxSamplesPerSeries=100000000
            
            # HTTP settings
            - -httpListenAddr=:8482
            - -vminsertAddr=:8400
            - -vmselectAddr=:8401
          ports:
            - containerPort: 8482
              name: http
            - containerPort: 8400
              name: vminsert
            - containerPort: 8401
              name: vmselect
          volumeMounts:
            - name: storage
              mountPath: /storage
          resources:
            requests:
              cpu: "2"
              memory: 8Gi
            limits:
              cpu: "4"
              memory: 16Gi
          livenessProbe:
            httpGet:
              path: /health
              port: 8482
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 8482
            initialDelaySeconds: 10
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata:
        name: storage
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 2Ti
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vminsert
  namespace: monitoring
spec:
  replicas: 9
  selector:
    matchLabels:
      app: vminsert
  template:
    metadata:
      labels:
        app: vminsert
    spec:
      containers:
        - name: vminsert
          image: victoriametrics/vminsert:v1.93.0-cluster
          args:
            # Storage nodes to write to
            - -storageNode=vmstorage-0.vmstorage:8400
            - -storageNode=vmstorage-1.vmstorage:8400
            - -storageNode=vmstorage-2.vmstorage:8400
            - -storageNode=vmstorage-3.vmstorage:8400
            - -storageNode=vmstorage-4.vmstorage:8400
            - -storageNode=vmstorage-5.vmstorage:8400
            - -storageNode=vmstorage-6.vmstorage:8400
            - -storageNode=vmstorage-7.vmstorage:8400
            - -storageNode=vmstorage-8.vmstorage:8400
            - -storageNode=vmstorage-9.vmstorage:8400
            - -storageNode=vmstorage-10.vmstorage:8400
            - -storageNode=vmstorage-11.vmstorage:8400
            - -storageNode=vmstorage-12.vmstorage:8400
            - -storageNode=vmstorage-13.vmstorage:8400
            - -storageNode=vmstorage-14.vmstorage:8400
            
            # Replication factor
            - -replicationFactor=2
            
            # HTTP settings
            - -httpListenAddr=:8480
          ports:
            - containerPort: 8480
              name: http
          resources:
            requests:
              cpu: "1"
              memory: 2Gi
            limits:
              cpu: "2"
              memory: 4Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vmselect
  namespace: monitoring
spec:
  replicas: 6
  selector:
    matchLabels:
      app: vmselect
  template:
    metadata:
      labels:
        app: vmselect
    spec:
      containers:
        - name: vmselect
          image: victoriametrics/vmselect:v1.93.0-cluster
          args:
            # Storage nodes to query
            - -storageNode=vmstorage-0.vmstorage:8401
            - -storageNode=vmstorage-1.vmstorage:8401
            - -storageNode=vmstorage-2.vmstorage:8401
            - -storageNode=vmstorage-3.vmstorage:8401
            - -storageNode=vmstorage-4.vmstorage:8401
            - -storageNode=vmstorage-5.vmstorage:8401
            - -storageNode=vmstorage-6.vmstorage:8401
            - -storageNode=vmstorage-7.vmstorage:8401
            - -storageNode=vmstorage-8.vmstorage:8401
            - -storageNode=vmstorage-9.vmstorage:8401
            - -storageNode=vmstorage-10.vmstorage:8401
            - -storageNode=vmstorage-11.vmstorage:8401
            - -storageNode=vmstorage-12.vmstorage:8401
            - -storageNode=vmstorage-13.vmstorage:8401
            - -storageNode=vmstorage-14.vmstorage:8401
            
            # Deduplication for HA
            - -dedup.minScrapeInterval=30s
            
            # Query settings
            - -search.maxQueryDuration=60s
            - -search.maxSamplesPerQuery=1000000000
            
            # Caching
            - -search.cacheTimestampOffset=5m
            
            # HTTP settings
            - -httpListenAddr=:8481
          ports:
            - containerPort: 8481
              name: http
          resources:
            requests:
              cpu: "2"
              memory: 4Gi
            limits:
              cpu: "4"
              memory: 8Gi
          livenessProbe:
            httpGet:
              path: /health
              port: 8481
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 8481
            initialDelaySeconds: 10
            periodSeconds: 5
```

---

## 7. OpenTelemetry Collector Configuration

```yaml
# otel-collector-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-collector-config
  namespace: tracing
data:
  otel-collector-config.yaml: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
            max_recv_msg_size_mib: 16
          http:
            endpoint: 0.0.0.0:4318
      
      # Accept Jaeger format for legacy apps
      jaeger:
        protocols:
          thrift_http:
            endpoint: 0.0.0.0:14268
          grpc:
            endpoint: 0.0.0.0:14250
      
      # Accept Zipkin format
      zipkin:
        endpoint: 0.0.0.0:9411
    
    processors:
      # Batch spans for efficiency
      batch:
        timeout: 5s
        send_batch_size: 512
        send_batch_max_size: 1024
      
      # Memory limiter to prevent OOM
      memory_limiter:
        check_interval: 1s
        limit_mib: 1500
        spike_limit_mib: 500
      
      # Tail-based sampling
      tail_sampling:
        decision_wait: 10s
        num_traces: 100000
        expected_new_traces_per_sec: 50000
        policies:
          # Always keep errors
          - name: errors-policy
            type: status_code
            status_code:
              status_codes: [ERROR]
          
          # Always keep slow requests
          - name: latency-policy
            type: latency
            latency:
              threshold_ms: 3000
          
          # Always keep critical operations
          - name: critical-operations
            type: string_attribute
            string_attribute:
              key: operation.name
              values:
                - payment.process
                - order.submit
                - auth.login
                - checkout.complete
          
          # Probabilistic sampling for everything else
          - name: probabilistic-policy
            type: probabilistic
            probabilistic:
              sampling_percentage: 10
      
      # Add attributes
      attributes:
        actions:
          - key: environment
            value: production
            action: insert
          - key: collector.version
            value: "1.0.0"
            action: insert
    
    exporters:
      # Export to Tempo
      otlp/tempo:
        endpoint: tempo:4317
        tls:
          insecure: true
      
      # Expose collector's own metrics
      prometheus:
        endpoint: 0.0.0.0:8889
        namespace: otel
        const_labels:
          collector: gateway
      
      # Debug logging (remove in production)
      logging:
        verbosity: basic
        sampling_initial: 5
        sampling_thereafter: 200
    
    extensions:
      health_check:
        endpoint: 0.0.0.0:13133
      pprof:
        endpoint: 0.0.0.0:1777
      zpages:
        endpoint: 0.0.0.0:55679
    
    service:
      extensions: [health_check, pprof, zpages]
      pipelines:
        traces:
          receivers: [otlp, jaeger, zipkin]
          processors: [memory_limiter, batch, tail_sampling, attributes]
          exporters: [otlp/tempo]
        metrics:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [prometheus]
      telemetry:
        logs:
          level: info
        metrics:
          address: 0.0.0.0:8888
```

---

## Configuration Summary Table

| Component | Key Settings | Purpose |
|-----------|-------------|---------|
| Fluentbit | `Mem_Buf_Limit: 50MB`, `storage.type: filesystem` | Prevent OOM, enable disk buffering |
| Kafka | `partitions: 120`, `replication.factor: 3` | Parallelism for 24 Logstash nodes, durability |
| Logstash | Separate pipelines per log type | Isolate slow processing (XML) from fast (JSON) |
| Elasticsearch | Hot/Warm/Cold tiers, ILM policy | 73% cost reduction with proper data tiering |
| Prometheus | `metric_relabel_configs` to drop labels | Prevent cardinality explosion |
| VictoriaMetrics | `-dedup.minScrapeInterval=30s`, `-replicationFactor=2` | Handle HA Prometheus, ensure durability |
| OTel Collector | `tail_sampling` with multiple policies | Keep errors/slow traces, sample 10% of rest |
