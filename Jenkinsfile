pipeline {
    agent any
    tools {
        maven "maven-3.9.9"
    }
    stages {
        stage ('checkout stage') {
         steps {
            git branch: 'development', url: 'https://github.com/Amuktha135/maven-webapplication-project-kkfunda.git'
           } //steps close
        } //stage close 
        stage ('Build') {
          steps {
            sh "mvn clean package"
          }
        }  //build close 
        stage ('sonar stage') {
         steps {
             sh "mvn sonar:sonar"
            } //steps close
       } //stage close
       stage ('deploy to nexus'){
        steps{
            sh "mvn deploy"
        } //steps close
       } //nexus close
       stage ('deploy to tomcat') {
        steps{
            deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://http://100.48.197.30:8080')], contextPath: null, war: '**/maven-web-application.war'
        }
       }
    }  //stages close
} // pipeline close 
