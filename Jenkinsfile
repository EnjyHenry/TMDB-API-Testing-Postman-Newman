pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/EnjyHenry/TMDB-API-Testing-Postman-Newman.git'
            }
        }

        stage('Verify Newman') {
            steps {
                sh 'newman --version'
            }
        }

        stage('Run Postman Tests') {
            steps {
                // ENV_FILE is a Postman environment file, stored in Jenkins as a
                // Secret file credential. It holds bearer_token, the TMDB API token,
                // so the token is never written in this repository.
                withCredentials([
                    file(
                        credentialsId: 'a81ab8e1-d5be-426a-9efd-806caa3cf290',
                        variable: 'ENV_FILE'
                    )
                ]) {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                        sh '''
                            mkdir -p reports

                            # The collection reads the token from the bearer_token variable,
                            # so the environment file in the credential must define it.
                            if ! grep -q "bearer_token" "$ENV_FILE"; then
                                echo "ERROR: the environment file in this Jenkins credential has no bearer_token value."
                                echo "Update the credential with your Postman environment, which holds the TMDB token."
                                exit 1
                            fi

                            newman run "TMDB.postman_collection.json" \
                                -e "$ENV_FILE" \
                                -r cli,htmlextra \
                                --reporter-htmlextra-export reports/report.html \
                                --reporter-htmlextra-skipHeaders "Authorization"
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            publishHTML(target: [
                allowMissing: true,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'reports',
                reportFiles: 'report.html',
                reportName: 'Newman HTML Report'
            ])

            archiveArtifacts(
                artifacts: 'reports/report.html',
                allowEmptyArchive: true
            )
        }
    }
}
