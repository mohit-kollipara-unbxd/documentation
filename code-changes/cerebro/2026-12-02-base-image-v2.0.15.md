# Move cerebro to cerebro-base v2.0.15 and nc to $BASE_IMAGE_TAG

- Repo: cerebro
- Branch: sims_failure
- Date: 2026-12-02

## 1. Bump base image tags to v2.0.15

File: `base_image_config.yaml:3`

Before:
```yaml
base_image_tag: v2.0.13
component_base_image_tag: v2.0.13
```

After:
```yaml
base_image_tag: v2.0.15
component_base_image_tag: v2.0.15
```

What it does: CI clones/pip-installs cerebro-base at v2.0.15 and builds every component on the v2.0.15 base images.
Why: v2.0.15 is the first cerebro-base release that publishes tf-gpu-notebook-2.11.0.

## 2. nc trainer follows the base image tag

File: `components/train/personalization/nc/Dockerfile:6`

Before:
```dockerfile
ARG BASE_IMAGE_TAG=latest
FROM us.gcr.io/unbxdgcp/cerebro/tf-gpu-notebook-2.11.0:PR_mohit-kollipara-unbxd_personalisation_fix
```

After:
```dockerfile
ARG BASE_IMAGE_TAG=latest
FROM us.gcr.io/unbxdgcp/cerebro/tf-gpu-notebook-2.11.0:$BASE_IMAGE_TAG
```

What it does: nc builds on tf-gpu-notebook-2.11.0 at component_base_image_tag (v2.0.15), like other components. The stale "TEMPORARY / PR tag" comment was removed.
Why: the PR-tag pin was only for testing before the cerebro-base release.

## 3. Runbook follow-up section

File: `docs/personalization-stable-stack-plan.md:32`

Before:
```markdown
## Pending follow-up
`train/personalization/nc/Dockerfile` currently uses the cerebro-base PR build ... after #208 is merged and released ...
```

After:
```markdown
## Base image tag
`train/personalization/nc/Dockerfile` uses `tf-gpu-notebook-2.11.0:$BASE_IMAGE_TAG`, so it follows `component_base_image_tag` (from `v2.0.15`) ...
```

What it does: documents the final state instead of the pending switch.
Why: the follow-up is done.

## 4. Bump cerebro-base pip pins in deploy components

Files: `components/deploy/sims/requirements.txt:1`, `components/deploy/top_sellers/requirements.txt:1`

Before:
```text
git+https://www.github.com/unbxd/cerebro-base.git@v2.0.13#subdirectory=components/albus
git+https://www.github.com/unbxd/cerebro-base.git@v2.0.13#subdirectory=components/commons
git+https://www.github.com/unbxd/cerebro-base.git@v2.0.13#subdirectory=libs
```

After:
```text
git+https://www.github.com/unbxd/cerebro-base.git@v2.0.15#subdirectory=components/albus
git+https://www.github.com/unbxd/cerebro-base.git@v2.0.15#subdirectory=components/commons
git+https://www.github.com/unbxd/cerebro-base.git@v2.0.15#subdirectory=libs
```

What it does: deploy/sims and deploy/top_sellers install the same cerebro-base code as their v2.0.15 base image.
Why: the old pins reinstalled v2.0.13 albus/commons/libs over the v2.0.15 base.
