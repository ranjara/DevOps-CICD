pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = 'ranjara'
        IMAGE_NAME = 'cicd-demo'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded from GitHub'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('application') {
                    sh '''
                        if [ ! -d ".venv" ]; then
                            python3 -m venv .venv
                        fi

                        .venv/bin/python -m pip install -r requirements.txt
                    '''
                }
            }
        }

        stage('Run Unit Tests') {
            steps {
                dir('application') {
                    sh '.venv/bin/python -m pytest -v'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }

                dir('application') {
                    sh '''
                        docker build -t $DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG .
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'dockerhub-token',
                        variable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker push \
                            "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"

                        docker logout
                    '''
                }
            }
        }

stage('Update GitOps Manifest') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'jenkins-gitops-token',
            usernameVariable: 'GITHUB_USER',
            passwordVariable: 'GITHUB_TOKEN'
        )]) {
            sh '''
                set -e

                echo "Updating Kubernetes deployment manifest..."

                sed -i -E \
                  "s|(^[[:space:]]*image: ).*|\\1$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG|" \
                  gitops/deployment.yaml

                echo "Updated image:"
                grep "image:" gitops/deployment.yaml

                git config user.name "Jenkins CI"
                git config user.email "jenkins@localhost"

                git add gitops/deployment.yaml

                if git diff --cached --quiet; then
                    echo "No GitOps manifest changes to commit."
                else
                    git commit -m "Update application image to $IMAGE_TAG"

                    echo "Pushing GitOps manifest to GitHub..."

                    git -c http.extraheader="AUTHORIZATION: basic $(printf '%s' "$GITHUB_USER:$GITHUB_TOKEN" | base64 -w0)" push origin HEAD:main
                fi

                echo "GitOps manifest update completed."
            '''
        }
    }
}
    }
    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD pipeline failed. Check the stage logs.'
        }
    }
}