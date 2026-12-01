pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'AVA_HOME'
    }

    stages {
        stage('Checkout') {
            steps {
                 git branch: 'main', url: 'https://github.com/Bejaoui-Fedi/4IET-I1-bejaoui.git'

            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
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
    }
}
