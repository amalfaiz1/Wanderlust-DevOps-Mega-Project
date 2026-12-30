@Library('Shared') _

pipeline {
    agent { label 'akbagent' }

    parameters {
        string(name: 'FRONTEND_DOCKER_TAG', defaultValue: '', description: 'Frontend Docker image tag')
        string(name: 'BACKEND_DOCKER_TAG', defaultValue: '', description: 'Backend Docker image tag')
        string(name: 'VITE_API_PATH', defaultValue: 'http://13.203.157.61:31100', description: 'Backend API URL for frontend')
    }

    stages {

        stage("Validate Parameters") {
            steps {
                script {
                    if (!params.FRONTEND_DOCKER_TAG?.trim() ||
                        !params.BACKEND_DOCKER_TAG?.trim() ||
                        !params.VITE_API_PATH?.trim()) {
                        error("All parameters must be provided.")
                    }
                }
            }
        }

        stage("Workspace cleanup") {
            steps {
                cleanWs()
            }
        }

        stage('Git: Code Checkout') {
            steps {
                script {
                    code_checkout(
                        "https://github.com/amalfaiz1/Wanderlust-DevOps-Mega-Project.git",
                        "main"
                    )
                }
            }
        }

        stage("Trivy: Filesystem scan") {
            steps {
                script {
                    trivy_scan()
                }
            }
        }

        stage("OWASP: Dependency check") {
            steps {
                script {
                    owasp_dependency()
                }
            }
        }

        stage("SonarQube: Code Analysis") {
            steps {
                script {
                    sonarqube_analysis("SonarQube", "Wanderlust", "Wanderlust")
                }
            }
        }

        stage("SonarQube: Code Quality Gates") {
            steps {
                script {
                    sonarqube_code_quality()
                }
            }
        }

        stage("Backend env setup") {
            steps {
                script {
                    dir("Automations") {
                        sh "bash updatebackendnew.sh"
                    }
                }
            }
        }

        stage("Docker: Build Images") {
            steps {
                script {
                    dir('backend') {
                        docker_build(
                            "wanderlust-backend-beta",
                            "${params.BACKEND_DOCKER_TAG}",
                            "amalfaiz1"
                        )
                    }

                    dir('frontend') {
                        sh """
                            docker build \
                            --build-arg VITE_API_PATH=${params.VITE_API_PATH} \
                            -t amalfaiz1/wanderlust-frontend-beta:${params.FRONTEND_DOCKER_TAG} \
                            .
                        """
                    }
                }
            }
        }

        stage("Docker: Push to DockerHub") {
            steps {
                script {
                    docker_push(
                        "wanderlust-backend-beta",
                        "${params.BACKEND_DOCKER_TAG}",
                        "amalfaiz1"
                    )

                    docker_push(
                        "wanderlust-frontend-beta",
                        "${params.FRONTEND_DOCKER_TAG}",
                        "amalfaiz1"
                    )
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: '*.xml', followSymlinks: false

            build job: "Wanderlust-CD",
                parameters: [
                    string(name: 'FRONTEND_DOCKER_TAG', value: "${params.FRONTEND_DOCKER_TAG}"),
                    string(name: 'BACKEND_DOCKER_TAG', value: "${params.BACKEND_DOCKER_TAG}")
                ]
        }
    }
}
```
