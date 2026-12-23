properties([
    disableConcurrentBuilds(), // sync-storage uses the agent's port 49152.
    buildDiscarder(logRotator(artifactDaysToKeepStr: '1')),
    pipelineTriggers([[
        $class: 'GenericTrigger',
        tokenCredentialId: 'testit-jenkins-webhook',
        genericVariables: [
            [key: 'TESTIT_EVENT',     value: '$.event_type'],
            [key: 'ADAPTER_MODE',     value: '$.client_payload.adapter_mode'],
            [key: 'TMS_URL',          value: '$.client_payload.url'],
            [key: 'PROJECT_ID',       value: '$.client_payload.project_id'],
            [key: 'CONFIGURATION_ID', value: '$.client_payload.configuration_id[0]'],
            [key: 'TEST_RUN_ID',      value: '$.client_payload.test_run_id']
        ],
        regexpFilterText: '$TESTIT_EVENT',
        regexpFilterExpression: '^run-tests$',
        causeString: 'Test IT (adapterMode=$ADAPTER_MODE)',
        printPostContent: false,
        printContributedVariables: false
    ]])
])

// A manual first build registers the webhook before Test IT can call it.
if (env.TESTIT_EVENT != 'run-tests') {
    echo 'Webhook registered. Start the tests from Test IT.'
    return
}

stage('Validate Test IT request') {
    // Only send the private token to this project's Test IT server.
    def trustedUrl = 'https://team-0tm5.testit.software'
    if (env.TMS_URL != trustedUrl && env.TMS_URL != trustedUrl + '/') {
        error 'client_payload.url must match the configured Test IT server'
    }
    if (!(env.ADAPTER_MODE in ['0', '2'])) {
        error 'client_payload.adapter_mode must be 0 or 2'
    }
    if (!env.PROJECT_ID?.trim() || !env.CONFIGURATION_ID?.trim()) {
        error 'client_payload.project_id and configuration_id[0] are required'
    }
    if (env.ADAPTER_MODE == '0' && !env.TEST_RUN_ID?.trim()) {
        error 'client_payload.test_run_id is required in adapter mode 0'
    }
}

node('linux') {
    stage('Checkout') {
        deleteDir()
        checkout scm
    }

    stage('Prepare test environment') {
        sh '''
            mkdir -p .tools
            uv_archive=uv-x86_64-unknown-linux-gnu.tar.gz
            curl -fsSL "https://github.com/astral-sh/uv/releases/download/0.8.22/$uv_archive" -o ".tools/$uv_archive"
            tar -xzf ".tools/$uv_archive" -C .tools --strip-components=1 uv-x86_64-unknown-linux-gnu/uv
            export UV_PYTHON_INSTALL_DIR="$PWD/.tools/python" UV_CACHE_DIR="$PWD/.tools/cache"
            .tools/uv venv --managed-python --python 3.13 --seed .venv
            .venv/bin/python -m pip install --upgrade pip
            .venv/bin/python -m pip install testit-adapter-pytest
        '''
        if (env.ADAPTER_MODE == '0') {
            sh '''#!/usr/bin/env bash
                set -euo pipefail
                mkdir -p .caches
                release_api=https://api.github.com/repos/testit-tms/sync-storage-public/releases/latest
                download_url=$(curl -fsSL "$release_api" | .venv/bin/python -c '
import json, sys
urls = (asset["browser_download_url"] for asset in json.load(sys.stdin)["assets"])
print(next(url for url in urls if url.endswith("linux_amd64")))
')
                curl -fsSL "$download_url" -o .caches/syncstorage-linux-amd64
                .venv/bin/python -c 'import sys; sys.exit(open(sys.argv[1], "rb").read(4) != bytes.fromhex("7f454c46"))' .caches/syncstorage-linux-amd64
                chmod +x .caches/syncstorage-linux-amd64
            '''
        }
    }

    stage('Run tests and sync results') {
        try {
            withCredentials([string(credentialsId: 'TMS_PRIVATE_TOKEN', variable: 'TMS_PRIVATE_TOKEN')]) {
                sh '''#!/usr/bin/env bash
                    set -euo pipefail
                    source .venv/bin/activate
                    export TMS_SYNC_STORAGE_AUTOCOMPLETE_FALLBACK_S=600
                    wait_url=http://127.0.0.1:49152/wait-completion
                    test_run_args=()
                    wait_args=()
                    if (: </dev/tcp/127.0.0.1/49152) 2>/dev/null; then
                        echo 'Port 49152 is already in use on this agent' >&2
                        exit 1
                    fi

                    if [[ "$ADAPTER_MODE" == 0 ]]; then
                        test_run_args+=("--tmsTestRunId=$TEST_RUN_ID")
                        wait_args+=(--get --data-urlencode "testRunId=$TEST_RUN_ID")
                        .caches/syncstorage-linux-amd64 --port 49152 \\
                            --testRunId "$TEST_RUN_ID" --baseURL "$TMS_URL" \\
                            --privateToken "$TMS_PRIVATE_TOKEN" >service.log 2>&1 &
                        sync_pid=$!
                        trap 'kill "$sync_pid" 2>/dev/null || true' EXIT
                        sleep 3
                        kill -0 "$sync_pid"
                    fi

                    links=$(python -c 'import json, os; print(json.dumps([{"url": os.environ["BUILD_URL"], "title": "Jenkins pipeline", "type": "Related"}]))')
                    pytest_status=0
                    pytest . --testit \\
                        --tmsUrl="$TMS_URL" --tmsProjectId="$PROJECT_ID" \\
                        --tmsConfigurationId="$CONFIGURATION_ID" "${test_run_args[@]}" \\
                        --tmsAdapterMode="$ADAPTER_MODE" --tmsCertValidation=false \\
                        --tmsTestRunName="Jenkins (adapterMode=$ADAPTER_MODE)" --tmsTestRunLinks="$links" \\
                        --log-cli-level=debug --log-file=pytest.log --log-file-level=debug || pytest_status=$?

                    # Keep pytest's exit status and wait for pending results even after test failures.
                    curl --noproxy '*' -fsS --max-time 900 "${wait_args[@]}" "$wait_url" || true
                    exit "$pytest_status"
                '''
            }
        } finally {
            archiveArtifacts artifacts: 'pytest.log,service.log', allowEmptyArchive: true
        }
    }
}
