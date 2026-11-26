pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'dockernavaneeth/complaintbox'
        APP_PORT = '8020'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Start Application') {
    steps {
        sh '''
            docker compose up -d --build

            echo "Waiting for MySQL to become ready..."

            DB_READY=false

            for i in $(seq 1 60); do
                if docker compose exec -T db sh -c \
                  'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" --silent' \
                  > /dev/null 2>&1; then
                    echo "MySQL is ready!"
                    DB_READY=true
                    break
                fi

                echo "Waiting for MySQL... attempt $i/60"
                sleep 5
            done

            if [ "$DB_READY" != "true" ]; then
                echo "MySQL failed to become ready"
                docker compose logs db
                exit 1
            fi

            echo "Applying Django migrations..."
            docker compose exec -T web python manage.py migrate

            echo "Checking ComplaintBox application..."

            for i in $(seq 1 30); do
                if curl -fsS http://127.0.0.1:${APP_PORT}/ > /dev/null; then
                    echo "ComplaintBox is responding!"
                    exit 0
                fi

                sleep 5
            done

            docker compose logs web
            exit 1
        '''
    }
}

        stage('OWASP ZAP DAST') {
            steps {
                sh '''
                    mkdir -p zap-reports

                    docker run --rm --network host \
                      -v "$WORKSPACE/zap-reports:/zap/wrk/:rw" \
                      zaproxy/zap-stable \
                      zap-baseline.py \
                      -t http://127.0.0.1:${APP_PORT}/ \
                      -m 3 -I \
                      -r zap_report_complaintbox.html \
                      -J zap_report_complaintbox.json \
                      -w zap_report_complaintbox.md
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                        docker tag complaintbox-web:latest ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker tag complaintbox-web:latest ${DOCKER_IMAGE}:latest

                        echo "$DOCKERHUB_PASS" | docker login \
                          -u "$DOCKERHUB_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'zap-reports/*',
                             allowEmptyArchive: true

            sh 'docker compose down || true'
        }
    }
}
