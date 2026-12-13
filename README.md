# Smart Transportation System - Enhanced Production-Ready Prototype

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌──────────────┐    ┌─────────────────┐
│   Vehicle Edge  │───▶│ MQTT Broker  │───▶│ Stream Process  │
│ (OBU/Simulator) │    │  (Enhanced)  │    │  (Validation)   │
└─────────────────┘    └──────────────┘    └─────────────────┘
                                                     │
┌─────────────────┐    ┌──────────────┐    ┌─────────────────┐
│   Blockchain    │◀───│  API Gateway │◀───│   Data Layer    │
│ (Enhanced Toll) │    │ (Auth+WebSkt)│    │ (Postgres/TS)   │
└─────────────────┘    └──────────────┘    └─────────────────┘
                                │
                       ┌─────────────────┐
                       │   ML Services   │
                       │ (Enhanced API)  │
                       └─────────────────┘
```

## 🚀 Quick Start

### One-Command Launch (Recommended)
```bash
# Start the complete system with demo data
python start_enhanced_prototype.py --demo
```

### Manual Setup
1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Start Individual Services**:
   ```bash
   # Core infrastructure
   redis-server --port 6379
   mosquitto -c config/mosquitto.conf
   
   # Application services
   python blockchain/enhanced_blockchain_service.py
   python stream_processor/processor.py
   python ml_services/enhanced_ml_api.py
   python api_server/app.py
   python api_server/websocket_manager.py
   ```

3. **Access Interfaces**:
   - **Real-time Dashboard**: `dashboard/realtime_enhanced_dashboard.html`
   - **API Documentation**: `http://localhost:5002/docs`
   - **System Health**: `http://localhost:5000/health`

## 🎯 Key Features Implemented

### ✅ Telemetry Validation & Flow Control
- **Enhanced JSON Schema**: Comprehensive telemetry validation
- **Dead Letter Queue**: Invalid messages routed to DLQ for analysis
- **Map Matching**: GPS coordinates matched to road segments
- **Data Enrichment**: Speed limits, geofencing, derived metrics
- **Business Rules**: Realistic validation (speed vs acceleration correlation)

### ✅ ML Training & Serving
- **Baseline Model**: RandomForest for harsh driving detection
- **Model Versioning**: Automated model versioning and metadata
- **Enhanced API**: FastAPI with batch predictions, health checks
- **Fallback System**: Heuristic predictions when ML models fail
- **Comprehensive Testing**: Unit tests for all ML components

### ✅ API Security & Device Authentication
- **Multi-Auth Support**: JWT tokens, API keys, certificate-based auth
- **Role-Based Access**: Admin, operator, viewer roles with permissions
- **Rate Limiting**: Per-user/device rate limiting with Redis
- **Security Headers**: CORS, authentication middleware
- **Environment Variables**: All secrets externalized

### ✅ Dashboard Real-Time Streaming
- **WebSocket Integration**: Real-time telemetry, events, predictions
- **Interactive Maps**: Live vehicle tracking with Leaflet
- **Live Charts**: Speed distribution, risk predictions, system metrics
- **Subscription Management**: Filter by device, stream type
- **Authentication**: Secure WebSocket connections with JWT

### ✅ Blockchain Tolling Integration
- **Enhanced Smart Contracts**: Comprehensive toll management
- **Transaction Monitoring**: Real-time transaction status tracking
- **Error Handling**: Retry logic, timeout handling, failure recovery
- **Gas Optimization**: Efficient contract interactions
- **Balance Management**: Vehicle balance deposits and withdrawals

### ✅ Monitoring & Observability
- **Prometheus Metrics**: Comprehensive system metrics collection
- **Grafana Dashboards**: Pre-configured monitoring dashboards
- **Alert Rules**: Critical, warning, and info-level alerts
- **Health Checks**: Service health monitoring and reporting
- **Performance Tracking**: Latency, throughput, error rates

## 🧪 Demo Scenarios

### Automated Demo
```bash
# Run complete demo with multiple vehicles
python start_enhanced_prototype.py --demo

# Generate specific scenarios
python tools/enhanced_demo_data_generator.py --vehicles 10 --scenario aggressive --duration 5
```

### Manual Testing
```bash
# Test ML predictions
curl -X POST http://localhost:5002/predict \
  -H "Content-Type: application/json" \
  -d '{"deviceId":"TEST_001","speed":85,"accel_x":8.5,"accel_y":3.2,"accel_z":9.8}'

# Test toll charging
curl -X POST http://localhost:5000/toll/charge \
  -H "Content-Type: application/json" \
  -d '{"device_id":"TEST_001","gantry_id":"GANTRY_001","location":{"lat":20.2961,"lon":85.8245}}'
```

## 📊 System Components

| Component | Port | Description | Health Check |
|-----------|------|-------------|-------------|
| **API Server** | 5000 | Main REST API with WebSocket | `/health` |
| **WebSocket Manager** | 5001 | Real-time streaming | `/health` |
| **ML Services** | 5002 | Enhanced ML API | `/health`, `/docs` |
| **Blockchain Service** | 5003 | Smart contract interface | `/health` |
| **Stream Processor** | 5004 | Telemetry validation | `/health` |
| **Redis** | 6379 | Cache and rate limiting | - |
| **MQTT Broker** | 1883 | Message broker | - |
| **PostgreSQL** | 5432 | Primary database | - |

## 🔧 Development Commands

```bash
# Run tests
python -m pytest tests/ -v

# Train ML model
python ml/training/train_baseline_harsh_driving.py

# Generate demo data
python tools/enhanced_demo_data_generator.py --vehicles 5 --duration 10

# Check system health
curl http://localhost:5000/health
curl http://localhost:5002/health
curl http://localhost:5003/health

# View metrics
curl http://localhost:5000/metrics
curl http://localhost:5002/metrics
```

## 📈 Monitoring

### Grafana Dashboard
- Import: `ops/grafana_dashboards/comprehensive_transport_dashboard.json`
- Metrics: API performance, ML predictions, blockchain transactions
- Alerts: System health, error rates, resource usage

### Prometheus Alerts
- Configuration: `ops/prometheus_enhanced_alerts.yml`
- Coverage: Critical system failures, performance degradation, security events

## 🧪 Testing

```bash
# Unit tests
python -m pytest tests/unit/ -v

# Integration tests
python -m pytest tests/integration/ -v

# Specific component tests
python -m pytest tests/unit/test_enhanced_telemetry_validation.py -v
python -m pytest tests/unit/test_enhanced_ml_inference.py -v
python -m pytest tests/unit/test_enhanced_blockchain_integration.py -v
```

## 🔒 Security Features

- **Authentication**: JWT, API keys, client certificates
- **Authorization**: Role-based access control (RBAC)
- **Rate Limiting**: Per-user/device request throttling
- **Input Validation**: Comprehensive schema validation
- **Secrets Management**: Environment variable configuration
- **HTTPS Ready**: SSL/TLS support for production

## 🚀 Production Deployment

### Docker Deployment
```bash
# Build images
docker-compose -f docker-compose.enhanced.yml build

# Start services
docker-compose -f docker-compose.enhanced.yml up -d
```

### Kubernetes Deployment
```bash
# Deploy to Kubernetes
kubectl apply -f infra/k8s/

# Check status
kubectl get pods -n transport-system
```

## 📚 API Documentation

- **ML Services**: http://localhost:5002/docs (FastAPI auto-generated)
- **Main API**: Available via OpenAPI spec in `openapi/api.yaml`
- **WebSocket Events**: Documented in `api_server/websocket_manager.py`

## 🎯 Demo Flow

1. **System Startup**: All services start with health monitoring
2. **Vehicle Simulation**: Multiple vehicles generate realistic telemetry
3. **Real-time Processing**: Stream validation, ML predictions, map matching
4. **Dashboard Updates**: Live vehicle tracking, risk alerts, system metrics
5. **Toll Events**: Automatic toll detection and blockchain transactions
6. **Monitoring**: Grafana dashboards show system performance

## 🔍 Troubleshooting

### Common Issues
- **Port Conflicts**: Check if ports 5000-5004, 6379, 1883 are available
- **Dependencies**: Ensure all Python packages are installed
- **Services**: Verify Redis and MQTT broker are running
- **Permissions**: Check file permissions for database and logs

### Logs
```bash
# Service logs
tail -f logs/api_server.log
tail -f logs/ml_services.log
tail -f logs/blockchain.log

# System status
python start_enhanced_prototype.py --status
```

## 📄 License

MIT License - See LICENSE file for details

## December 2026 documentation notes

One docs-only improvement per PR during December 2026:

- [API server app — operations handbook](docs/dec-2026-notes/001-api-server-app-operations-handbook.md) (2026-11-01)
- [Authentication — operations handbook](docs/dec-2026-notes/002-authentication-operations-handbook.md) (2026-11-01)
- [Database layer — operations handbook](docs/dec-2026-notes/003-database-layer-operations-handbook.md) (2026-11-02)
- [GraphQL API — operations handbook](docs/dec-2026-notes/004-graphql-api-operations-handbook.md) (2026-11-02)
- [WebSocket manager — operations handbook](docs/dec-2026-notes/005-websocket-manager-operations-handbook.md) (2026-11-03)
- [Blockchain service — operations handbook](docs/dec-2026-notes/006-blockchain-service-operations-handbook.md) (2026-11-03)
- [Driver scoring service — operations handbook](docs/dec-2026-notes/007-driver-scoring-service-operations-handbook.md) (2026-11-03)
- [ML API service — operations handbook](docs/dec-2026-notes/008-ml-api-service-operations-handbook.md) (2026-11-04)
- [Model manager — operations handbook](docs/dec-2026-notes/009-model-manager-operations-handbook.md) (2026-11-04)
- [ML training pipeline — operations handbook](docs/dec-2026-notes/010-ml-training-pipeline-operations-handbook.md) (2026-11-05)
- [Stream processor — operations handbook](docs/dec-2026-notes/011-stream-processor-operations-handbook.md) (2026-11-05)
- [Telemetry validator — operations handbook](docs/dec-2026-notes/012-telemetry-validator-operations-handbook.md) (2026-11-06)
- [Device simulator — operations handbook](docs/dec-2026-notes/013-device-simulator-operations-handbook.md) (2026-11-06)
- [Frontend API service — operations handbook](docs/dec-2026-notes/014-frontend-api-service-operations-handbook.md) (2026-11-06)
- [Frontend app — operations handbook](docs/dec-2026-notes/015-frontend-app-operations-handbook.md) (2026-11-07)
- [Enhanced authentication — operations handbook](docs/dec-2026-notes/016-enhanced-authentication-operations-handbook.md) (2026-11-07)
- [Metrics collector — operations handbook](docs/dec-2026-notes/017-metrics-collector-operations-handbook.md) (2026-11-08)
- [Security scanner tool — operations handbook](docs/dec-2026-notes/018-security-scanner-tool-operations-handbook.md) (2026-11-08)
- [Stream processor integration tests — operations handbook](docs/dec-2026-notes/019-stream-processor-integration-tests-operations-handbook.md) (2026-11-09)
- [ML inference unit tests — operations handbook](docs/dec-2026-notes/020-ml-inference-unit-tests-operations-handbook.md) (2026-11-09)
- [API server app — troubleshooting guide](docs/dec-2026-notes/021-api-server-app-troubleshooting-guide.md) (2026-11-09)
- [Authentication — troubleshooting guide](docs/dec-2026-notes/022-authentication-troubleshooting-guide.md) (2026-11-10)
- [Database layer — troubleshooting guide](docs/dec-2026-notes/023-database-layer-troubleshooting-guide.md) (2026-11-10)
- [GraphQL API — troubleshooting guide](docs/dec-2026-notes/024-graphql-api-troubleshooting-guide.md) (2026-11-11)
- [WebSocket manager — troubleshooting guide](docs/dec-2026-notes/025-websocket-manager-troubleshooting-guide.md) (2026-11-11)
- [Blockchain service — troubleshooting guide](docs/dec-2026-notes/026-blockchain-service-troubleshooting-guide.md) (2026-11-11)
- [Driver scoring service — troubleshooting guide](docs/dec-2026-notes/027-driver-scoring-service-troubleshooting-guide.md) (2026-11-12)
- [ML API service — troubleshooting guide](docs/dec-2026-notes/028-ml-api-service-troubleshooting-guide.md) (2026-11-12)
- [Model manager — troubleshooting guide](docs/dec-2026-notes/029-model-manager-troubleshooting-guide.md) (2026-11-13)
- [ML training pipeline — troubleshooting guide](docs/dec-2026-notes/030-ml-training-pipeline-troubleshooting-guide.md) (2026-11-13)
- [Stream processor — troubleshooting guide](docs/dec-2026-notes/031-stream-processor-troubleshooting-guide.md) (2026-11-14)
- [Telemetry validator — troubleshooting guide](docs/dec-2026-notes/032-telemetry-validator-troubleshooting-guide.md) (2026-11-14)
- [Device simulator — troubleshooting guide](docs/dec-2026-notes/033-device-simulator-troubleshooting-guide.md) (2026-11-14)
- [Frontend API service — troubleshooting guide](docs/dec-2026-notes/034-frontend-api-service-troubleshooting-guide.md) (2026-11-15)
- [Frontend app — troubleshooting guide](docs/dec-2026-notes/035-frontend-app-troubleshooting-guide.md) (2026-11-15)
- [Enhanced authentication — troubleshooting guide](docs/dec-2026-notes/036-enhanced-authentication-troubleshooting-guide.md) (2026-11-16)
- [Metrics collector — troubleshooting guide](docs/dec-2026-notes/037-metrics-collector-troubleshooting-guide.md) (2026-11-16)
- [Security scanner tool — troubleshooting guide](docs/dec-2026-notes/038-security-scanner-tool-troubleshooting-guide.md) (2026-11-17)
- [Stream processor integration tests — troubleshooting guide](docs/dec-2026-notes/039-stream-processor-integration-tests-troubleshooting-guide.md) (2026-11-17)
- [ML inference unit tests — troubleshooting guide](docs/dec-2026-notes/040-ml-inference-unit-tests-troubleshooting-guide.md) (2026-11-17)
- [API server app — accessibility checklist](docs/dec-2026-notes/041-api-server-app-accessibility-checklist.md) (2026-11-18)
- [Authentication — accessibility checklist](docs/dec-2026-notes/042-authentication-accessibility-checklist.md) (2026-11-18)
- [Database layer — accessibility checklist](docs/dec-2026-notes/043-database-layer-accessibility-checklist.md) (2026-11-19)
- [GraphQL API — accessibility checklist](docs/dec-2026-notes/044-graphql-api-accessibility-checklist.md) (2026-11-19)
- [WebSocket manager — accessibility checklist](docs/dec-2026-notes/045-websocket-manager-accessibility-checklist.md) (2026-11-20)
- [Blockchain service — accessibility checklist](docs/dec-2026-notes/046-blockchain-service-accessibility-checklist.md) (2026-11-20)
- [Driver scoring service — accessibility checklist](docs/dec-2026-notes/047-driver-scoring-service-accessibility-checklist.md) (2026-11-20)
- [ML API service — accessibility checklist](docs/dec-2026-notes/048-ml-api-service-accessibility-checklist.md) (2026-11-21)
- [Model manager — accessibility checklist](docs/dec-2026-notes/049-model-manager-accessibility-checklist.md) (2026-11-21)
- [ML training pipeline — accessibility checklist](docs/dec-2026-notes/050-ml-training-pipeline-accessibility-checklist.md) (2026-11-22)
- [Stream processor — accessibility checklist](docs/dec-2026-notes/051-stream-processor-accessibility-checklist.md) (2026-11-22)
- [Telemetry validator — accessibility checklist](docs/dec-2026-notes/052-telemetry-validator-accessibility-checklist.md) (2026-11-23)
- [Device simulator — accessibility checklist](docs/dec-2026-notes/053-device-simulator-accessibility-checklist.md) (2026-11-23)
- [Frontend API service — accessibility checklist](docs/dec-2026-notes/054-frontend-api-service-accessibility-checklist.md) (2026-11-23)
- [Frontend app — accessibility checklist](docs/dec-2026-notes/055-frontend-app-accessibility-checklist.md) (2026-11-24)
- [Enhanced authentication — accessibility checklist](docs/dec-2026-notes/056-enhanced-authentication-accessibility-checklist.md) (2026-11-24)
- [Metrics collector — accessibility checklist](docs/dec-2026-notes/057-metrics-collector-accessibility-checklist.md) (2026-11-25)
- [Security scanner tool — accessibility checklist](docs/dec-2026-notes/058-security-scanner-tool-accessibility-checklist.md) (2026-11-25)
- [Stream processor integration tests — accessibility checklist](docs/dec-2026-notes/059-stream-processor-integration-tests-accessibility-checklist.md) (2026-11-25)
- [ML inference unit tests — accessibility checklist](docs/dec-2026-notes/060-ml-inference-unit-tests-accessibility-checklist.md) (2026-11-26)
- [API server app — testing notes](docs/dec-2026-notes/061-api-server-app-testing-notes.md) (2026-11-26)
- [Authentication — testing notes](docs/dec-2026-notes/062-authentication-testing-notes.md) (2026-11-27)
- [Database layer — testing notes](docs/dec-2026-notes/063-database-layer-testing-notes.md) (2026-11-27)
- [GraphQL API — testing notes](docs/dec-2026-notes/064-graphql-api-testing-notes.md) (2026-11-28)
- [WebSocket manager — testing notes](docs/dec-2026-notes/065-websocket-manager-testing-notes.md) (2026-11-28)
- [Blockchain service — testing notes](docs/dec-2026-notes/066-blockchain-service-testing-notes.md) (2026-11-28)
- [Driver scoring service — testing notes](docs/dec-2026-notes/067-driver-scoring-service-testing-notes.md) (2026-11-29)
- [ML API service — testing notes](docs/dec-2026-notes/068-ml-api-service-testing-notes.md) (2026-11-29)
- [Model manager — testing notes](docs/dec-2026-notes/069-model-manager-testing-notes.md) (2026-11-30)
- [ML training pipeline — testing notes](docs/dec-2026-notes/070-ml-training-pipeline-testing-notes.md) (2026-11-30)
- [Stream processor — testing notes](docs/dec-2026-notes/071-stream-processor-testing-notes.md) (2026-12-01)
- [Telemetry validator — testing notes](docs/dec-2026-notes/072-telemetry-validator-testing-notes.md) (2026-12-01)
- [Device simulator — testing notes](docs/dec-2026-notes/073-device-simulator-testing-notes.md) (2026-12-01)
- [Frontend API service — testing notes](docs/dec-2026-notes/074-frontend-api-service-testing-notes.md) (2026-12-02)
- [Frontend app — testing notes](docs/dec-2026-notes/075-frontend-app-testing-notes.md) (2026-12-02)
- [Enhanced authentication — testing notes](docs/dec-2026-notes/076-enhanced-authentication-testing-notes.md) (2026-12-03)
- [Metrics collector — testing notes](docs/dec-2026-notes/077-metrics-collector-testing-notes.md) (2026-12-03)
- [Security scanner tool — testing notes](docs/dec-2026-notes/078-security-scanner-tool-testing-notes.md) (2026-12-04)
- [Stream processor integration tests — testing notes](docs/dec-2026-notes/079-stream-processor-integration-tests-testing-notes.md) (2026-12-04)
- [ML inference unit tests — testing notes](docs/dec-2026-notes/080-ml-inference-unit-tests-testing-notes.md) (2026-12-04)
- [API server app — maintenance checklist](docs/dec-2026-notes/081-api-server-app-maintenance-checklist.md) (2026-12-05)
- [Authentication — maintenance checklist](docs/dec-2026-notes/082-authentication-maintenance-checklist.md) (2026-12-05)
- [Database layer — maintenance checklist](docs/dec-2026-notes/083-database-layer-maintenance-checklist.md) (2026-12-06)
- [GraphQL API — maintenance checklist](docs/dec-2026-notes/084-graphql-api-maintenance-checklist.md) (2026-12-06)
- [WebSocket manager — maintenance checklist](docs/dec-2026-notes/085-websocket-manager-maintenance-checklist.md) (2026-12-07)
- [Blockchain service — maintenance checklist](docs/dec-2026-notes/086-blockchain-service-maintenance-checklist.md) (2026-12-07)
- [Driver scoring service — maintenance checklist](docs/dec-2026-notes/087-driver-scoring-service-maintenance-checklist.md) (2026-12-07)
- [ML API service — maintenance checklist](docs/dec-2026-notes/088-ml-api-service-maintenance-checklist.md) (2026-12-08)
- [Model manager — maintenance checklist](docs/dec-2026-notes/089-model-manager-maintenance-checklist.md) (2026-12-08)
- [ML training pipeline — maintenance checklist](docs/dec-2026-notes/090-ml-training-pipeline-maintenance-checklist.md) (2026-12-09)
- [Stream processor — maintenance checklist](docs/dec-2026-notes/091-stream-processor-maintenance-checklist.md) (2026-12-09)
- [Telemetry validator — maintenance checklist](docs/dec-2026-notes/092-telemetry-validator-maintenance-checklist.md) (2026-12-09)
- [Device simulator — maintenance checklist](docs/dec-2026-notes/093-device-simulator-maintenance-checklist.md) (2026-12-10)
- [Frontend API service — maintenance checklist](docs/dec-2026-notes/094-frontend-api-service-maintenance-checklist.md) (2026-12-10)
- [Frontend app — maintenance checklist](docs/dec-2026-notes/095-frontend-app-maintenance-checklist.md) (2026-12-11)
- [Enhanced authentication — maintenance checklist](docs/dec-2026-notes/096-enhanced-authentication-maintenance-checklist.md) (2026-12-11)
- [Metrics collector — maintenance checklist](docs/dec-2026-notes/097-metrics-collector-maintenance-checklist.md) (2026-12-12)
- [Security scanner tool — maintenance checklist](docs/dec-2026-notes/098-security-scanner-tool-maintenance-checklist.md) (2026-12-12)
- [Stream processor integration tests — maintenance checklist](docs/dec-2026-notes/099-stream-processor-integration-tests-maintenance-checklist.md) (2026-12-12)
- [ML inference unit tests — maintenance checklist](docs/dec-2026-notes/100-ml-inference-unit-tests-maintenance-checklist.md) (2026-12-13)
