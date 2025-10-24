pipeline {
    agent any

    stages {
        stage("Build the application") {
            steps {
                bat 'dotnet build'
            }
        }
        
        stage("Run the Tests") {
            steps {
                bat 'dotnet test --no-build --verbosity normal'
            }
        }
    }
    
}