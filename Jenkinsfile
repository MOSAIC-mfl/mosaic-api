// Deploy the live MOSAIC API on the CIAT server (docs/deployment.md).
//
//   1. SSH to the server.
//   2. Update /opt/mosaic-api to origin/main (clone it the first time) and install the pinned
//      dependencies into the conda environment "mosaic-api" (deploy/server.sh install).
//   3. Harvest every source into state/snapshot.json (deploy/server.sh harvest). A source that
//      fails keeps its previous records; the build is then UNSTABLE (yellow), not failed.
//   4. Restart the API on port 4201 and wait for /health (deploy/server.sh restart).
//
// When it runs:
//   - on every push to main (pollSCM, within 15 minutes): always deploys;
//   - every 15 minutes (cron): first asks the server whether there is anything new
//     (deploy/server.sh check). It deploys only when the published catalogue changed since the last
//     harvest (a merge in the catalogue, read from its manifest.json) or the last harvest is older
//     than 24 hours (CDH changes). Otherwise the build stops there, marked "Nothing new" (grey).
//   - by hand (Build Now): always deploys.
// So a merged record reaches the live API within about 15 minutes of the catalogue being published,
// with no inbound access to Jenkins. The API reads the snapshot when it starts, which is why each
// deploy restarts it.
//
// Jenkins credentials (change the ids below if they are named differently):
//   mosaic_api_host    Secret text: the server's host name or IP
//   mosaic_api_deploy  SSH Username with private key: the SSH user that owns /opt/mosaic-api and
//                      its private key (its public key in that user's ~/.ssh/authorized_keys);
//                      a passphrase on the key is supported

// Run a command on the server over SSH and return its output. The private key is only on disk
// inside withCredentials, so every call opens it there.
def runRemote(String command) {
    withCredentials([sshUserPrivateKey(credentialsId: 'mosaic_api_deploy', keyFileVariable: 'SSH_KEY',
                                       usernameVariable: 'SSH_USER', passphraseVariable: 'SSH_PASSPHRASE')]) {
        // read through env: a variable the credential does not set (no passphrase) is null there,
        // while a bare SSH_PASSPHRASE would fail with "No such property"
        def remote = [
            name: env.host,
            host: env.host,
            user: env.SSH_USER,
            identityFile: env.SSH_KEY,
            allowAnyHosts: true
        ]
        if (env.SSH_PASSPHRASE) {
            remote.passphrase = env.SSH_PASSPHRASE
        }
        return sshCommand(remote: remote, command: command)
    }
}

pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(daysToKeepStr: '30'))   // the 15-minute checks add many short builds
    }

    triggers {
        pollSCM('H/15 * * * *')   // a push to main deploys within 15 minutes
        cron('H/15 * * * *')      // catalogue merges and the daily CDH refresh (stage "Anything new?")
    }

    environment {
        host = credentials('mosaic_api_host')
        APP_DIR = '/opt/mosaic-api'
        REPO_URL = 'https://github.com/MOSAIC-mfl/mosaic-api.git'
        BRANCH = 'main'
        // read by deploy/server.sh
        // the "mosaic-api" environment of the server user's miniforge (full path: no doubt about
        // which conda installation it belongs to) and that miniforge's conda.sh
        SERVER_ENV = 'MOSAIC_API_HOME=/opt/mosaic-api MOSAIC_API_PORT=4201 CONDA_ENV=/home/mosaic-api/.miniforge3/envs/mosaic-api CONDA_SH=/home/mosaic-api/.miniforge3/etc/profile.d/conda.sh'
    }

    stages {
        stage('SSH to the server') {
            steps {
                script {
                    try {
                        runRemote("echo 'Connection successful!' && hostname")
                    } catch (Exception e) {
                        error("Failed to establish SSH connection: ${e.message}")
                    }
                }
            }
        }

        stage('Anything new?') {
            // only for the 15-minute timer; a push, the first run or Build Now always deploy
            when { expression { !currentBuild.getBuildCauses('hudson.triggers.TimerTrigger$TimerTriggerCause').isEmpty() } }
            steps {
                script {
                    def out = ''
                    try {
                        out = runRemote("cd ${env.APP_DIR} && ${env.SERVER_ENV} bash deploy/server.sh check")
                    } catch (Exception e) {
                        // e.g. the server still has code without "check": deploy, which updates it
                        echo "Could not check (${e.message}); deploying"
                    }
                    if (out.contains('DEPLOY=no')) {
                        env.NOTHING_NEW = 'true'
                        currentBuild.description = 'Nothing new'
                        currentBuild.result = 'NOT_BUILT'
                    }
                }
            }
        }

        stage('Update code and dependencies') {
            when { expression { env.NOTHING_NEW != 'true' } }
            steps {
                script {
                    try {
                        runRemote("""
                            set -e
                            if [ ! -d ${env.APP_DIR}/.git ]; then
                                git clone --branch ${env.BRANCH} ${env.REPO_URL} ${env.APP_DIR}
                            fi
                            cd ${env.APP_DIR}
                            git fetch origin ${env.BRANCH}
                            git checkout ${env.BRANCH}
                            # fast-forward only: never deploy over local changes on the server
                            git merge --ff-only origin/${env.BRANCH}
                            echo "Code: \$(git log -1 --format='%h %s')"
                            ${env.SERVER_ENV} bash deploy/server.sh install
                        """)
                    } catch (Exception e) {
                        error("Failed to update the code: ${e.message}")
                    }
                }
            }
        }

        stage('Harvest') {
            when { expression { env.NOTHING_NEW != 'true' } }
            steps {
                script {
                    def out = ''
                    try {
                        out = runRemote("cd ${env.APP_DIR} && ${env.SERVER_ENV} bash deploy/server.sh harvest")
                    } catch (Exception e) {
                        error("Harvest failed and there is no previous snapshot: ${e.message}")
                    }
                    if (out.contains('HARVEST_EXIT=2')) {
                        unstable('A source failed and kept its previous records (see the harvest output above)')
                    } else if (out.contains('HARVEST_EXIT=1')) {
                        unstable('Every source failed: the API keeps serving the previous snapshot')
                    }
                }
            }
        }

        stage('Restart API') {
            when { expression { env.NOTHING_NEW != 'true' } }
            steps {
                script {
                    try {
                        runRemote("cd ${env.APP_DIR} && ${env.SERVER_ENV} bash deploy/server.sh restart")
                    } catch (Exception e) {
                        error("Failed to restart the API: ${e.message}")
                    }
                }
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed: the API was not (re)started; see the stage that failed.'
        }
        unstable {
            echo 'API deployed, but at least one source could not be harvested.'
        }
        success {
            echo 'MOSAIC API deployed: http://<server>:4201/health'
        }
    }
}
