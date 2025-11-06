pipeline {
  agent any
  tools {
    jdk 'JDK17'            // name as defined in Tools
    maven 'Maven 3.9.x'    // name as defined in Tools
  }
  options { timestamps() }
  triggers { githubPush() } // build on push via webhook

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build & Unit Tests') {
      steps { sh 'mvn -B -DskipTests=false clean verify' }
      post {
        always { junit 'target/surefire-reports/*.xml' }
      }
    }
    stage('Package Artifact') {
      steps {
        archiveArtifacts artifacts: 'target/*.jar, target/*.war', onlyIfSuccessful: true
      }
    }
    // Sonar will be added in Step 3
  }

  post {
    success { echo "Build OK: ${env.BUILD_URL}" }
    failure { echo "Build FAILED: ${env.BUILD_URL}" }
  }
}
