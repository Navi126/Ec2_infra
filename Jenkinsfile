pipeline {
    agent any
    parameters {
        string(name: 'ECR_REPO_NAME', defaultValue: 'test', description: 'Enter repository name')
        string(name: 'AWS_ACCOUNT_ID', defaultValue: '1234567897', description: 'Enter aws account ID')
        }
    environment {
        SCANNER_HOME = tool 'mysonar'
    }
    tools {
        nodejs 'Node26'
        jdk 'JDK21'
    }
    

    stages {
        stage('Git') {
            steps {
                git branch: 'main', url: 'https://github.com/Navi126/ingress-demo.git'
            }
        }
        
        stage ("Sonar-Qube") {
            steps {
                withSonarQubeEnv('sonar-scanner') {
                    sh '$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectKey="test" -Dsonar.projectName="test"'
                }
            }
        }
        stage ("Quality Gates") {
            steps {
                waitForQualityGate abortPipeline: false, credentialsId: 'Soanr-id'
            }
        }
        stage ("Trivy Scan fs .") {
            steps {
                sh "trivy fs . --format table -o trivy_fs.html"
            }
        }
        
        stage ("Docker Build") {
            steps {
                sh"""
                pwd
                docker build -t ${params.ECR_REPO_NAME}-books './k8s-ingress-demo 2/books-service'
                docker build -t ${params.ECR_REPO_NAME}-frontend './k8s-ingress-demo 2/frontend'
                """
            }
        }
        
        stage ("Creating ECR repo") {
            steps {
                withCredentials([string(credentialsId: 'AWS_ACCESS_KEY', variable: 'AWS_ACCESS_KEY'), string(credentialsId: 'AWS_SECRET_KEY', variable: 'AWS_SECRET_KEY')]) {
                    sh """
                    aws configure set aws_access_key_id $AWS_ACCESS_KEY
                    aws configure set aws_secret_access_key $AWS_SECRET_KEY
                    aws ecr describe-repositories --repository-names ${params.ECR_REPO_NAME} --region us-east-2 || \
                    aws ecr create-repository --repository-name ${params.ECR_REPO_NAME} --region us-east-2
                    
                    """
                }
            }
        }
        stage ("Login to ECR ") {
            steps {
                withCredentials([string(credentialsId: 'AWS_ACCESS_KEY', variable: 'AWS_ACCESS_KEY'), string(credentialsId: 'AWS_SECRET_KEY', variable: 'AWS_SECRET_KEY')]) {
                    sh """
                    aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com
                    """
                }
            }
        }
        stage ("Tag Image") {
            steps {
                sh """
                docker tag ${params.ECR_REPO_NAME}-books:latest ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-${BUILD_NUMBER}
                docker tag ${params.ECR_REPO_NAME}-books:latest ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-latest
                docker tag ${params.ECR_REPO_NAME}-frontend:latest ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-${BUILD_NUMBER}
                docker tag ${params.ECR_REPO_NAME}-frontend:latest ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-latest
                """
            }
        }
        stage ("Trivy Image Scan") {
            steps {
                sh """
                trivy image ${params.ECR_REPO_NAME}-books:latest
                trivy image ${params.ECR_REPO_NAME}-frontend:latest
                """
            }
        }
        stage ("Image push to ECR") {
            steps {
                withCredentials([string(credentialsId: 'AWS_ACCESS_KEY', variable: 'AWS_ACCESS_KEY'), string(credentialsId: 'AWS_SECRET_KEY', variable: 'AWS_SECRET_KEY')]) {
                sh """
                docker push ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-${BUILD_NUMBER}
                docker push ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-latest
                docker push ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-${BUILD_NUMBER}
                docker push ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-latest
                """
                }
            }
        }
        
        stage ("Docker images cleanup on Jenkins server") {
            steps {
                sh """
                docker rmi ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-${BUILD_NUMBER}
                docker rmi ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-latest
                docker rmi ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-${BUILD_NUMBER}
                docker rmi ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-latest
                """
            }
        }
        
        stage ("Docker pull from ECR") {
            steps {
                sh """
                docker pull ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-latest
                docker pull ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-latest
                """
                
            }
        }
        stage ("Deploying this latest images") {
            steps {
                sh """
                docker run -d --name books-container -p 3001:3001 ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:books-latest
                docker run -d --name frontend-container -p 3000:3000 ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:frontend-latest
                """
            }
        }
    }
}
