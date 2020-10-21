# Gfw demo

## Jon

```json
 {
      "id":"bokerdinerak4",
      "online":123.1231,
      "status":123.231,
      "mode":123.021,
      "time":123.021,
      "altitude":32.12,
      "speed":42.12,
      "track":12.32,
      "pdop":21.12,
      "longitude":123.321,
      "latitude":321.12,
      "dateStamp":"cerol",
      "device":"dev112",
      "sateliteUsed":123.231
    }
```

```groovy
pipeline {
    agent any

   
    stages {
        stage('Build') {
            steps {
                // Get some code from a GitHub repository
                git 'https://github.com/faoziaziz/gfw-demo.git'

                // Run Maven on a Unix agent.
                sh "mvn -Dmaven.test.failure.ignore=true clean package"

                // To run Maven on a Windows agent, use
                // bat "mvn -Dmaven.test.failure.ignore=true clean package"
            }

            post {
                // If Maven was able to run the tests, even if some of the test
                // failed, record the test results and archive the jar file.
                success {
                    junit '**/target/surefire-reports/TEST-*.xml'
                    archiveArtifacts 'target/*.jar'
                    sh 'java -jar target/*.jar'
                }
            }
        }
    }
}

```
