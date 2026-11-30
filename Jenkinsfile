
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'cicd-docker-project'
        CONTAINER_NAME = 'cicd-app'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    docker build -t $IMAGE_NAME:latest .
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker rm -f cicd-test || true

                    docker run -d \
                      --name cicd-test \
                      $IMAGE_NAME:latest

                    for i in $(seq 1 15); do
                      if docker exec cicd-test python -c \
                        "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" ; then
                        echo "Application test passed"
                        docker rm -f cicd-test
                        exit 0
                      fi
                      sleep 2
                    done

                    docker logs cicd-test
                    docker rm -f cicd-test
                    exit 1
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker tag $IMAGE_NAME:latest \
                          $DOCKER_USER/$IMAGE_NAME:latest

                        docker push $DOCKER_USER/$IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        docker rm -f $CONTAINER_NAME || true

                        docker run -d \
                          --name $CONTAINER_NAME \
                          --restart unless-stopped \
                          -p 5000:5000 \
                          $DOCKER_USER/$IMAGE_NAME:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
