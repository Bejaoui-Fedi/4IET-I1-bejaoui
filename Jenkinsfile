
pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'AVA_HOME'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Bejaoui-Fedi/4IET-I1-bejaoui.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar -Dsonar.projectKey=4IET-I1-bejaoui'
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('backend') {
                    sh 'docker build -t fedibejaoui-4iet-i1-appgestiondesprojets:latest .'
                }
            }
        }

        stage('Load Image into Minikube') {
            steps {
                sh 'sudo /usr/local/sbin/jenkins-load-backend-image'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl rollout restart deployment/backend'
                sh 'kubectl rollout status deployment/backend --timeout=120s'
            }
        }
    }
}

