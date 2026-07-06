    pipeline {
    agent any

    tools {
        jdk 'jdk17'
        maven 'maven3'
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/oubella2/PFE.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'
                    withSonarQubeEnv('SonarQube') {
                        sh """
                        ${scannerHome}/bin/sonar-scanner \
                        -Dsonar.projectKey=devsecops-project \
                        -Dsonar.sources=. \
                        -Dsonar.java.binaries=target/classes
                        """
                    }
                }
            }
        }

        stage('OWASP Dependency-Check') {
            steps {
                sh '''
                mkdir -p reports

                docker run --rm \
                  -v $WORKSPACE:/src \
                  -v $WORKSPACE/reports:/report \
                  owasp/dependency-check:latest \
                  --scan /src \
                  --format HTML \
                  --out /report
                '''
            }
        }
    }
}
