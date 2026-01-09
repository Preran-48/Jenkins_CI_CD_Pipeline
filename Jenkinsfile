pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                git branch: 'main', url: 'https://github.com/Preran-48/spring-framework-petclinic.git'
            }
        }
        stage('test') {
            steps {
                sh 'mvn clean test'
            }
        }
        stage('Sonar_Test') {
            steps {
               withSonarQubeEnv(installationName:'sonar', credentialsId: 'sonar-e1') {
                     sh 'mvn sonar:sonar'
                }
            }
        }
        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
        stage('Nexus_Test') {
            steps {
              nexusArtifactUploader artifacts: [[artifactId: 'spring-framework-petclinic', classifier: '', file: 'target/petclinic.war', type: 'war']], credentialsId: 'nexus', groupId: 'org.springframework.samples', nexusUrl: '3.110.190.199:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'nexux_repo', version: '6.2.8'
            }
        }
        stage('Tomcat') {
            steps {
                sh 'scp /var/lib/jenkins/workspace/cicdpipline/target/petclinic.war ubuntu@3.111.169.9:/home/ubuntu/apache-tomcat-11.0.15/webapps'
            }
        }
    }
}
