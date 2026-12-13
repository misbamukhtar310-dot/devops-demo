pipeline {
    agent any
    tools {
        maven 'Maven-3'
    }
    environment {
        SONAR_PROJECT_KEY = 'devops-demo'
        SONAR_PROJECT_NAME = 'devops-demo'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', credentialsId: 'github-credentials', url: 'https://github.com/misbamukhtar310-dot/devops-demo.git'
            }
        }
        stage('Build & Unit Test') {
            steps {
                sh 'mvn clean test'
            }
        }
        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh "mvn sonar:sonar -Dsonar.projectKey=${SONAR_PROJECT_KEY} -Dsonar.projectName=${SONAR_PROJECT_NAME}"
                }
            }
        }
        stage('Deploy Artifact to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-credentials', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    sh 'printf "<settings><servers><server><id>nexus-releases</id><username>%s</username><password>%s</password></server><server><id>nexus-snapshots</id><username>%s</username><password>%s</password></server></servers></settings>" "$NEXUS_USER" "$NEXUS_PASS" "$NEXUS_USER" "$NEXUS_PASS" > settings.xml && mvn deploy -DskipTests -s settings.xml && rm -f settings.xml'
                }
            }
        }
    }
}
