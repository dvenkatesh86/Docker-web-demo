pipeline{
    agent any   

    stages{
        stage('Clone Repository'){
            steps{
                git 'https://github.com/dvenkatesh86/git_dir_demo.git'
            }
        }
        stage('Build Docker Image'){
            steps{
                bat 'docker build -t my-app-image .'
            }
        }
        stage('Run Docker Container'){
            steps{
                bat 'docker run -d -p 8090:80 my-app-image'
            }
        }
    }
}