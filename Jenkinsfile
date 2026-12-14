pipeline {
    agent any
    environment {
        GITHUB_TOKEN = credentials('git-pat')
        REPO_OWNER   = 'khuahirahangdale'
        REPO_NAME    = 'repo-1-app'
    }
    stages {
        stage('Checkout Source & Evaluation Repos') {
            steps {
                dir('source') {
                    checkout scm
                }
                dir('eval') {
                    git branch: 'main', url: 'https://github.com/khuahirahangdale/repo-2-eval.git'
                }
            }
        }
        stage('Run Static Code Evaluation') {
            steps {
                dir('source') {
                    sh 'python3 ../eval/eval_code.py'
                }
            }
        }
        stage('Analyze Report & Auto-Merge or Decline PR') {
            when {
                changeRequest()
            }
            steps {
                dir('source') {
                    script {
                        def report = readJSON file: 'report.json'
                        def prNumber = env.CHANGE_ID

                        echo "Evaluation Score: ${report.score}% | Status: ${report.status} | PR #${prNumber}"

                        if (report.score >= 75) {
                            echo "Score >= 75%. Auto-merging PR #${prNumber}..."
                            sh """
                                curl -s -X PUT \
                                  -H "Authorization: token ${GITHUB_TOKEN}" \
                                  -H "Accept: application/vnd.github.v3+json" \
                                  https://api.github.com/repos/${REPO_OWNER}/${REPO_NAME}/pulls/${prNumber}/merge
                            """
                        } else {
                            echo "Score < 75%. Auto-declining PR #${prNumber}..."
                            sh """
                                curl -s -X PATCH \
                                  -H "Authorization: token ${GITHUB_TOKEN}" \
                                  -H "Accept: application/vnd.github.v3+json" \
                                  -d '{"state":"closed"}' \
                                  https://api.github.com/repos/${REPO_OWNER}/${REPO_NAME}/pulls/${prNumber}
                            """
                        }
                    }
                }
            }
        }
    }
}
