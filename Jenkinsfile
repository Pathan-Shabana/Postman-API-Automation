pipeline {
    agent any

    environment {
        PATH = "C:\\Program Files\\PostmanCLI;${env.PATH}"
    }

    stages {
        stage('Verify Postman CLI') {
            steps {
                dir('reports') {
                    deleteDir()
                }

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

                        call postman.cmd collection run "collections/CustomerLifecycle.postman_collection.json" -e "environments/GoRest.postman_environment.json" --env-var "tokenID=Bearer %GOREST_TOKEN%" -r cli,html,junit --reporter-html-export "reports/ExecutionReport.html" --reporter-html-omitAllHeadersAndBody --reporter-junit-export "reports/TestResults.xml"
                    '''
                }
            }
        }
    }

    post {
        always {
            script {
                if (fileExists('reports/TestResults.xml')) {
                    junit 'reports/TestResults.xml'
                } else {
                    echo 'JUnit report was not generated'
                }

                if (fileExists('reports/ExecutionReport.html')) {
                    archiveArtifacts artifacts: 'reports/ExecutionReport.html'
                } else {
                    echo 'HTML report was not generated'
                }
            }
        }

        success {
            echo 'API Automation Tests Passed Successfully'
        }

        failure {
            echo 'API Automation Execution Failed'
        }
    }
}