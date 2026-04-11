node{
    git_branch = 'main'
    git_url = 'https://github.com/Salah0123/simple-java-app.git'
    def mvnHome = tool 'maven3'
    stage('Checkout'){
        git branch: git_branch, url: git_url
    }
    stage('Build'){
        try {
            sh "${mvnHome}/bin/mvn clean package"
            sh 'echo "Building the application..."'
        } catch (err) {
            error "Build failed: ${err}"
        }
        
    }
    stage('test'){
        if (env.BRANCH_NAME == 'feat') {
            sh 'echo "Running tests for branch ${env.BRANCH_NAME}"'
        } else {
            sh 'echo "Skipping tests for branch ${env.BRANCH_NAME}"'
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