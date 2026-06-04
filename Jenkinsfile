pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        S3_BUCKET = 'harika8383'
        CLOUDFRONT_DISTRIBUTION_ID = 'E2TN9WD4R9W1UR'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/HarikaChelluboina/terraform-s3-bucket-create-and-host-static-website-IaC-code-in-HCL--project.git'
            }
        }

        stage('Verify Files') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Deploy to S3') {
            steps {

                withAWS(credentials: 'aws-credentials', region: 'us-east-1') {

                    sh '''
                    aws s3 sync . s3://$S3_BUCKET --delete \
                    --exclude ".git/*" \
                    --exclude "Jenkinsfile"
                    '''
                }
            }
        }

        stage('Invalidate CloudFront Cache') {
            steps {

                withAWS(credentials: 'aws-credentials', region: 'us-east-1') {

                    sh '''
                    aws cloudfront create-invalidation \
                    --distribution-id $CLOUDFRONT_DISTRIBUTION_ID \
                    --paths "/*"
                    '''
                }
            }
        }
    }

    post {

        success {
            echo 'Website deployed successfully to S3 and CloudFront cache cleared'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
