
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

        stage('Unit Tests') {
            steps {
                echo '===== 执行 Python 单元测试 ====='
                sh 'python3 -m unittest -v'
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
