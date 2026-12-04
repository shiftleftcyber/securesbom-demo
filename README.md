# 🧩 SecureSBOM Maven Showcase Demo

This repository demonstrates SecureSBOM in a real CI/CD workflow using a Maven project containing a **vulnerable Log4J 2.14.1 dependency**.  
It shows how SecureSBOM:
- Generates SBOMs using CycloneDX
- Signs and verifies SBOMs via `shiftleftcyber/secure-sbom-action`
- Demonstrates interoperability by signing SBOMs and SBOM digests with ReARM actions, then verifying them with SecureSBOM APIs
- Detects tampering (modifications post-signing)
- Binds the SBOM to the exact JAR it describes with a signed SBOM attestation, and rejects a swapped JAR or an edited attestation
- Enforces security gates before deployment
- Automatically signs SBOMs during GitHub releases
- Runs OSV vulnerability scans (source and SBOM)

## 🧱 Structure
- `demo-app/` — Maven project with Log4J 2.14.1
- `.github/workflows/secure-sbom-showcase-maven.yml` — Main CI/CD workflow
- `.github/workflows/demo-rearm-securesbom-interoperability.yml` — ReARM signing and SecureSBOM verification interoperability workflow
- `.github/workflows/demo-sbom-attestation.yml` — SBOM attestation: sign the SBOM together with the JAR digest, verify the genuine JAR, and reject a swapped JAR and an edited attestation
- `osv-report-template.html` — Dark terminal-themed SecureSBOM CI/CD report
- `README.md` — You are here 😎

## 🚀 Usage
1. Add repository secrets:
   - `SECURE_SBOM_API_KEY`
2. Add repository variables:
   - `SECURE_SBOM_SIGNING_KEY_ID`
   - `SECURE_SBOM_ATTESTATION_KEY_ID` (for the attestation demo; a key created with `key_type: "attestation"`)
   - `SECURE_SBOM_API_URL` (optional; workflows default to the production SecureSBOM API when unset)
3. GitHub automatically provides `GITHUB_TOKEN`.
4. Trigger the workflow manually under **Actions → SecureSBOM Showcase**, **Actions → SecureSBOM Demo - ReARM Interoperability** or **Actions → SecureSBOM Demo - SBOM Attestation (Maven)**.
5. Watch the results:
   - Signed SBOM artifacts
   - ReARM-generated SBOMs signed in detached SBOM and digest modes
   - Verification pass/fail
   - OSV scan logs
   - Tamper detection
   - Pretty HTML report in summary or downloadable artifact

> **Note:** This demo intentionally includes a vulnerable dependency (Log4J 2.14.1) for educational purposes only. Do not deploy this code in production.

The ReARM interoperability workflow keeps the CycloneDX SBOM signature detached as the published artifact. For verification, it mirrors the SecureSBOM SDK CLI behavior: the workflow builds the v2 verify API request from the original CycloneDX SBOM plus the detached JSF signature object, without using `signature_b64`.

## 🔗 SBOM Attestation Demo

A signed SBOM proves the SBOM has not changed. An SBOM attestation also proves
which artifact it belongs to: it signs the SBOM together with the SHA-256
digest of the JAR. The attestation workflow:

1. Builds `demo-app-1.0.0.jar` and its CycloneDX SBOM.
2. Signs an attestation with `secure_sbom_action: sign_attestation`, hashing the JAR for the subject digest.
3. Verifies it against the genuine JAR with `verify_attestation` ✅
4. Verifies it against a swapped JAR and expects `subject_mismatch` ❌
5. Edits the Log4J version inside the attestation and expects `signature_invalid` ❌
6. Approves the simulated deployment only when all three results are as expected.

Create the attestation key once with the SecureSBOM API (`POST /api/v1/keys` with `{"key_type": "attestation"}`), or with the Go SDK: `keymgmt generate -key-type attestation`. Store its ID in `SECURE_SBOM_ATTESTATION_KEY_ID`. See the [attestation guide](https://shiftleftcyber.io/attestations/) for every field explained.

