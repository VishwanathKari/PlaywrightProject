pipeline {
  agent any
  environment { CI = 'true' }
  stages {
    stage('Checkout') { steps { checkout scm } }

    stage('Install Node modules') {
      steps {
        powershell 'npm ci'
      }
    }

    stage('Install Playwright browsers') {
      steps {
        powershell 'npx playwright install --with-deps'
      }
    }

    stage('Run tests') {
      steps {
        // run serial (single worker) and produce junit + playwright artifacts
        powershell 'npx playwright test --workers=1 --reporter=list --reporter=junit --output=test-results'
      }
    }

    stage('Generate Allure report') {
      steps {
        // requires allure-commandline as devDependency or installed on agent
        powershell 'npx allure generate .\\allure-results --clean -o .\\allure-report || exit 0'
      }
    }

    stage('Archive artifacts') {
      steps {
        archiveArtifacts artifacts: 'allure-report/**, allure-results/**, test-results/**, playwright-report/**', fingerprint: true
      }
    }
  }
  post {
    always {
      junit allowEmptyResults: true, testResults: '**/junit-*.xml'
    }
  }
}