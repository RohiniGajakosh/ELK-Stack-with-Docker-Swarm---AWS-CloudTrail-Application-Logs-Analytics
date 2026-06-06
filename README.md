# ELK Stack with Docker Swarm - AWS CloudTrail & Application Logs Analytics

A comprehensive Docker Swarm deployment of the **Elasticsearch, Logstash, and Kibana (ELK)** stack configured for ingesting, parsing, and visualizing AWS CloudTrail logs and custom application logs.

## 📋 Project Overview

This project demonstrates an enterprise-grade log aggregation and analysis platform using the ELK Stack deployed on Docker Swarm. It processes logs from multiple sources:

1. **AWS CloudTrail Logs** - AWS API activity and security event logs stored in S3
2. **Custom Application Logs** - Application metrics and event logs in JSON format
3. **Stock Data** - Financial data processing pipeline (CSV to Elasticsearch)

The setup includes pre-configured dashboards, data views, and Logstash pipelines for real-time log processing and analysis.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Docker Swarm Cluster                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │   Elasticsearch  │  │     Kibana       │                │
│  │   (Port 9200)    │  │  (Port 5601)     │                │
│  │   Single Node    │  │  UI & Dashboards │                │
│  │   8GB RAM        │  │   1GB RAM        │                │
│  └──────────────────┘  └──────────────────┘                │
│           ▲                      ▲                          │
│           │                      │                          │
│           └──────────────────────┘                          │
│                      │                                       │
│                      │ (HTTP)                               │
│  ┌──────────────────────────────────────┐                  │
│  │         Logstash                     │                  │
│  │  - CloudTrail S3 Input (120s int.)   │                  │
│  │  - Manual Logs JSON Input            │                  │
│  │  - CSV Stock Data Processing         │                  │
│  │  - Data Transformation & Enrichment  │                  │
│  │         (1GB RAM)                    │                  │
│  └──────────────────────────────────────┘                  │
│     ▲                            ▲                          │
│     │                            │                          │
│  ┌──────────┐              ┌─────────────┐                 │
│  │    AWS   │              │   Manual    │                 │
│  │  S3 Logs │              │    Logs     │                 │
│  │CloudTrail│              │  JSON/CSV   │                 │
│  └──────────┘              └─────────────┘                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
elk/
├── README.md                          # This file
├── docker-compose.yml                 # (Generated from docker-stack.yml)
├── ELK-stack.png                      # Architecture diagram
├── logstashpipeline.png               # Logstash pipeline visualization
├── dashboard.png                      # Kibana dashboard screenshot
├── cloudtrail.png                     # CloudTrail data view
├── cloudtrail-dataviews.png          # CloudTrail data views
│
└── dockersarm/                        # Docker Swarm configuration
    ├── elasticsearch/
    │   ├── docker-stack.yml           # Docker Compose file with service configs
    │   ├── cloudtrail-s3.conf        # Logstash pipeline configuration
    │   │   ├── S3 Input (CloudTrail logs)
    │   │   ├── JSON file Input (manual logs)
    │   │   └── Elasticsearch Output
    │   └── volumes/ (ephemeral)
    │       └── esdata/               # Elasticsearch data persistence
    │
    ├── kibana/
    │   ├── kibana.yml                # Kibana configuration
    │   └── volumes/ (mount point)
    │       └── config/               # Kibana config mount
    │
    └── logstash/
        ├── manual-logs/              # Sample data for testing
        │   ├── dummy-logs.json      # Application logs (50K+ records)
        │   ├── stocks.txt            # Stock market data (CSV)
        │   └── stocks.conf           # Stock CSV pipeline config
        └── volumes/ (ephemeral)
            └── data/                 # Logstash state (sincedb)
```

## 🚀 Quick Start

### Prerequisites

- **Docker Daemon** with Swarm Mode enabled
- **AWS Access** (for CloudTrail S3 logs - optional, demo logs included)
- **Memory**: At least 2.5GB available for the stack
- **Disk Space**: 10GB+ for log data

### Installation & Deployment

1. **Initialize Docker Swarm** (if not already initialized):
   ```bash
   docker swarm init
   ```

2. **Label worker nodes** (required for placement constraints):
   ```bash
   # Label elasticsearch node
   docker node update --label-add role=elasticsearch <node-id>
   
   # Label kibana node
   docker node update --label-add role=kibana <node-id>
   
   # Label logstash node
   docker node update --label-add role=logstash <node-id>
   
   # For single-node swarm, use same node for all:
   docker node ls  # Get node ID
   docker node update --label-add role=elasticsearch <node-id>
   docker node update --label-add role=kibana <node-id>
   docker node update --label-add role=logstash <node-id>
   ```

3. **Deploy the stack**:
   ```bash
   cd dockersarm/elasticsearch
   docker stack deploy -c docker-stack.yml elk
   ```

4. **Verify deployment**:
   ```bash
   docker stack services elk
   docker service logs elk_elasticsearch
   docker service logs elk_kibana
   docker service logs elk_logstash
   ```

5. **Wait for services to be healthy**:
   - Elasticsearch: ~90 seconds to start
   - Kibana: ~180 seconds to start
   - Logstash: Ready after configuration is loaded

### Access the Services

| Service | URL | Credentials |
|---------|-----|-------------|
| **Kibana** | http://localhost:5601 | None (security disabled) |
| **Elasticsearch** | http://localhost:9200 | None (security disabled) |
| **Logstash** | Metrics via Elasticsearch | N/A |

## 🔧 Configuration Details

### Elasticsearch Configuration
- **Version**: 8.12.0
- **Mode**: Single Node (xpack.ml, watcher, monitoring disabled)
- **Memory**: 256MB min / 768MB max (reserved: 384MB)
- **CPU**: 0.25-0.75 cores
- **Storage**: Named volume `esdata` for persistence
- **Security**: Disabled for demo purposes

```yaml
Environment:
  - discovery.type: single-node
  - xpack.security.enabled: false
  - xpack.ml.enabled: false
  - xpack.watcher.enabled: false
```

### Kibana Configuration
- **Version**: 8.12.0
- **Port**: 5601
- **Memory**: 512MB reserved / 1GB limit
- **CPU**: 0.25-1.0 cores
- **Config File**: `/home/ec2-user/kibana/kibana.yml`
- **Features**: Telemetry disabled, CSP rules relaxed for demo

```yaml
Key Settings:
  - server.host: 0.0.0.0
  - elasticsearch.hosts: http://elasticsearch:9200
  - xpack.security.enabled: false
```

### Logstash Configuration
- **Version**: 8.12.0
- **Memory**: 768MB min / 1GB max (reserved: 512MB)
- **CPU**: 0.1-0.5 cores
- **Workers**: 1 (pipeline.workers)
- **Monitoring**: Disabled

#### Logstash Pipelines

**1. CloudTrail S3 Input Pipeline** (`cloudtrail-s3.conf`)
```
Input:
  - S3 bucket: cloudtrail-logs-364868683991-ap-south-1-an
  - Region: ap-south-1
  - Prefix: AWSLogs/364868683991/CloudTrail/
  - Poll Interval: 120 seconds
  - Codec: JSON
  - Tagging: [cloudtrail]

Filter:
  - Split Records array
  - Rename Records field to event
  - Add data_source: "cloudtrail"

Output:
  - Index: cloudtrail-logs-%{+YYYY.MM.dd}
  - Target: http://elasticsearch:9200
```

**2. Manual Logs JSON Pipeline** (from `dummy-logs.json`)
```
Input:
  - File: /usr/share/logstash/manual-logs/dummy-logs.json
  - Start Position: beginning
  - Codec: JSON
  - Tagging: [custom_dashboard]

Filter:
  - Add data_source: "custom_dashboard"

Output:
  - Index: custom-dashboard-logs-%{+YYYY.MM.dd}
  - Target: http://elasticsearch:9200
```

**3. Stock Market Data Pipeline** (`stocks.conf`)
```
Input:
  - Source: stdin / File
  - Format: CSV

Filter:
  - Parse CSV columns: trade_date, stock_symbol, open, high, low, close, volume
  - Type conversion: open/high/low as float, volume as integer
  - Date parsing: YYYYMMdd format

Output:
  - Index: stocks
  - Target: http://10.0.1.25:9200 (needs adjustment for your environment)
```

### Networking
- **Network Driver**: Overlay (for Swarm communication)
- **Service Discovery**: DNS (via service names)
- **Ports**: Published in host mode for direct access

## 📊 Sample Data & Use Cases

### Application Logs Dataset
The included `dummy-logs.json` contains 31+ records with:
- **Services**: auth-service, api-gateway, payment-service, order-service, inventory-service, notification-service, search-service
- **Event Types**: login_attempt, login_failed, payment_success, order_created, stock_check, etc.
- **Log Levels**: info, warning, error
- **Fields**: timestamps, user IDs, HTTP methods, IP addresses, response codes, error details

### CloudTrail Logs
Real AWS API activity logs from S3 (requires AWS credentials):
- API calls and authentication events
- Resource modifications
- Security events
- Access patterns

### Stock Market Data
CSV format with OHLCV (Open, High, Low, Close, Volume) data for stock analysis.

## 🎯 Common Tasks

### 1. Add Custom Dashboard to Kibana
```bash
# Access Kibana at http://localhost:5601
# 1. Create Index Pattern: custom-dashboard-logs-*
# 2. Create visualizations on:
#    - service.name (services overview)
#    - event.action (event types)
#    - log.level (severity distribution)
#    - http.response.status_code (response codes)
# 3. Create Dashboard and add visualizations
```

### 2. Ingest Custom Logs
```bash
# Copy logs to logstash container
docker exec elk_logstash cp /path/to/logs.json /usr/share/logstash/manual-logs/

# Update logstash.conf to include new file input
# Restart logstash service to pick up changes
docker service update --force elk_logstash
```

### 3. Monitor Pipeline Status
```bash
# Check Elasticsearch indices
curl http://localhost:9200/_cat/indices?v

# Check specific index documents
curl http://localhost:9200/custom-dashboard-logs-*/_search?size=5

# View Logstash metrics
curl http://localhost:9200/.logstash-*/_search?size=1
```

### 4. Troubleshooting Logstash
```bash
# View service logs
docker service logs elk_logstash -f

# Check pipeline configuration
docker exec elk_logstash cat /usr/share/logstash/pipeline/logstash.conf

# Validate configuration
docker run --rm docker.elastic.co/logstash/logstash:8.12.0 logstash -f /usr/share/logstash/pipeline/logstash.conf --config.test_and_exit
```

### 5. Scale Services
```bash
# Scale elasticsearch replicas
docker service update --replicas 3 elk_elasticsearch

# Check update progress
docker service ps elk_elasticsearch

# Monitor resource usage
docker stats elk_elasticsearch
```

## 🔐 Security Considerations

⚠️ **Current Setup - Demo/Development Only**

The current configuration has security features disabled:
- ❌ Elasticsearch: No authentication or encryption
- ❌ Kibana: No authentication
- ❌ Logstash: No TLS for S3 or Elasticsearch

### For Production:

1. **Enable X-Pack Security**:
   ```yaml
   environment:
     xpack.security.enabled: 'true'
     xpack.security.enrollment.enabled: 'true'
   ```

2. **Use TLS/SSL**:
   ```yaml
   elasticsearch.ssl.enabled: 'true'
   elasticsearch.ssl.certificate: /path/to/cert.pem
   elasticsearch.ssl.key: /path/to/key.pem
   ```

3. **Add Authentication**:
   - Set strong passwords for elastic user
   - Configure role-based access control (RBAC)
   - Use API keys for service authentication

4. **Network Segmentation**:
   - Use restricted security groups
   - Implement VPN for remote access
   - Block external access to Elasticsearch (port 9200)

5. **Audit Logging**:
   - Enable Elasticsearch audit logs
   - Monitor Kibana access logs
   - Set up alerts for security events

## 📈 Performance & Optimization

### Resource Allocation
| Service | CPU Limit | Memory Limit | Memory Reserved |
|---------|-----------|--------------|-----------------|
| Elasticsearch | 0.75 | 768MB | 384MB |
| Kibana | 1.0 | 1GB | 512MB |
| Logstash | 0.5 | 1GB | 512MB |
| **Total** | **2.25** | **2.768GB** | **1.408GB** |

### Tuning Tips
1. **Elasticsearch**:
   - Increase `Xmx` (max heap) if handling large volumes
   - Monitor `jvm.gc.time` and `jvm.gc.count`
   - Add data nodes for horizontal scaling

2. **Logstash**:
   - Adjust `pipeline.workers` based on CPU cores
   - Increase `pipeline.batch.size` for better throughput
   - Monitor input queue depth

3. **Kibana**:
   - Adjust `server.requestTimeout` for slow queries
   - Enable caching for frequently used visualizations
   - Use auto-refresh intervals wisely

## 🔄 Backup & Recovery

### Backup Elasticsearch Data
```bash
# Create snapshot repository
curl -X PUT "localhost:9200/_snapshot/my_backup" -H 'Content-Type: application/json' -d '{
  "type": "fs",
  "settings": {
    "location": "/usr/share/elasticsearch/backup"
  }
}'

# Take snapshot
curl -X PUT "localhost:9200/_snapshot/my_backup/snap-001?wait_for_completion=true"
```

### Restore from Backup
```bash
# Close indices
curl -X POST "localhost:9200/custom-dashboard-logs-*/_close"

# Restore snapshot
curl -X POST "localhost:9200/_snapshot/my_backup/snap-001/_restore"

# Reopen indices
curl -X POST "localhost:9200/custom-dashboard-logs-*/_open"
```

## 🛠️ Maintenance & Monitoring

### Daily Operations
1. Check service health:
   ```bash
   docker stack services elk
   docker service ps elk_elasticsearch
   ```

2. Monitor disk usage:
   ```bash
   docker exec elk_elasticsearch curl -s http://localhost:9200/_cat/nodes?h=name,disk.used_percent,disk.avail
   ```

3. Review logs:
   ```bash
   docker service logs elk_elasticsearch -n 100
   docker service logs elk_logstash -n 100
   ```

### Maintenance Tasks
- **Weekly**: Verify backups, check index sizes
- **Monthly**: Review and optimize slow queries, analyze disk growth
- **Quarterly**: Capacity planning, performance tuning
- **Annually**: Major version upgrades, security audits

## 🚨 Troubleshooting

### Issue: Kibana showing "Elasticsearch is still initializing"
```bash
# Wait 180 seconds for Kibana to initialize
# Or force restart:
docker service update --force elk_kibana

# Check Elasticsearch health:
curl http://localhost:9200/_cluster/health
```

### Issue: Logstash not ingesting logs
```bash
# Check if config is loaded:
docker service logs elk_logstash | grep "Pipeline"

# Verify file permissions:
docker exec elk_logstash ls -l /usr/share/logstash/manual-logs/

# Check pipeline syntax:
docker exec elk_logstash logstash -f /usr/share/logstash/pipeline/logstash.conf --config.test_and_exit
```

### Issue: Out of Memory errors
```bash
# Check current memory usage:
docker stats

# Increase memory limits in docker-stack.yml:
# Change resources.limits.memory values

# Reapply stack:
docker stack deploy -c docker-stack.yml elk
```

### Issue: S3 CloudTrail logs not being ingested
```bash
# Verify AWS credentials in environment:
docker exec elk_logstash env | grep AWS

# Check CloudTrail bucket access:
aws s3 ls s3://cloudtrail-logs-364868683991-ap-south-1-an/AWSLogs/

# Check sincedb file:
docker exec elk_logstash cat /usr/share/logstash/data/sincedb
```

## 📚 Additional Resources

### Elasticsearch Documentation
- Official Docs: https://www.elastic.co/guide/en/elasticsearch/reference/8.12/
- Query DSL: https://www.elastic.co/guide/en/elasticsearch/reference/8.12/query-dsl.html

### Logstash Documentation
- Official Docs: https://www.elastic.co/guide/en/logstash/8.12/
- Filter Plugins: https://www.elastic.co/guide/en/logstash/8.12/filter-plugins.html
- Output Plugins: https://www.elastic.co/guide/en/logstash/8.12/output-plugins.html

### Kibana Documentation
- Official Docs: https://www.elastic.co/guide/en/kibana/8.12/
- Dashboard Guide: https://www.elastic.co/guide/en/kibana/8.12/dashboard.html

### Docker Swarm Resources
- Docker Swarm Docs: https://docs.docker.com/engine/swarm/
- Overlay Networks: https://docs.docker.com/engine/swarm/networking/

## 📝 License & Credits

This project is a learning/demo implementation of the ELK Stack with Docker Swarm. It's based on:
- Elasticsearch, Logstash, Kibana by Elastic
- Docker Swarm orchestration
- AWS CloudTrail log ingestion patterns
- Microservices log aggregation best practices

## 🤝 Contributing

To improve this project:
1. Create configuration templates for production deployments
2. Add Prometheus metrics for monitoring
3. Implement log rotation and retention policies
4. Add example Kubernetes manifests
5. Create Terraform/CloudFormation templates for AWS deployment

## ❓ FAQ

**Q: Can I run this on a single machine?**
A: Yes! Just label the same node with all three roles (elasticsearch, kibana, logstash).

**Q: How do I add more CloudTrail buckets?**
A: Add multiple S3 input blocks in `cloudtrail-s3.conf` with different prefixes.

**Q: Can I use this with a local Kafka cluster?**
A: Yes! Add Kafka input plugin to Logstash pipeline.

**Q: How do I export dashboards?**
A: In Kibana, use Saved Objects > Export to save as NDJSON.

**Q: What's the retention policy for logs?**
A: By default, logs persist as long as disk space allows. Set up Index Lifecycle Management (ILM) for auto-deletion.

---

**Last Updated**: March 2026
**ELK Stack Version**: 8.12.0
**Docker Version**: 20.10+
