# gitlab-ci-devsecops-templates

Reusable GitLab CI jobs that put security gates in a pipeline.

| File | Gate | Tool |
| --- | --- | --- |
| templates/secrets.yml | Committed secrets | Gitleaks |
| templates/sast.yml | Insecure code | Semgrep |
| templates/dependencies.yml | Vulnerable libraries and IaC mistakes | Trivy |
| templates/image.yml | Vulnerable container images | Trivy |

See `example.gitlab-ci.yml` for usage. Pin scanner images by digest, and mirror them for offline runners.
