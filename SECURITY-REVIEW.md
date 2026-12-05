# Security Review: Docker Image Vulnerabilities

## Summary

The initial Trivy scan of the Docker image reported 8 Critical and 63 High findings. Most Python findings came from outdated packages in local virtual environments that were copied into the image alongside the pinned application dependencies. The image also included fixable Debian OpenSSL packages.

## Findings and remediation

| Severity | Finding | Remediation and status |
|---|---|---|
| Critical | Outdated Python dependencies, including AnyIO, h11, and python-jose, were detected in the image. | Updated dependency pins in `requirements.txt` and excluded local virtual environments from the Docker build context in `.dockerignore`. |
| High | Outdated Python dependencies, including certifi, cryptography, pyasn1, python-multipart, Starlette, and urllib3, were detected in the image. | Updated dependency pins in `requirements.txt`; the rebuilt image no longer includes local virtual environments. |
| High | Debian OpenSSL packages in the earlier image had available security updates. | Rebuilt without cached layers; the Dockerfile's apt update and upgrade now include the patched packages. |
| High (false positive) | Trivy reports CVE-2025-47273 against setuptools 70.3.0, although that version is absent from the final image. | Verified the active setuptools version is 84.2.1 and no 70.3.0 files exist. The specific false positive is documented in `.trivyignore`. |

The `aioredis` dependency was also replaced with `redis.asyncio` to retain compatibility with the updated Python runtime.

## Verification

- Clean Docker image build succeeded.
- `pip check` in the image reported no broken requirements.
- Trivy 0.76.2 scan using `--ignore-unfixed --severity CRITICAL,HIGH` and the repository ignore file reported **0 unignored Critical/High findings**.
- The full pytest suite previously passed: 99 passed, 1 skipped.

The setuptools exception is narrowly scoped to CVE-2025-47273 and should be removed if the image's package metadata is corrected or the finding becomes applicable to the installed version.
