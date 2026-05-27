pipeline {
    agent any

    environment {
        // Fallback Maven executable path if not found in system PATH
        FALLBACK_MAVEN_WIN = 'C:\\Users\\abhiram\\Downloads\\apache-maven-3.9.11-bin\\apache-maven-3.9.11\\bin\\mvn.cmd'
        DOCKER_IMAGE = 'voltstore-app'
        DOCKER_CONTAINER = 'voltstore-container'
        APP_PORT = '9091'
    }

    stages {
        stage('Maven Build') {
            steps {
                script {
                    if (isUnix()) {
                        echo "Running Maven Build on Unix/Linux..."
                        // Check if mvn is in PATH, else search standard paths
                        if (sh(script: "command -v mvn >/dev/null 2>&1", returnStatus: true) == 0) {
                            sh 'mvn clean install'
                        } else {
                            error "Maven ('mvn') not found in system PATH. Please configure Maven in Jenkins tools."
                        }
                    } else {
                        echo "Running Maven Build on Windows..."
                        // Check if mvn is available in PATH
                        def mvnExists = bat(script: "where mvn", returnStatus: true) == 0
                        if (mvnExists) {
                            bat 'mvn clean install'
                        } else {
                            echo "Maven not found in PATH, falling back to local configured path: ${env.FALLBACK_MAVEN_WIN}"
                            bat "\"${env.FALLBACK_MAVEN_WIN}\" clean install"
                        }
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    echo "Building Docker Image..."
                    if (isUnix()) {
                        sh "docker build -t ${env.DOCKER_IMAGE} ."
                    } else {
                        bat "docker build -t ${env.DOCKER_IMAGE} ."
                    }
                }
            }
        }

        stage('Deploy Container') {
            steps {
                script {
                    echo "Stopping and removing existing container if active..."
                    if (isUnix()) {
                        sh "docker stop ${env.DOCKER_CONTAINER} || true"
                        sh "docker rm ${env.DOCKER_CONTAINER} || true"
                        echo "Launching new container on port ${env.APP_PORT}..."
                        sh "docker run -d --name ${env.DOCKER_CONTAINER} -p ${env.APP_PORT}:${env.APP_PORT} ${env.DOCKER_IMAGE}"
                    } else {
                        bat "docker stop ${env.DOCKER_CONTAINER} || exit 0"
                        bat "docker rm ${env.DOCKER_CONTAINER} || exit 0"
                        echo "Launching new container on port ${env.APP_PORT}..."
                        bat "docker run -d --name ${env.DOCKER_CONTAINER} -p ${env.APP_PORT}:${env.APP_PORT} ${env.DOCKER_IMAGE}"
                    }
                    echo "Deployment completed successfully! Access the application at http://localhost:${env.APP_PORT}"
                }
            }
        }
    }

    post {
        always {
            script {
                echo "Archiving JUnit test results..."
                junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
            }
        }
        success {
            echo "CI/CD Pipeline Build SUCCESSFUL!"
        }
        failure {
            echo "CI/CD Pipeline Build FAILED. Please check the logs."
        }
    }
}