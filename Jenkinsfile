
pipeline {
    agent {
        label "Agent1"
    }

    tools {
        jdk "JDK21"
        maven "Maven3"
    }

    environment {
        NEXUS_SETTINGS = "/home/jenkins/.m2/settings.xml"
        TOMCAT_WEBAPPS = "/var/lib/tomcat9/webapps"
    }

    stages {

        stage("Git Clone") {
            steps {
                git branch: 'feature-1.1',
                    url: 'https://github.com/shaikrehan126/sabear_simplecutomerapp.git'
            }
        }

        stage("SonarCloud Analysis") {
            steps {
                withSonarQubeEnv('SonarQube') {
                    script {
                        def scannerHome = tool 'SonarScanner'
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=ShaikRehan126_sabear_simplecutomerapp \
                            -Dsonar.organization=shaikrehan126 \
                            -Dsonar.sources=src \
                            -Dsonar.java.binaries=target/classes
                        """
                    }
                }
            }
        }

        stage("Maven Compilation") {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage("Nexus Upload") {
            steps {
                sh 'mvn deploy -DskipTests -s $NEXUS_SETTINGS'
            }
        }

        stage("Deploy on Tomcat") {
            steps {
                sh '''
                    cp target/SimpleCustomerApp-*.war $TOMCAT_WEBAPPS/SimpleCustomerApp.war
                    sudo /usr/bin/systemctl restart tomcat9
                '''
            }
        }
    }

    post {
        success {
            slackSend(
                channel: '#jenkins-build',
                color: 'good',
                message: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER} deployed successfully."
            )
        }

        failure {
            slackSend(
                channel: '#jenkins-build',
                color: 'danger',
                message: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}. Check Jenkins console output."
            )
        }
    }
}
