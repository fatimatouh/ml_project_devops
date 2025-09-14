pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = "fatimaa15"   
        GIT_REPO_SSH   = "git@github.com:fatimatouh/ml_project_devops.git"  
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    // Tag basé sur l'ID court du commit
                    GIT_SHORT = sh(returnStdout: true, script: "git rev-parse --short HEAD").trim()
                    IMAGE_TAG = "${GIT_SHORT}"
                    echo "Image tag utilisé: ${IMAGE_TAG}"
                }
            }
        }

        stage('Build & Push Docker Images') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-cred') {
                        // Backend
                        def backendImg = docker.build("${DOCKERHUB_REPO}/backend:${IMAGE_TAG}", "./backend")
                        backendImg.push()
                        
                        // Frontend
                        def frontendImg = docker.build("${DOCKERHUB_REPO}/frontend:${IMAGE_TAG}", "./frontend")
                        frontendImg.push()
                    }
                }
            }
        }

        stage('Update Kubernetes Manifests') {
            steps {
                sh '''
                  # Installer yq si absent
                  if ! command -v yq >/dev/null 2>&1; then
                    echo "Installing yq..."
                    wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
                    chmod +x /usr/local/bin/yq
                  fi

                  # Mise à jour des images
                  yq eval '(.spec.template.spec.containers[] | select(.name=="backend")).image = env(DOCKERHUB_REPO) + "/backend:" + env(IMAGE_TAG)' -i manifests/backend/deployment.yaml
                  yq eval '(.spec.template.spec.containers[] | select(.name=="frontend")).image = env(DOCKERHUB_REPO) + "/frontend:" + env(IMAGE_TAG)' -i manifests/frontend/deployment.yaml
                '''
            }
        }

        stage('Commit & Push Manifests') {
            steps {
                sshagent (credentials: ['git-ssh-cred']) {
                    sh '''
                        git config user.email "jenkins@ci.local"
                        git config user.name "Jenkins CI"
                        git add manifests/backend/deployment.yaml manifests/frontend/deployment.yaml
                        git commit -m "ci: update manifests with new image ${IMAGE_TAG}" || echo "Aucun changement à commit"
                        git push ${GIT_REPO_SSH} HEAD:main
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline réussi : Images poussées sur Docker Hub et manifests mis à jour."
        }
        failure {
            echo "❌ Pipeline échoué — vérifie les logs Jenkins."
        }
    }
}
