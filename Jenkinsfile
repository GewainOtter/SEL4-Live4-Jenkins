pipeline {
  agent any
  // environment {
    // Define environment variables here
    // NGINX_IMAGE = "nginx:latest"
    // parameters {
      // Define parameters here
      // string(name: 'PARAM_NAME', defaultValue: 'default_value', description: 'Parameter description')
      //}
    //options {
      // Define pipeline options here
      // timestamps()
      // timeout(time: 1, unit: 'HOURS')
      // retry(3)
    //}
  //}
  stages {
    stage('Make a directory called test'){
      options {
        // Define stage options here
        retry(2)
      }
      steps {
        // sh "mkdir test"
        sh """
          if [ ! -d "test" ]; then
            mkdir test
          else
            echo "Directory 'test' already exists."
          fi
        """
      }
    }
    stage('Add a file called file1.txt to the test directory'){
      steps {
        sh "touch test/file1.txt"
      }
    }
    // stage('Pipeline Stages'){
    //   steps {
    //     sh "ls"
    //   }
    // }
    // stage('second stage'){
    //   steps {
    //     sh "pwd"
    //   }
    // }
  }
  post {
    always {
      // Define post actions here
      archiveArtifacts artifacts: 'test/file1.txt', allowEmptyArchive: true
    }
  }
}
