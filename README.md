# Jenkins CI/CD Pipeline

## 📌 Overview

Production-ready **Jenkins** pipeline configurations and automation scripts. This repository demonstrates enterprise-level continuous integration and continuous deployment (CI/CD) practices, including Declarative Pipelines, Shared Libraries, automated testing, code quality analysis, and deployment orchestration.

### Problem Solved
- Manual build and deployment processes
- Inconsistent testing across environments
- No automated quality checks
- Difficult to track build history
- Long release cycles
- Manual error-prone deployments

### Solution
- Automate build pipeline
- Run tests automatically
- Enforce code quality standards
- Track all builds in Jenkins
- Fast, reliable deployments
- Consistent release process

---

## 🛠️ Tools & Technologies Used

- **Jenkins**: CI/CD automation platform (v2.300+)
- **Groovy**: Pipeline scripting language
- **Git**: Source code version control
- **SonarQube**: Code quality analysis
- **Artifactory**: Artifact repository
- **Docker**: Container deployment

---

## 📂 Project Structure

```
jenkins-cicd-pipeline/
├── README.md
├── .gitignore
│
├── pipelines/
│   ├── Jenkinsfile                      # Declarative pipeline
│   ├── Jenkinsfile.prod                 # Production pipeline
│   ├── Jenkinsfile.multibranch          # Multibranch pipeline
│   │
│   └── shared/
│       ├── vars/
│       │   ├── buildDocker.groovy       # Shared step
│       │   ├── runTests.groovy          # Shared step
│       │   ├── deployApp.groovy         # Shared step
│       │   └── notify.groovy            # Shared step
│       │
│       └── src/
│           ├── Slack.groovy             # Slack integration
│           ├── Email.groovy             # Email notifications
│           └── Git.groovy               # Git operations

├── jobs/
│   ├── build.xml                        # Job configuration
│   ├── test.xml                         # Test job config
│   ├── deploy.xml                       # Deploy job config
│   └── monitoring.xml                   # Monitoring job
│
├── scripts/
│   ├── build.sh                         # Build script
│   ├── test.sh                          # Test script
│   ├── deploy.sh                        # Deploy script
│   ├── sonar-analysis.sh                # Code quality
│   └── docker-push.sh                   # Push to registry
│
├── docker/
│   ├── Dockerfile.jenkins               # Jenkins with plugins
│   ├── docker-compose.yml               # Jenkins stack
│   └── plugins.txt                      # Jenkins plugins
│
├── config/
│   ├── jenkins-config.xml               # Jenkins config
│   ├── credentials.xml                  # Credentials config
│   └── seedjob.groovy                   # Seed job
│
└── docs/
    ├── SETUP.md                         # Setup guide
    ├── PIPELINE-STAGES.md               # Pipeline documentation
    ├── BEST-PRACTICES.md                # CI/CD best practices
    └── TROUBLESHOOTING.md               # Troubleshooting
```

---

## 🚀 Getting Started

### Prerequisites
- Jenkins installed (v2.300+)
- Git plugin installed
- Pipeline plugin installed
- Docker installed (optional)
- SonarQube instance (optional)

### Installation Steps

```bash
# 1. Clone repository
git clone https://github.com/shrutiraut/jenkins-cicd-pipeline.git
cd jenkins-cicd-pipeline

# 2. Start Jenkins with Docker
docker-compose -f docker/docker-compose.yml up -d

# 3. Access Jenkins
# http://localhost:8080

# 4. Install plugins
# Manage Jenkins → Plugin Manager → Install required plugins

# 5. Configure credentials
# Manage Jenkins → Manage Credentials → Add credentials

# 6. Create pipeline job
# Create → Pipeline job → Paste Jenkinsfile content

# 7. Run pipeline
# Build Now
```

---

## 📖 How to Use

### Example 1: Basic Declarative Pipeline

**Jenkinsfile**:
```groovy
pipeline {
    agent any
    
    environment {
        REGISTRY = 'docker.io'
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }
    
    parameters {
        string(name: 'ENVIRONMENT', defaultValue: 'dev', description: 'Deployment environment')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Skip tests')
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building application...'
                sh './scripts/build.sh'
            }
        }
        
        stage('Test') {
            when {
                expression { params.SKIP_TESTS == false }
            }
            steps {
                echo 'Running tests...'
                sh './scripts/test.sh'
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                    publishHTML target: [
                        reportDir: 'coverage',
                        reportFiles: 'index.html',
                        reportName: 'Code Coverage'
                    ]
                }
            }
        }
        
        stage('Code Quality') {
            steps {
                echo 'Running code quality analysis...'
                sh './scripts/sonar-analysis.sh'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh './scripts/docker-push.sh'
            }
        }
        
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to development...'
                sh './scripts/deploy.sh dev'
            }
        }
        
        stage('Deploy to Prod') {
            when {
                branch 'main'
            }
            input {
                message "Deploy to production?"
                ok "Deploy"
            }
            steps {
                echo 'Deploying to production...'
                sh './scripts/deploy.sh prod'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline finished'
            cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
            emailext(
                subject: "✅ Build ${BUILD_NUMBER} succeeded",
                body: "Build logs: ${BUILD_URL}",
                to: '${DEFAULT_RECIPIENTS}'
            )
        }
        failure {
            echo 'Pipeline failed!'
            emailext(
                subject: "❌ Build ${BUILD_NUMBER} failed",
                body: "Build logs: ${BUILD_URL}console",
                to: '${DEFAULT_RECIPIENTS}'
            )
        }
    }
}
```

---

### Example 2: Production Pipeline with Approvals

**Jenkinsfile.prod**:
```groovy
pipeline {
    agent any
    
    environment {
        APP_VERSION = "${BUILD_NUMBER}"
        DOCKER_REGISTRY = 'gcr.io'
        PROJECT_ID = 'my-project'
    }
    
    stages {
        stage('Prepare') {
            steps {
                echo "Preparing build ${BUILD_NUMBER}"
                sh 'git log -1'
            }
        }
        
        stage('Build & Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm test'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'npm run integration-test'
                    }
                }
                stage('Security Scan') {
                    steps {
                        sh 'sonar-scanner'
                    }
                }
            }
        }
        
        stage('Build Artifact') {
            steps {
                sh 'npm run build'
                sh 'docker build -t ${IMAGE_NAME}:${APP_VERSION} .'
            }
        }
        
        stage('Push to Registry') {
            steps {
                sh "docker tag ${IMAGE_NAME}:${APP_VERSION} ${DOCKER_REGISTRY}/${PROJECT_ID}/${IMAGE_NAME}:${APP_VERSION}"
                sh "docker push ${DOCKER_REGISTRY}/${PROJECT_ID}/${IMAGE_NAME}:${APP_VERSION}"
            }
        }
        
        stage('Deploy to Staging') {
            steps {
                sh "kubectl set image deployment/app app=${DOCKER_REGISTRY}/${PROJECT_ID}/${IMAGE_NAME}:${APP_VERSION} -n staging"
                sh "kubectl rollout status deployment/app -n staging"
            }
        }
        
        stage('Run Smoke Tests') {
            steps {
                sh './scripts/smoke-tests.sh staging'
            }
        }
        
        stage('Approval for Production') {
            steps {
                input message: 'Deploy to production?', ok: 'Deploy'
            }
        }
        
        stage('Deploy to Production') {
            steps {
                sh "kubectl set image deployment/app app=${DOCKER_REGISTRY}/${PROJECT_ID}/${IMAGE_NAME}:${APP_VERSION} -n production"
                sh "kubectl rollout status deployment/app -n production"
                sh "kubectl rollout history deployment/app -n production"
            }
        }
        
        stage('Post-Deployment Verification') {
            steps {
                sh './scripts/smoke-tests.sh production'
                sh './scripts/health-checks.sh'
            }
        }
    }
    
    post {
        success {
            script {
                sh 'echo "✅ Production deployment successful" > /tmp/deploy-status.txt'
            }
        }
        failure {
            script {
                sh 'kubectl rollout undo deployment/app -n production'
                echo "❌ Deployment failed - Rolled back"
            }
        }
    }
}
```

---

### Example 3: Shared Pipeline Library

**vars/buildDocker.groovy**:
```groovy
def call(Map config) {
    echo "Building Docker image: ${config.imageName}:${config.tag}"
    
    sh """
        docker build \
            -t ${config.registry}/${config.imageName}:${config.tag} \
            -t ${config.registry}/${config.imageName}:latest \
            -f ${config.dockerfile ?: 'Dockerfile'} \
            .
    """
}
```

**vars/runTests.groovy**:
```groovy
def call(Map config) {
    echo "Running tests: ${config.type}"
    
    sh """
        case ${config.type} in
            unit)
                npm test
                ;;
            integration)
                npm run integration-test
                ;;
            e2e)
                npm run e2e
                ;;
        esac
    """
}
```

**Using Shared Library**:
```groovy
@Library('shared-pipeline-lib') _

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                buildDocker([
                    imageName: 'myapp',
                    tag: "${BUILD_NUMBER}",
                    registry: 'docker.io',
                    dockerfile: 'Dockerfile'
                ])
            }
        }
        
        stage('Test') {
            steps {
                runTests([
                    type: 'unit'
                ])
            }
        }
    }
}
```

---

## 📊 Expected Output

### Successful Pipeline Run:

```
Started by user Administrator
Running in workspace /var/jenkins_home/workspace/MyApp

[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/MyApp

[Pipeline] stage
[Pipeline] { (Checkout)
[Pipeline] checkout
Cloning the remote Git repository
[Pipeline] }

[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] sh
+ ./scripts/build.sh
Building application...
✅ Build successful

[Pipeline] stage
[Pipeline] { (Test)
[Pipeline] sh
+ npm test
Test Suites: 5 passed
Tests: 45 passed
Coverage: 92%
✅ Tests passed

[Pipeline] stage
[Pipeline] { (Build Docker Image)
[Pipeline] sh
Sending build context to Docker daemon 45.23MB
Successfully built 9f8e7d6c5b4a
Successfully tagged myapp:42
✅ Image built

[Pipeline] stage
[Pipeline] { (Deploy to Production)
[Pipeline] input
Approve deployment? [Yes/No]
[Pipeline] sh
Deployment successful ✅

Finished: SUCCESS (5 min 23 sec)
```

---

## 💡 Real-World Scenario: Complete CI/CD Workflow

```groovy
pipeline {
    agent any
    
    environment {
        GIT_REPO = 'https://github.com/mycompany/myapp.git'
        DOCKER_REGISTRY = 'gcr.io'
        SONAR_HOST = 'http://sonar.company.com'
        SLACK_CHANNEL = '#devops'
        VERSION = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('SCM Checkout') {
            steps {
                script {
                    git branch: 'main', url: env.GIT_REPO
                }
            }
        }
        
        stage('Build & Unit Tests') {
            steps {
                script {
                    sh '''
                        npm install
                        npm run lint
                        npm run test:unit
                    '''
                }
            }
        }
        
        stage('Code Quality Analysis') {
            steps {
                script {
                    sh '''
                        sonar-scanner \
                            -Dsonar.projectKey=myapp \
                            -Dsonar.host.url=${SONAR_HOST}
                    '''
                }
            }
        }
        
        stage('Build Application') {
            steps {
                script {
                    sh 'npm run build'
                }
            }
        }
        
        stage('Build & Push Docker Image') {
            steps {
                script {
                    sh '''
                        docker build -t ${DOCKER_REGISTRY}/myapp:${VERSION} .
                        docker push ${DOCKER_REGISTRY}/myapp:${VERSION}
                    '''
                }
            }
        }
        
        stage('Deploy to Dev') {
            steps {
                script {
                    sh 'helm upgrade --install myapp-dev ./helm-charts --namespace dev'
                }
            }
        }
        
        stage('Integration Tests') {
            steps {
                script {
                    sh 'npm run test:integration'
                }
            }
        }
        
        stage('Deploy to Staging') {
            steps {
                script {
                    sh 'helm upgrade --install myapp-staging ./helm-charts --namespace staging'
                }
            }
        }
        
        stage('Approval') {
            steps {
                input message: 'Deploy to Production?', ok: 'Deploy'
            }
        }
        
        stage('Deploy to Production') {
            steps {
                script {
                    sh 'helm upgrade --install myapp ./helm-charts --namespace production'
                }
            }
        }
    }
    
    post {
        always {
            junit 'test-results/**/*.xml'
            publishHTML([
                reportDir: 'coverage',
                reportFiles: 'index.html',
                reportName: 'Code Coverage Report'
            ])
        }
        success {
            script {
                sh '''
                    curl -X POST ${SLACK_WEBHOOK} \
                        -d '{"text":"✅ Build ${VERSION} deployed successfully"}'
                '''
            }
        }
        failure {
            script {
                sh '''
                    curl -X POST ${SLACK_WEBHOOK} \
                        -d '{"text":"❌ Build ${VERSION} failed"}'
                '''
            }
        }
    }
}
```

---

## 📋 Common Jenkins Operations

```bash
# Pipeline syntax validation
jenkins-cli validate-jnlp

# Run job
java -jar jenkins-cli.jar -s http://localhost:8080 build MyJob -w

# Get console output
java -jar jenkins-cli.jar -s http://localhost:8080 console MyJob 42

# Create credentials from file
< credentials.txt java -jar jenkins-cli.jar create-credentials-by-xml system::system default
```

---

## 🔒 Jenkins Security Best Practices

✅ Use authentication (SAML, LDAP, OAuth)
✅ Use pipeline scripts from Git (immutable)
✅ Use credentials plugin for secrets
✅ Enable HTTPS
✅ Use API tokens instead of passwords
✅ Regular plugin updates
✅ Audit Jenkins logs
✅ Use role-based access control (RBAC)
✅ Back up Jenkins regularly
✅ Use isolated agents for jobs

---

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| Build timeout | Increase timeout in pipeline options |
| Agent connection failed | Check agent SSH keys and network |
| Plugin compatibility | Update plugins to compatible versions |
| Out of memory | Increase Jenkins JVM heap (JAVA_OPTS) |
| Pipeline syntax error | Use Jenkins > Pipeline Syntax helper |

---

## 📚 Pipeline Best Practices

✅ Keep pipelines in Git (Infrastructure as Code)
✅ Use declarative pipelines for simplicity
✅ Divide stages logically
✅ Parallelize independent stages
✅ Use input steps for manual approval
✅ Add error handling and notifications
✅ Version your artifacts
✅ Clean up workspaces
✅ Archive important artifacts
✅ Monitor pipeline performance

---

## 🤝 Support & Contact

- 📧 Email: [shrutiraut0706@gmail.com](mailto:shrutiraut0706@gmail.com)
- 🐙 GitHub: [@shrutiraut](https://github.com/shrutiraut)

---

*Created: March 2026 | Last Updated: March 30, 2026*
*Professional DevOps CI/CD using Jenkins*
