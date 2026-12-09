
pipeline {
    agent any

    stages {

        stage('Environment') {
            steps {
                echo '===== 检查运行环境 ====='
                sh 'python3 --version'
                sh 'git --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo '===== 创建 Python 虚拟环境 ====='

                sh '''
                    set -eu

                    python3 -m venv .venv

                    if [ -f requirements.txt ]; then
                        echo "发现 requirements.txt，开始安装依赖"
                        .venv/bin/python -m pip install -r requirements.txt
                    else
                        echo "未发现 requirements.txt，跳过依赖安装"
                    fi

                    .venv/bin/python -m pip --version
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                echo '===== 执行 Python 单元测试 ====='

                sh '.venv/bin/python -m unittest discover -s . -p "test*.py" -v'
            }
        }
    }

    post {
        success {
            echo 'Python 自动化测试全部通过！'
        }

        failure {
            echo '构建失败，请检查控制台日志！'
        }
    }
}
