pipeline {
    agent any

    environment {
        ANSIBLE_HOST_KEY_CHECKING = 'False'
        ANSIBLE_CONFIG = "${env.WORKSPACE}/ansible.cfg"
    }

    stages {
        stage('Build & Deploy') {
            steps {
                withCredentials([file(credentialsId: 'vault-pass', variable: 'VAULT_PASS_FILE')]) {
                    sh 'ansible-playbook build-and-deploy-r.yml -i inventory.ini --vault-password-file "$VAULT_PASS_FILE"'
                }
            }
        }
    }
}
