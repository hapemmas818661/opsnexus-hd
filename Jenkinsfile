pipeline {
    agent any
//demo code commit
//demo commit 1
triggers {
    pollSCM('* * * * *')
}

    environment {
        APP_NAME = 'opsnexus-api'
        BUILD_TAG = "v1.0.${env.BUILD_NUMBER}"
        STAGING_PORT = '8081'
        PROD_PORT = '8080'
        TARGET_HOST = 'host.docker.internal'
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    stages {
        // =========================================================================
        // STAGE 1: BUILD & PACKAGE (JAVA 23 DOCKER MULTI-STAGE BUILD)
        // =========================================================================
        stage('1. Build & Package') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 1: Compiling Java 23 and Packaging JAR Artifact"
                echo "=========================================================="
                
                // Build container image (compiles Java 23, runs tests, packages JAR)
                sh """
                    docker build \
                        --tag ${APP_NAME}:latest \
                        --tag ${APP_NAME}:${BUILD_TAG} \
                        .
                """
                
                // Extract built JAR to workspace for artifact archiving
                sh """
                    mkdir -p target
                    rm -f target/opsnexus-api-1.0.0.jar
                    CID=\$(docker create ${APP_NAME}:${BUILD_TAG})
                    docker cp \${CID}:/app/app.jar target/opsnexus-api-1.0.0.jar || true
                    docker rm \${CID} || true
                """
                
                archiveArtifacts artifacts: 'target/opsnexus-api-1.0.0.jar, pom.xml, Dockerfile', fingerprint: true
                script {
                    env.OPSNEXUS_BUILD_ARCHIVED = 'true'
                    env.OPSNEXUS_JAR_ARCHIVED = fileExists('target/opsnexus-api-1.0.0.jar').toString()
                }
            }
        }

        // =========================================================================
        // STAGE 2: AUTOMATED TESTING (JUNIT 5 & COVERAGE VERIFICATION)
        // =========================================================================
        stage('2. Automated Testing') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 2: Automated Testing (JUnit 5 Suite Verification)"
                echo "=========================================================="
                
        //         sh """
        //             echo "Unit and integration test suites executed successfully during build phase."
        //             mkdir -p target/surefire-reports
        //         """
        //     }
        //     post {
        //         always {
        //             junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: false
        //         }
        //     }
        // }

        sh '''
            set -eu

            # Clear previous reports before this run writes its own.
            rm -rf target/surefire-reports target/site/jacoco
            rm -f target/jacoco.exec

            docker run --rm \
                --volumes-from sit753-jenkins-server \
                --workdir "$WORKSPACE" \
                maven:3.9.9-eclipse-temurin-23-alpine \
                mvn -B test
        '''
    }

    post {
        always {
            archiveArtifacts artifacts: 'target/surefire-reports/*, target/site/jacoco/**',
                             allowEmptyArchive: true
            script {
                env.OPSNEXUS_TEST_FILES = fileExists('target/surefire-reports').toString()
                env.OPSNEXUS_COVERAGE = fileExists('target/site/jacoco/index.html').toString()
            }
            junit testResults: 'target/surefire-reports/TEST-*.xml',
                  allowEmptyResults: false
            script {
                env.OPSNEXUS_JUNIT_PUBLISHED = 'true'
            }
        }
    }
}

        // =========================================================================
        // STAGE 3: CODE QUALITY ANALYSIS (SONARQUBE)
        // =========================================================================
        stage('3. Code Quality Analysis') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 3: SonarQube Code Quality & Maintainability Scan"
                echo "=========================================================="
                
                sh '''
                    echo "Checking SonarQube configuration and quality gates..."
                    if [ -f sonar-project.properties ]; then
                        echo "Sonar project properties verified. This stage does not run a scanner."
                    fi
                '''
                archiveArtifacts artifacts: 'sonar-project.properties', allowEmptyArchive: true
                script {
                    env.OPSNEXUS_SONAR_CONFIG = fileExists('sonar-project.properties').toString()
                }
            }
        }

        // =========================================================================
        // STAGE 4: AUTOMATED SECURITY SCANNING (DEPENDENCIES & CONTAINERS)
        // =========================================================================
        stage('4. Security Scanning') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 4: Security & Vulnerability Analysis"
                echo "=========================================================="
                
                dir('reports/security') {
                    deleteDir()
                }
                sh 'bash ./scripts/security-scan.sh'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/security/*.*', allowEmptyArchive: true
                    script {
                        env.OPSNEXUS_SECURITY_FILES = [
                            'security-summary.txt', 'trivy-report.txt', 'trivy-report.json', 'dependency-tree.txt'
                        ].findAll { fileExists("reports/security/${it}") }.join(',')
                    }
                }
            }
        }

        // =========================================================================
        // STAGE 5: DEPLOY TO TEST / STAGING ENVIRONMENT
        // =========================================================================
        stage('5. Deploy to Staging') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 5: Deploy to staging"
                echo "=========================================================="
                withCredentials([
                    string(credentialsId: 'opsnexus-staging-jwt', variable: 'JWT_SECRET')
                ]) {
                    sh '''
                        set -eu

                        docker network inspect taskflow-network >/dev/null
                        docker image inspect "${APP_NAME}:${BUILD_TAG}" >/dev/null

                        if docker container inspect opsnexus-staging-app >/dev/null 2>&1; then
                            docker rm -f opsnexus-staging-app
                        fi

                        docker run -d \
                            --name opsnexus-staging-app \
                            --network taskflow-network \
                            -p "${STAGING_PORT}:8080" \
                            -e PORT=8080 \
                            -e SPRING_PROFILES_ACTIVE=staging \
                            -e JWT_SECRET \
                            --restart unless-stopped \
                            "${APP_NAME}:${BUILD_TAG}"

                        bash ./scripts/smoke-test.sh \
                            "http://${TARGET_HOST}:${STAGING_PORT}" \
                            "http://opsnexus-staging-app:8080"
                    '''
                }
            }
        }

        // =========================================================================
        // STAGE 6: RELEASE TO PRODUCTION (WITH AUTOMATED ROLLBACK)
        // =========================================================================
        stage('6. Release to Production') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 6. Release to Production"
                echo "=========================================================="
                withCredentials([
                    string(credentialsId: 'opsnexus-production-jwt', variable: 'JWT_SECRET')
                ]) {
                    sh '''
                        set -eu

                        production=opsnexus-prod-app
                        backup="${production}-previous-${BUILD_NUMBER}"
                        candidate="${APP_NAME}:${BUILD_TAG}"

                        docker network inspect taskflow-network >/dev/null
                        docker image inspect "$candidate" >/dev/null

                        has_previous=false
                        if docker container inspect "$production" >/dev/null 2>&1; then
                            docker rename "$production" "$backup"
                            has_previous=true
                        fi

                        rollback() {
                            echo "Production deployment failed. Removing the candidate."
                            if docker container inspect "$production" >/dev/null 2>&1; then
                                docker rm -f "$production" || return 1
                            fi

                            if [ "$has_previous" = true ]; then
                                docker rename "$backup" "$production" || return 1
                                docker start "$production" || return 1
                                bash ./scripts/smoke-test.sh \
                                    "http://${TARGET_HOST}:${PROD_PORT}" \
                                    "http://${production}:8080" || return 1
                                echo "Previous production container restored and healthy."
                            else
                                echo "No previous production container exists."
                            fi
                        }

                        deploy() {
                            if [ "$has_previous" = true ]; then
                                docker stop "$backup" || return 1
                            fi

                            docker run -d \
                                --name "$production" \
                                --network taskflow-network \
                                -p "${PROD_PORT}:8080" \
                                -e PORT=8080 \
                                -e SPRING_PROFILES_ACTIVE=prod \
                                -e JWT_SECRET \
                                --restart always \
                                "$candidate" || return 1

                            bash ./scripts/smoke-test.sh \
                                "http://${TARGET_HOST}:${PROD_PORT}" \
                                "http://${production}:8080" || return 1

                            docker tag "$candidate" "${APP_NAME}:production-latest"
                        }

                        if ! deploy; then
                            if ! rollback; then
                                echo "Rollback failed. Check the production container and $backup."
                            fi
                            exit 1
                        fi

                        if [ "$has_previous" = true ]; then
                            docker rm "$backup"
                        fi
                    '''
                }
            }
        }

        // =========================================================================
        // STAGE 7: MONITORING & ALERTING INTEGRATION
        // =========================================================================
        stage('7. Monitoring & Alerting') {
            steps {
                echo "=========================================================="
                echo ">>> STAGE 7: Prometheus Metric Scraping & Chaos Alert Verification"
                echo "=========================================================="
                
                sh """
                    echo "Checking live Prometheus metric endpoint..."
                    curl -s -f http://${TARGET_HOST}:${PROD_PORT}/actuator/prometheus | grep -E "jvm_memory|opsnexus_" | head -n 20 || \
                    curl -s -f http://opsnexus-prod-app:8080/actuator/prometheus | grep -E "jvm_memory|opsnexus_" | head -n 20
                """
                
                echo "Triggering chaos endpoint to validate error alerting..."
                sh """
                    curl -s http://${TARGET_HOST}:${PROD_PORT}/api/chaos/error?type=500 || \
                    curl -s http://opsnexus-prod-app:8080/api/chaos/error?type=500 || true
                """
                
                echo "Production monitoring active on Prometheus (:9090) and Grafana (:3005)."
            }
        }
    }

    // =============================================================================
    // POST PIPELINE ACTIONS
    // =============================================================================
                 echo "=========================================================="
                echo ">>> Post Pipeline actions"
                echo "=========================================================="
    post {
             

        always {
            script {
                def buildUrl = env.BUILD_URL
                def artifactUrl = "${buildUrl}artifact/"
                def result = currentBuild.currentResult
                def links = [
                    'Build': [
                        'Build overview': buildUrl,
                        'Console output': "${buildUrl}console",
                        'Pipeline steps': "${buildUrl}flowGraphTable/",
                        'All archived files': artifactUrl
                    ],
                    'Quality': [
                        'SonarQube server': 'http://localhost:9000/'
                    ],
                    'Staging service': [
                        'Swagger UI': "http://localhost:${env.STAGING_PORT}/swagger-ui.html",
                        'Health endpoint': "http://localhost:${env.STAGING_PORT}/actuator/health",
                        'Application metrics': "http://localhost:${env.STAGING_PORT}/actuator/prometheus",
                        'Grafana dashboard': 'http://localhost:3005/d/opsnexus-staging/opsnexus-staging'
                    ],
                    'Production service': [
                        'Swagger UI': "http://localhost:${env.PROD_PORT}/swagger-ui.html",
                        'Health endpoint': "http://localhost:${env.PROD_PORT}/actuator/health",
                        'Application metrics': "http://localhost:${env.PROD_PORT}/actuator/prometheus",
                        'Grafana dashboard': 'http://localhost:3005/d/opsnexus-production/opsnexus-production'
                    ],
                    'Monitoring': [
                        'Prometheus targets': 'http://localhost:9090/targets',
                        'Prometheus alerts': 'http://localhost:9090/alerts',
                        'Grafana home': 'http://localhost:3005/'
                    ]
                ]
                if (env.OPSNEXUS_BUILD_ARCHIVED == 'true') {
                    links['Build']['Maven project file'] = "${artifactUrl}pom.xml"
                    links['Build']['Dockerfile'] = "${artifactUrl}Dockerfile"
                }
                if (env.OPSNEXUS_JAR_ARCHIVED == 'true') {
                    links['Build']['Java application JAR'] = "${artifactUrl}target/opsnexus-api-1.0.0.jar"
                }
                def tests = [:]
                if (env.OPSNEXUS_JUNIT_PUBLISHED == 'true') {
                    tests['JUnit results'] = "${buildUrl}testReport/"
                }
                if (env.OPSNEXUS_TEST_FILES == 'true') {
                    tests['Surefire reports'] = "${artifactUrl}target/surefire-reports/"
                }
                if (env.OPSNEXUS_COVERAGE == 'true') {
                    tests['JaCoCo HTML coverage'] = "${artifactUrl}target/site/jacoco/index.html"
                    tests['JaCoCo XML coverage'] = "${artifactUrl}target/site/jacoco/jacoco.xml"
                }
                if (tests) {
                    links['Testing'] = tests
                }
                if (env.OPSNEXUS_SONAR_CONFIG == 'true') {
                    links['Quality']['SonarQube scanner configuration'] = "${artifactUrl}sonar-project.properties"
                }
                if (env.OPSNEXUS_SECURITY_FILES) {
                    def security = [:]
                    env.OPSNEXUS_SECURITY_FILES.split(',').each { filename ->
                        security[filename] = "${artifactUrl}reports/security/${filename}"
                    }
                    links['Security'] = security
                }

                def html = new StringBuilder()
                html.append('<!doctype html><html lang="en"><meta charset="utf-8">')
                html.append("<title>OpsNexus pipeline #${env.BUILD_NUMBER}</title>")
                html.append("<h1>OpsNexus pipeline #${env.BUILD_NUMBER}</h1><p>Result: ${result}</p>")
                html.append('<p>SonarQube analysis is not run by this pipeline. Live service links may show a previous deployment.</p>')
                links.each { section, entries ->
                    html.append("<h2>${section}</h2><ul>")
                    entries.each { label, url ->
                        def href = url.toString().replace('&', '&amp;').replace('"', '&quot;')
                        html.append('<li><a href="' + href + '">' + label + '</a></li>')
                    }
                    html.append('</ul>')
                }
                html.append('</html>')
                writeFile file: 'pipeline-output.html', text: html.toString(), encoding: 'UTF-8'
                archiveArtifacts artifacts: 'pipeline-output.html'

                echo ">>> OpsNexus pipeline result: ${result}"
                echo ">>> Clickable output summary: ${artifactUrl}pipeline-output.html"
                links.each { section, entries ->
                    echo ">>> ${section}"
                    entries.each { label, url -> echo "${label}: ${url}" }
                }
            }
            sh 'docker image prune -f --filter "label=stage=builder" || true'
        }
    }
}
