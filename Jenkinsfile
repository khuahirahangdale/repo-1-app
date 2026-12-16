pipeline {
    agent any
    environment {
        GITHUB_TOKEN = credentials('git-pat')
        REPO_OWNER   = 'khuahirahangdale'
        REPO_NAME    = 'repo-1-app'
    }
    stages {
        stage('Checkout Feature Branch & Eval Repo') {
            steps {
                dir('source') {
                    checkout scm
                }
                dir('eval') {
                    git branch: 'main', url: 'https://github.com/khuahirahangdale/repo-2-eval.git'
                }
            }
        }
        stage('Start Feature App & Run Live Tests') {
            steps {
                dir('source') {
                    sh '''
                        # 1. Start the feature-branch Flask app in the background
                        BUILD_ID=dontKillMe nohup python3 app.py > app.log 2>&1 &
                        echo $! > app.pid

                        # 2. Wait 3 seconds for localhost:5000 to bind
                        sleep 3

                        # 3. Run Repo 2's live evaluation script against localhost:5000
                        python3 ../eval/eval_live.py
                    '''
                }
            }
        }
        stage('Analyze Live Report & Merge/Decline PR') {
            when {
                changeRequest()
            }
            steps {
                dir('source') {
                    script {
                        def report = readJSON file: 'live_report.json'
                        def prNumber = env.CHANGE_ID

                        echo "Live Test Score: ${report.score}% | Status: ${report.status} | PR #${prNumber}"

                        if (report.score >= 75) {
                            echo "Live tests passed (>= 75%). Auto-merging PR #${prNumber}..."
                            sh """
                                curl -s -X PUT \
                                  -H "Authorization: token ${GITHUB_TOKEN}" \
                                  -H "Accept: application/vnd.github.v3+json" \
                                  https://api.github.com/repos/${REPO_OWNER}/${REPO_NAME}/pulls/${prNumber}/merge
                            """
                        } else {
                            echo "Live tests failed (< 75%). Auto-declining PR #${prNumber}..."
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
    post {
        always {
            // Stop the local Flask server so port 5000 is clean for the next PR
            dir('source') {
                sh '''
                    if [ -f app.pid ]; then
                        kill -9 $(cat app.pid) 2>/dev/null || true
                        rm -f app.pid
                    fi
                '''
            }
        }
    }
}
