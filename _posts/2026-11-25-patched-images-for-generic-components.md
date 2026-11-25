---
title: Java4Shell - Patched Container Images for swiyu Generic Components are available
---

We have updated our generic components regarding the recently communicated ["Java4Shell" vulnerability](https://swiyu-admin-ch.github.io/critical-vulnerability-java4shell/).

## New Versions for swiyu Generic Issuer & swiyu Generic Verifier

The new patched container images for swiyu-issuer and swiyu-verifier version 5.1.1 are now available: 
- [swiyu Generic Issuer 5.1.1](https://github.com/swiyu-admin-ch/swiyu-issuer/pkgs/container/swiyu-issuer)
- [swiyu Generic Verifier 5.1.1](https://github.com/swiyu-admin-ch/swiyu-issuer/pkgs/container/swiyu-verifier)


We have updated Java 25 runtime to Temurin-25.0.5.1+2 (verified), fixing [CVE-2026-114938](https://github.com/advisories/GHSA-6g7j-4xh3-xq2q) (Java4Shell) and the 9 other CVEs from the November OpenJDK security release.
 
## Action required 

Please update to 5.1.1. Once rolled out, the temporary workaround (-XX:-UseBASE64Intrinsics in JAVA_TOOL_OPTIONS) can be removed from your deployments.

