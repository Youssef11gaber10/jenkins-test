
pipeline {
    agent any //any avaialber ci-runner exist

    tools { ///tools ensure these tools exit on agent/slave & put it in path 
    // delcaritive way is easier , no need to define env varialbe and put tool inside of it 
        // make ci-master server Install the Maven version on agent name "youssef-maven"
        // and add it to the PATH to run mvn --version directly not write absolute path.
        maven "youssef-mvn" //get the 
    }


    stages {// define all stages will run on slave /agent
        stage('Build') {
            steps {
                // Get some code from a GitHub repository
                git 'https://github.com/jglick/simple-maven-project-with-tests.git'

                // Run Maven on a Unix agent.
                //we can arun mvn clean package easily because we sure we done in perparation
                // in perparation install mvn on agent & put it into path
                sh "mvn -Dmaven.test.failure.ignore=true clean package"

                // To run Maven on a Windows agent, use
                // bat "mvn -Dmaven.test.failure.ignore=true clean package"
            }

            post {//post action like before script & after script  
                // If Maven was able to run the tests, even if some of the test
                // failed, record the test results and archive the jar file.
                success {
                    junit '**/target/surefire-reports/TEST-*.xml'
                    archiveArtifacts 'target/*.jar'
                }
                failure{
	               sh  'echo "no artifacts were produced" '
                }
                aborted{
                 sh 'echo "pipeline aborted" '
                }
            }
        }
    }
}