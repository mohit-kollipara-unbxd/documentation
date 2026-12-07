# Refresh AWS OIDC credentials during long component builds

- Repo: cerebro
- Branch: sims_failure
- Date: 2026-12-04

## 1. Credential refresh in the component build loop

File: `components/build_components.sh:17`

Before:
```bash
clean_images(){
```

After:
```bash
aws_creds_refreshed_at=$(date +%s)

refresh_aws_credentials(){
    if [ -z "$ACTIONS_ID_TOKEN_REQUEST_URL" ] || [ -z "$AWS_GITHUB_OIDC_ROLE_ARN" ]; then
        return 0
    fi
    if [ $(( $(date +%s) - aws_creds_refreshed_at )) -lt 2400 ]; then
        return 0
    fi
    local token creds
    token=$(curl ... "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" | python3 ...) || return 1
    creds=$(curl "https://sts.${AWS_DEFAULT_REGION:-us-east-1}.amazonaws.com/" ... Action=AssumeRoleWithWebIdentity ... | python3 ...) || return 1
    read -r AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN <<< "$creds"
    export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
    aws_creds_refreshed_at=$(date +%s)
    echo "Refreshed AWS credentials"
}

clean_images(){
```

What it does: once the job's AWS credentials are 40 minutes old, gets a new GitHub OIDC token, swaps it at STS for new keys and exports them.
Why: the OIDC role's MaxSessionDuration is 1 hour (role-duration-seconds: 7200 fails with "DurationSeconds exceeds the MaxSessionDuration"), and a full transform build runs ~1 hour, so transform/product_score's S3 test hit ExpiredToken (S3 400 Bad Request).
Complexity: O(1) per call; at most one STS call every 40 minutes.

## 2. Call it before each component pair and before a retry

File: `components/build_components.sh:154`, `components/build_components.sh:64`

Before:
```bash
    for ((i=0; i<${#components[@]}; i+=2))
        do
        component1=${components[i]}
...
        echo Retrying PID $PID task sequentially
        clean_images
```

After:
```bash
    for ((i=0; i<${#components[@]}; i+=2))
        do
        refresh_aws_credentials || echo "AWS credential refresh failed"
        component1=${components[i]}
...
        echo Retrying PID $PID task sequentially
        clean_images
        refresh_aws_credentials || echo "AWS credential refresh failed"
```

What it does: the parent shell refreshes before starting each background pair, so both builds and their docker-run tests inherit fresh keys; a failed refresh keeps the old keys.
Why: build/test steps run in forked background processes, which only see env exported before the fork.
