pipeline {
    agent any

    stages {
        stage('Verify Postman CLI') {
            steps {
                bat 'postman.cmd --version'
            }
        }

        stage('Execute API Tests') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'gorest-token',
                        variable: 'GOREST_TOKEN'
                    )
                ]) {
                    bat '''
                        @echo off
                        if not exist reports mkdir reports
                        if exist reports/ExecutionReport.html del reports\\ExecutionReport.html
                        if exist reports/TestResults.xml del reports\\TestResults.xml

                        call postman.cmd collection run "collections/CustomerLifecycle.postman_collection.json" -e "environments/GoRest.postman_environment.json" --env-var "tokenID=Bearer %GOREST_TOKEN%" -r cli,html,junit --reporter-html-export "reports/ExecutionReport.html" --reporter-html-omitAllHeadersAndBody --reporter-junit-export "reports/TestResults.xml"
                    '''
                }
            }
        }
    }

    post {
        always {
            junit 'reports/TestResults.xml'
            archiveArtifacts artifacts: 'reports/ExecutionReport.html'
        }

        success {
            echo 'API Automation Tests Passed Successfully'
        }

        failure {
            echo 'API Automation Execution Failed'
        }
    }
}