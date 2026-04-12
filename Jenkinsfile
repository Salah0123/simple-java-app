// node{
//     git_branch = 'main'
//     git_url = 'https://github.com/Salah0123/simple-java-app.git'
//     def mvnHome = tool 'maven3'
//     stage('Checkout'){
//         git branch: git_branch, url: git_url
//     }
//     stage('Build'){
//         try {
//             sh "${mvnHome}/bin/mvn clean package"
//             sh 'echo "Building the application..."'
//         } catch (err) {
//             error "Build failed: ${err}"
//         }
        
//     }
//     stage('test'){
//     if (git_branch == 'feat') { 
//             sh "echo 'Running tests for branch ${git_branch}'"
//         } else {
//             sh "echo 'Skipping tests for branch ${git_branch}'"
//         }
//     }
// }


pipeline{
    agent {
        label 'aws-agent'
    }
    stages{
        stage('Build'){
            steps{
                script{
                    sh 'mvn clean package'
                    echo 'Building the application...'
                }
            }
        }
        stage('Test'){
            steps{
                script{
                    echo 'Running tests...'
                }
            }
        }
        stage('Deploy'){
            steps{
                script{
                    echo 'Deploying the application...'
                }
            }
        }
    }
    post {
        success {
            slackSend(
                color: 'good', 
                channel: '#ci_cd', 
                message: "✅ Started: ${env.JOB_NAME} Build #${env.BUILD_NUMBER} - Check it here: ${env.BUILD_URL}",
                teamDomain: 'hossam-6vy2951', 
                tokenCredentialId: 'slack-notifications'
            )
        }
        failure {
            slackSend(
                color: 'danger', 
                channel: '#ci_cd', 
                message: "❌ Failed: ${env.JOB_NAME} Build #${env.BUILD_NUMBER} - Details: ${env.BUILD_URL}",
                teamDomain: 'hossam-6vy2951', 
                tokenCredentialId: 'slack-notifications'
            )
        }
    }

}




























// pipeline{
//     agent{
//         label 'aws-agent'
//     }
//     stages{
//         stage('build'){
//             steps{
//                 script{
//                     sh 'docker build -t java-app .'
//                 }
//             }
//         }

//         stage('push'){
//             steps{
//                 script{
//                     withCredentials([usernamePassword(credentialsId: 'docker-hub', passwordVariable: 'Password', usernameVariable: 'Username')]) {
//                     sh 'docker login --username $Username --password $Password'
//                     sh 'docker tag java-app $Username/java-app'
//                     sh 'docker push $Username/java-app'
//                     }
//                 }
//             }
//         }

//         stage('deploy'){
//             steps{
//                 script{
//                     withAWS(credentials: 'aws-cli', region: 'us-east-2') {
//                     sh 'aws eks update-kubeconfig --region us-east-2 --name eks'
//                     sh 'kubectl apply -f ./k8s/deployment.yaml'
//                     }
//                 }
//             }
//         }
//     }
// }