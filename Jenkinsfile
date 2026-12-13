pipeline{
    
    agent any
    
    stages{
        
        stage("build"){
            steps{
                echo("build the project")
            }
        }
        
        
        stage("Deploy to QA"){
            steps{
                echo("deploy to QA")
            }
        }
		
		stage("Pull Docker Image"){
            steps{
              powershell 'docker pull vrushabh0709/gorestdddifferentfolder:1.0'
            }
        }
        
        stage("Run regression API test cases on QA"){
            steps{
             powershell 'docker run -v ${pwd}/newman:/app/results vrushabh0709/gorestdddifferentfolder:1.0'
            }
        }
        
       stage('Publish HTML Extra Report') {
           steps {
        publishHTML([
            allowMissing: false,
            alwaysLinkToLastBuild: false,
            keepAll: true,
            reportDir: 'newman',
            reportFiles: 'gorest.html',
            reportName: 'HTML Extra API Report',
            reportTitles: ''
        ])
    }
}
       
        stage("Deploy to PROD"){
            steps{
                echo("deploy to PROD")
            }
        }
        
        
        
    }
    
    
}