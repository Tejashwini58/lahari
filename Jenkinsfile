pipeline{
  agent any
  environment{
    REGISTRY = "localhost:5000"
    IMAGE_NAME = "abh-app"
  }
  stages{
    stage('1.checkout code'){
      steps{
        checkout scm
      }
    }
    stage('2.build and test'){
      steps{
        bat 'C:\Users\DELL\AppData\Local\Microsoft\WindowsApps\python.exe'
      }
    }
    stage('3.build and tag docker image){
      steps{
        bat " docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
      }
          }
          stage('4.push image to registry'){
            steps{
              bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
          }
          post{
            success{
              echo '"success"
            }
          }
          }
    
  
