pipeline {
    agent { label 'linux' }

    tools {
        // Indique ici le nom de ton installation Maven dans Jenkins (probablement M3)
        maven 'M3'
    }

    stages {
        stage('Build') {
            steps {
                echo '=== Phase de Compilation ==='
                // On nettoie et on génère le projet web
                sh 'rm -rf mon-app'
                sh 'mvn archetype:generate -DgroupId=com.exemple -DartifactId=mon-app -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false'
                // On compile l'application
                sh 'mvn -f mon-app/pom.xml clean package'
            }
        }
        
        stage('Test') {
            steps {
                echo '=== Phase de Test validée par Rene ==='
                // On lance les tests Maven
                sh 'mvn -f mon-app/pom.xml test'
            }
        }
    }
}
