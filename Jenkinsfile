pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Setup') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/pip install pytest
                '''
            }
        }
        stage('Test') {
            steps {
                sh '.venv/bin/pytest test_app.py -v'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    mkdir -p "$WORKSPACE/data"

                    if [ -f flask.pid ]; then
                        kill "$(cat flask.pid)" 2>/dev/null || true
                        sleep 2
                    fi
                    nohup env \
                        DATA_DIR="$WORKSPACE/data" \
                        JENKINS_NODE_COOKIE=dontKillMe \
                        .venv/bin/flask --app app run \
                        --host 0.0.0.0 --port 5001 \
                        > flask.log 2>&1 &
                    echo $! > flask.pid
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    for i in $(seq 1 10); do
                        if curl -f http://localhost:5001; then
                            break
                        fi
                        sleep 3
                    done
                    curl -f http://localhost:5001
                    echo "$BUILD_NUMBER" > version.txt
                '''
                archiveArtifacts artifacts: 'app.py,requirements.txt,version.txt'
            }
        }
    }
}

