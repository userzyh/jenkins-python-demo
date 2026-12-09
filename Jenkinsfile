
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo '===== 拉取 GitHub 代码 ====='
                checkout scm
            }
        }

        stage('Environment') {
            steps {
                echo '===== 检查运行环境 ====='
                sh 'python3 --version'
                sh 'git --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo '===== 检查并安装 Python 依赖 ====='
                sh '''
                    if [ -f requirements.txt ]; then
                        echo "发现 requirements.txt"
                        python3 -m pip --version
                        python3 -m pip install --user -r requirements.txt
                    else
                        echo "未发现 requirements.txt"
                        echo "当前项目无需安装第三方依赖"
                    fi
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                echo '===== 执行 Python 单元测试 ====='
                sh '''
                    set +e
                    python3 -m unittest discover -v > unittest.log 2>&1
                    TEST_STATUS=$?
                    cat unittest.log
                    exit $TEST_STATUS
                '''
            }
        }
    }

    post {
        always {
            echo '===== 保存测试日志 ====='
            archiveArtifacts artifacts: 'unittest.log',
                             allowEmptyArchive: true
        }

        success {
            echo 'Python 自动化测试全部通过！'
        }

        failure {
            echo '构建失败，请检查控制台日志！'
        }
    }
}
