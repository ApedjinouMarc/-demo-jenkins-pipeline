// Définition du pipeline Jenkins déclaratif pour un projet Maven

pipeline {
    // L'agent indique sur quelle image Docker ou machine exécuter le pipeline
    agent {
        docker {
            image 'maven:3.9.6-eclipse-temurin-17' // Image Docker Maven + JDK 17
            args '-v /root/.m2:/root/.m2' // (Optionnel) pour réutiliser le cache Maven
        }
    }

    stages {

        // Étape 1 : Clonage du dépôt Git
        stage('Checkout') {
            steps {
                echo '🔹 Clonage du dépôt GitHub...'
                checkout scm // Jenkins clone automatiquement le dépôt lié
            }
        }

        // Étape 2 : Compilation du code
        stage('Build') {
            steps {
                echo '🔹 Compilation du projet Maven...'
                sh 'mvn clean compile'
            }
        }

        // Étape 3 : Exécution des tests unitaires
        stage('Test') {
            steps {
                echo '🔹 Exécution des tests unitaires...'
                sh 'mvn test'
            }

            post {
                always {
                    echo '📊 Publication des résultats de tests...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
    }

    // Étape finale : notifications selon le résultat
    post {
        success {
            echo '✅ Pipeline terminé avec succès !'
        }
        failure {
            echo '❌ Le pipeline a échoué. Vérifie les logs et les tests.'
        }
    }
}
