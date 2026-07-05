stage('OWASP Dependency-Check') {
    steps {
        sh '''
        mkdir -p reports

        docker run --rm \
          -v $WORKSPACE:/src \
          -v $WORKSPACE/reports:/report \
          owasp/dependency-check:latest \
          --scan /src \
          --format HTML \
          --out /report
        '''
    }
}
