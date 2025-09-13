# 🎵 JamAI - AI-Powered Music Composer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?logo=google-cloud&logoColor=white)](https://cloud.google.com/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)

> Transform your musical ideas into reality with AI-powered composition, featuring enterprise-grade deployment and monitoring.

## 📺 Demo Video

<!-- Add your demo video here -->
```
[🎬 Watch Demo Video](https://your-video-link-here)
```

*Replace with your actual demo video link showcasing the application features and deployment process.*

---

## 🎯 Overview

JamAI is an intelligent music composition platform that leverages Large Language Models (LLMs) to generate melodies, harmonies, and rhythms based on natural language descriptions. Built with modern DevOps practices, it features containerized deployment, CI/CD pipelines, and comprehensive monitoring.

### ✨ Key Features

- **🤖 AI Music Generation**: Create melodies, harmonies, and rhythms using Groq's LLaMA models
- **🎨 Style Adaptation**: Choose from multiple musical styles (Sad, Happy, Jazz, Romantic, Extreme)
- **🔊 Real-time Audio**: Generate and play WAV audio directly in the browser
- **☁️ Cloud-Native**: Fully containerized with Kubernetes orchestration
- **📊 Production Ready**: Complete CI/CD pipeline with monitoring and observability
- **🔒 Secure**: Environment-based configuration with secret management

---

## 🏗️ Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Streamlit UI]
    end

    subgraph "Application Layer"
        APP[JamAI App]
        ML[MusicLLM Engine]
        AU[Audio Utils]
    end

    subgraph "AI/ML Services"
        GROQ[Groq LLaMA API]
        MUSIC21[Music21 Library]
        SYNTH[Audio Synthesizer]
    end

    subgraph "Infrastructure Layer"
        subgraph "Container Orchestration"
            K8S[Kubernetes Cluster]
            PODS[Application Pods]
            SVC[Services & LoadBalancer]
        end

        subgraph "Monitoring Stack"
            PROM[Prometheus]
            GRAF[Grafana]
            ALERT[AlertManager]
        end
    end

    subgraph "Cloud Platform - GCP/AWS"
        subgraph "Compute"
            GKE[GKE Cluster / EKS]
            VM[Compute Instances]
        end

        subgraph "Storage & Data"
            VECTOR[Vector Database]
            SECRETS[Secret Manager]
            REGISTRY[Container Registry]
        end

        subgraph "Networking"
            LB[Load Balancer]
            CDN[Cloud CDN]
        end
    end

    subgraph "CI/CD Pipeline"
        JENKINS[Jenkins Pipeline]
        DOCKER[Docker Build]
        DEPLOY[Auto Deployment]
    end

    UI --> APP
    APP --> ML
    APP --> AU
    ML --> GROQ
    AU --> MUSIC21
    AU --> SYNTH

    APP --> PODS
    PODS --> K8S
    K8S --> SVC

    K8S --> PROM
    PROM --> GRAF
    PROM --> ALERT

    SVC --> LB
    K8S --> GKE

    JENKINS --> DOCKER
    DOCKER --> REGISTRY
    JENKINS --> DEPLOY
    DEPLOY --> K8S

    SECRETS --> APP
    VECTOR --> ML

    classDef frontend fill:#e1f5fe
    classDef app fill:#f3e5f5
    classDef ai fill:#fff3e0
    classDef infra fill:#e8f5e8
    classDef cloud fill:#fce4ec
    classDef cicd fill:#fff8e1
```

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant Streamlit
    participant MusicLLM
    participant Groq
    participant AudioEngine
    participant Monitoring

    User->>Streamlit: Input music description & style
    Streamlit->>MusicLLM: Process request

    MusicLLM->>Groq: Generate melody prompt
    Groq-->>MusicLLM: Return melody notes

    MusicLLM->>Groq: Generate harmony prompt
    Groq-->>MusicLLM: Return harmony chords

    MusicLLM->>Groq: Generate rhythm prompt
    Groq-->>MusicLLM: Return rhythm pattern

    MusicLLM->>Groq: Style adaptation prompt
    Groq-->>MusicLLM: Return adapted composition

    MusicLLM->>AudioEngine: Convert to frequencies
    AudioEngine->>AudioEngine: Generate WAV bytes
    AudioEngine-->>Streamlit: Return audio data

    Streamlit-->>User: Play generated music

    Note over Monitoring: Logs & metrics collected throughout
    MusicLLM->>Monitoring: Performance metrics
    AudioEngine->>Monitoring: Processing metrics
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Docker & Docker Compose
- Kubernetes cluster (local/cloud)
- Groq API key
- Git

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/SriHarshitha88/JamAI.git
   cd JamAI
   ```

2. **Set up environment**
   ```bash
   # Create virtual environment
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate

   # Install dependencies
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   ```bash
   # Create .env file
   echo "GROQ_API_KEY=your_groq_api_key_here" > .env
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

5. **Access the application**
   - Open your browser and navigate to `http://localhost:8501`

---

## 🐳 Docker Deployment

### Build and Run Locally

```bash
# Build the Docker image
docker build -t jamai-app .

# Run the container
docker run -p 8501:8501 -e GROQ_API_KEY=your_api_key jamai-app
```

### Using Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  jamai:
    build: .
    ports:
      - "8501:8501"
    environment:
      - GROQ_API_KEY=${GROQ_API_KEY}
    restart: unless-stopped
```

```bash
docker-compose up -d
```

---

## ☸️ Kubernetes Deployment

### Deploy to Kubernetes

1. **Create namespace and secrets**
   ```bash
   kubectl create namespace jamai
   kubectl create secret generic jamai-secrets \
     --from-literal=GROQ_API_KEY=your_api_key \
     -n jamai
   ```

2. **Deploy the application**
   ```bash
   kubectl apply -f kubernetes-deployment.yaml -n jamai
   ```

3. **Check deployment status**
   ```bash
   kubectl get pods -n jamai
   kubectl get services -n jamai
   ```

### Scaling

```bash
# Scale up/down
kubectl scale deployment jamai-app --replicas=3 -n jamai

# Auto-scaling
kubectl autoscale deployment jamai-app --min=2 --max=10 --cpu-percent=70 -n jamai
```

---

## 🔄 CI/CD Pipeline

### Jenkins Pipeline Overview

Our Jenkins pipeline automates the entire deployment workflow:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/SriHarshitha88/JamAI.git'
            }
        }

        stage('Build') {
            steps {
                script {
                    docker.build("jamai-app:${BUILD_NUMBER}")
                }
            }
        }

        stage('Test') {
            steps {
                sh 'python -m pytest tests/'
            }
        }

        stage('Security Scan') {
            steps {
                sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy jamai-app:${BUILD_NUMBER}'
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh 'kubectl apply -f k8s/staging/ -n jamai-staging'
            }
        }

        stage('Integration Tests') {
            steps {
                sh 'python -m pytest tests/integration/'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                sh 'kubectl apply -f k8s/production/ -n jamai-prod'
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        failure {
            emailext to: 'team@company.com',
                     subject: 'JamAI Pipeline Failed',
                     body: 'Build ${BUILD_NUMBER} failed. Check Jenkins for details.'
        }
    }
}
```

### Pipeline Features

- **🔍 Code Quality**: Automated linting, formatting, and security scanning
- **🧪 Testing**: Unit tests, integration tests, and end-to-end testing
- **🏗️ Multi-Environment**: Staging and production deployments
- **📧 Notifications**: Slack/email notifications for build status
- **🔒 Security**: Container vulnerability scanning with Trivy
- **📊 Reporting**: Test coverage and quality metrics

---

## 📊 Monitoring & Observability

### Prometheus Monitoring

Our monitoring stack provides comprehensive observability:

```yaml
# prometheus-config.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'jamai-app'
    static_configs:
      - targets: ['jamai-service:8501']
    metrics_path: /metrics
    scrape_interval: 30s

  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

### Key Metrics Monitored

- **Application Metrics**
  - Request latency and throughput
  - Music generation success/failure rates
  - API response times
  - Memory and CPU usage

- **Infrastructure Metrics**
  - Kubernetes cluster health
  - Pod resource utilization
  - Network traffic patterns
  - Storage usage

- **Business Metrics**
  - Daily active users
  - Music generation requests
  - Popular musical styles
  - User session duration

### Grafana Dashboards

Pre-configured dashboards for:
- 📈 Application Performance
- 🏥 Infrastructure Health
- 🎵 Music Generation Analytics
- 🚨 Alert Management

---

## 🗄️ Vector Database Integration

### Chroma DB for Music Embeddings

```python
# Vector storage for musical patterns
import chromadb
from chromadb.config import Settings

class MusicVectorStore:
    def __init__(self):
        self.client = chromadb.Client(Settings(
            chroma_db_impl="duckdb+parquet",
            persist_directory="./chroma_db"
        ))
        self.collection = self.client.get_or_create_collection("music_patterns")

    def store_pattern(self, melody, harmony, embedding):
        self.collection.add(
            embeddings=[embedding],
            metadatas=[{"melody": melody, "harmony": harmony}],
            ids=[f"pattern_{len(self.collection.get()['ids'])}"]
        )

    def find_similar_patterns(self, query_embedding, n_results=5):
        return self.collection.query(
            query_embeddings=[query_embedding],
            n_results=n_results
        )
```

### Use Cases

- **🎼 Pattern Recognition**: Store and retrieve similar musical patterns
- **🔄 Composition History**: Track user preferences and generated compositions
- **📊 Analytics**: Analyze trends in musical generation
- **🎯 Recommendations**: Suggest improvements based on historical data

---

## ☁️ Cloud Platform Support

### Google Cloud Platform (GCP)

```bash
# GCP Deployment Commands
gcloud container clusters create jamai-cluster \
    --zone=us-central1-a \
    --num-nodes=3 \
    --machine-type=n1-standard-2

gcloud container clusters get-credentials jamai-cluster --zone=us-central1-a

kubectl apply -f kubernetes-deployment.yaml
```

### Amazon Web Services (AWS)

```bash
# AWS EKS Deployment
eksctl create cluster --name jamai-cluster --region us-west-2 --nodes 3

aws eks update-kubeconfig --region us-west-2 --name jamai-cluster

kubectl apply -f kubernetes-deployment.yaml
```

### Multi-Cloud Architecture Benefits

- **🌍 High Availability**: Cross-region deployment capabilities
- **💰 Cost Optimization**: Choose optimal pricing across providers
- **🔒 Vendor Independence**: Avoid vendor lock-in
- **⚡ Performance**: Deploy closer to user base

---

## 🛠️ API Reference

### Music Generation Endpoints

```python
# Core API Methods
class MusicLLM:
    def generate_melody(self, user_input: str) -> str:
        """Generate melody from text description"""

    def generate_harmony(self, melody: str) -> str:
        """Create harmony chords for melody"""

    def generate_rhythm(self, melody: str) -> str:
        """Generate rhythm pattern"""

    def adapt_style(self, style: str, melody: str,
                   harmony: str, rhythm: str) -> str:
        """Adapt composition to musical style"""
```

### Audio Processing

```python
# Audio utility functions
def note_to_frequencies(notes: List[str]) -> List[float]:
    """Convert musical notes to frequencies"""

def generate_wav_bytes_from_notes_freq(frequencies: List[float]) -> bytes:
    """Generate WAV audio from frequencies"""
```

---

## 🧪 Testing

### Test Structure

```
tests/
├── unit/
│   ├── test_music_llm.py
│   ├── test_audio_utils.py
│   └── test_api_endpoints.py
├── integration/
│   ├── test_full_workflow.py
│   └── test_external_apis.py
└── e2e/
    ├── test_user_journey.py
    └── test_performance.py
```

---

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `GROQ_API_KEY` | Groq API key for LLM access | Yes | - |
| `STREAMLIT_SERVER_PORT` | Application port | No | 8501 |
| `LOG_LEVEL` | Logging level | No | INFO |
| `REDIS_URL` | Redis connection for caching | No | - |
| `POSTGRES_URL` | Database connection | No | - |

### Configuration Files

- `app.py` - Main application configuration
- `requirements.txt` - Python dependencies
- `Dockerfile` - Container configuration
- `kubernetes-deployment.yaml` - K8s deployment specs
- `.gitlab-ci.yml` - GitLab CI/CD pipeline

---

## 🚨 Troubleshooting

### Common Issues

1. **API Key Issues**
   ```bash
   # Check if API key is set
   echo $GROQ_API_KEY

   # Test API connectivity
   curl -H "Authorization: Bearer $GROQ_API_KEY" https://api.groq.com/openai/v1/models
   ```

2. **Container Issues**
   ```bash
   # Check container logs
   docker logs jamai-app
   kubectl logs -l app=jamai-app -n jamai
   ```

3. **Audio Generation Issues**
   ```bash
   # Verify audio dependencies
   pip install music21 synthesizer scipy
   ```

### Performance Optimization

- **Memory Usage**: Monitor with Prometheus metrics
- **API Latency**: Implement caching for repeated requests
- **Audio Processing**: Use background tasks for large audio files

---

## 🤝 Contributing

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards

- **Linting**: `flake8` and `black` for Python code
- **Type Hints**: Use type annotations for all functions
- **Documentation**: Docstrings for all public methods
- **Testing**: Maintain >90% test coverage

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Groq**: For providing powerful LLM API
- **Streamlit**: For the amazing web app framework
- **Music21**: For music theory and notation handling
- **Kubernetes**: For orchestration capabilities
- **Prometheus**: For monitoring and alerting
