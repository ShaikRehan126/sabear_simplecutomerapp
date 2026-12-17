node('Agent1') {

    try {

        // Configure JDK and Maven
        def jdkHome = tool 'JDK21'
        def mavenHome = tool 'Maven3'

        env.JAVA_HOME = jdkHome
        env.PATH = "${jdkHome}/bin:${mavenHome}/bin:${env.PATH}"

        stage('Git Clone') {
            git branch: 'feature-1.1',
                url: 'https://github.com/shaikrehan126/sabear_simplecutomerapp.git'
        }

        stage('Maven Compilation') {
            sh 'mvn clean package -DskipTests'
        }

        stage('SonarCloud Analysis') {
            withSonarQubeEnv('SonarQube') {

                def scannerHome = tool 'SonarScanner'

                sh """
                    ${scannerHome}/bin/sonar-scanner \
                    -Dsonar.projectKey=ShaikRehan126_sabear_simplecutomerapp \
                    -Dsonar.organization=shaikrehan126\
                    -Dsonar.sources=src \
                    -Dsonar.java.binaries=target/classes
                """
            }
        }

        stage('Nexus Upload') {
            sh '''
                mvn deploy -DskipTests \
                -s /home/jenkins/.m2/settings.xml
            '''
        }

        stage('Deploy on Tomcat') {
            sh '''
                cp target/SimpleCustomerApp-*.war \
                /var/lib/tomcat9/webapps/SimpleCustomerApp.war

                sudo /usr/bin/systemctl restart tomcat9
            '''
        }

        currentBuild.result = 'SUCCESS'

        slackSend(
            channel: '#jenkins-build',
            color: 'good',
            message: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER} deployed successfully."
        )

    } catch (Exception e) {

        currentBuild.result = 'FAILURE'

        slackSend(
            channel: '#jenkins-build',
            color: 'danger',
            message: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}. Check console output."
        )

        throw e
    }
}
