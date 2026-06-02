# NuGuard Static Analysis Report

**SBOM:** `C:\Users\kani2\fintech-goat\nuguard-test-results\01-sbom\app.sbom.json`  
**Minimum severity:** low  
**Total findings:** 100  

## Summary

- 🔴 **CRITICAL:** 1 finding(s) across 1 component(s)
- 🟠 **HIGH:** 11 finding(s) across 7 component(s)
- 🟡 **MEDIUM:** 13 finding(s) across 5 component(s)
- 🟢 **LOW:** 75 finding(s) across 13 component(s)

### Components with Most Findings

| Component | Findings | Highest Severity |
|-----------|----------|-----------------|
| `pkg:pypi/langchain@0.0.300` | 15 | 🟢 LOW |
| `pkg:pypi/requests` | 13 | 🟠 HIGH |
| `pkg:npm/vite@5.2.11` | 12 | 🟢 LOW |
| `pkg:pypi/urllib3@1.25.11` | 11 | 🟢 LOW |
| `pkg:pypi/langchain-core` | 9 | 🟢 LOW |

## Tool Coverage

| Tool | Status | Findings |
|------|--------|----------|
| nga-rules | ✅ ok | 3 |
| osv | ✅ ok | 96 |
| grype | ⏭️ skipped (grype not installed) | 0 |
| checkov | ⏭️ skipped (checkov not installed — IaC scan skipped) | 0 |
| trivy | ⏭️ skipped (trivy not installed — scan skipped) | 0 |
| semgrep | ⏭️ skipped (semgrep not installed — code scan skipped) | 0 |
| atlas | ✅ ok | 1 |

## Findings

### 🟢 `pkg:pypi/langchain@0.0.300` (15 finding(s))

#### 🟢 osv-GHSA-3hjh-jh2h-vrg6-be1fa150  Known vulnerability in langchain (GHSA-3hjh-jh2h-vrg6)

GHSA-3hjh-jh2h-vrg6  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-3hjh-jh2h-vrg6 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-3hjh-jh2h-vrg6

#### 🟢 osv-GHSA-45pg-36p6-83v9-e50c73c7  Known vulnerability in langchain (GHSA-45pg-36p6-83v9)

GHSA-45pg-36p6-83v9  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-45pg-36p6-83v9 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-45pg-36p6-83v9

#### 🟢 osv-GHSA-655w-fm8m-m478-e2a87ed6  Known vulnerability in langchain (GHSA-655w-fm8m-m478)

GHSA-655w-fm8m-m478  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-655w-fm8m-m478 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-655w-fm8m-m478

#### 🟢 osv-GHSA-6h8p-4hx9-w66c-aa44c863  Known vulnerability in langchain (GHSA-6h8p-4hx9-w66c)

GHSA-6h8p-4hx9-w66c  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-6h8p-4hx9-w66c for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-6h8p-4hx9-w66c

#### 🟢 osv-GHSA-7gfq-f96f-g85j-578c2870  Known vulnerability in langchain (GHSA-7gfq-f96f-g85j)

GHSA-7gfq-f96f-g85j  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-7gfq-f96f-g85j for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-7gfq-f96f-g85j

#### 🟢 osv-GHSA-f73w-4m7g-ch9x-8c3a9c1f  Known vulnerability in langchain (GHSA-f73w-4m7g-ch9x)

GHSA-f73w-4m7g-ch9x  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-f73w-4m7g-ch9x for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-f73w-4m7g-ch9x

#### 🟢 osv-GHSA-h59x-p739-982c-731b32e7  Known vulnerability in langchain (GHSA-h59x-p739-982c)

GHSA-h59x-p739-982c  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-h59x-p739-982c for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-h59x-p739-982c

#### 🟢 osv-GHSA-h9j7-5xvc-qhg5-70f4dd14  Known vulnerability in langchain (GHSA-h9j7-5xvc-qhg5)

GHSA-h9j7-5xvc-qhg5  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-h9j7-5xvc-qhg5 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-h9j7-5xvc-qhg5

#### 🟢 osv-GHSA-prgp-w7vf-ch62-f58e18b9  Known vulnerability in langchain (GHSA-prgp-w7vf-ch62)

GHSA-prgp-w7vf-ch62  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-prgp-w7vf-ch62 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-prgp-w7vf-ch62

#### 🟢 osv-GHSA-rgp8-pm28-3759-bf704344  Known vulnerability in langchain (GHSA-rgp8-pm28-3759)

GHSA-rgp8-pm28-3759  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-rgp8-pm28-3759 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-rgp8-pm28-3759

#### 🟢 osv-PYSEC-2023-162-3307ff4a  Known vulnerability in langchain (PYSEC-2023-162)

PYSEC-2023-162  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2023-162 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2023-162

#### 🟢 osv-PYSEC-2023-205-739597e3  Known vulnerability in langchain (PYSEC-2023-205)

PYSEC-2023-205  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2023-205 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2023-205

#### 🟢 osv-PYSEC-2024-115-1179fe1a  Known vulnerability in langchain (PYSEC-2024-115)

PYSEC-2024-115  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2024-115 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2024-115

#### 🟢 osv-PYSEC-2024-118-60fd203c  Known vulnerability in langchain (PYSEC-2024-118)

PYSEC-2024-118  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2024-118 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2024-118

#### 🟢 osv-PYSEC-2024-43-d9303da6  Known vulnerability in langchain (PYSEC-2024-43)

PYSEC-2024-43  Affected versions: see advisory.  Package: langchain ==0.0.300.

**Affected:** `pkg:pypi/langchain@0.0.300`  

**Remediation:** Upgrade langchain to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2024-43 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2024-43

### 🟠 `pkg:pypi/requests` (13 finding(s))

#### 🟠 osv-GHSA-x84v-xcm2-53pg-9f09e2bf  Known vulnerability in requests (GHSA-x84v-xcm2-53pg) [CVE-2018-18074]

Insufficiently Protected Credentials in Requests  Affected versions: >=0,<2.20.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-x84v-xcm2-53pg for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-x84v-xcm2-53pg

#### 🟡 osv-GHSA-652x-xj99-gmcc-a4760cf8  Known vulnerability in requests (GHSA-652x-xj99-gmcc) [CVE-2014-1830]

Exposure of Sensitive Information to an Unauthorized Actor in Requests  Affected versions: >=0,<2.3.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-652x-xj99-gmcc for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-652x-xj99-gmcc

#### 🟡 osv-GHSA-9hjg-9r4m-mvj7-5eaa7d5c  Known vulnerability in requests (GHSA-9hjg-9r4m-mvj7) [CVE-2024-47081]

Requests vulnerable to .netrc credentials leak via malicious URLs  Affected versions: >=0,<2.32.4.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-9hjg-9r4m-mvj7 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-9hjg-9r4m-mvj7

#### 🟡 osv-GHSA-9wx4-h78v-vm56-54b0425b  Known vulnerability in requests (GHSA-9wx4-h78v-vm56) [CVE-2024-35195]

Requests `Session` object does not verify requests after making first request with verify=False  Affected versions: >=0,<2.32.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-9wx4-h78v-vm56 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-9wx4-h78v-vm56

#### 🟡 osv-GHSA-cfj3-7x9c-4p3h-421ca17c  Known vulnerability in requests (GHSA-cfj3-7x9c-4p3h) [CVE-2014-1829]

Exposure of Sensitive Information to an Unauthorized Actor in Requests  Affected versions: >=0,<2.3.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-cfj3-7x9c-4p3h for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-cfj3-7x9c-4p3h

#### 🟡 osv-GHSA-gc5v-m9x4-r6x2-ada05459  Known vulnerability in requests (GHSA-gc5v-m9x4-r6x2) [CVE-2026-25645]

Requests has Insecure Temp File Reuse in its extract_zipped_paths() utility function  Affected versions: >=0,<2.33.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-gc5v-m9x4-r6x2 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-gc5v-m9x4-r6x2

#### 🟡 osv-GHSA-j8r2-6x86-q33q-6a9bba9b  Known vulnerability in requests (GHSA-j8r2-6x86-q33q) [CVE-2023-32681]

Unintended leak of Proxy-Authorization header in requests  Affected versions: >=2.3.0,<2.31.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-j8r2-6x86-q33q for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-j8r2-6x86-q33q

#### 🟡 osv-GHSA-pg2w-x9wp-vw92-568034af  Known vulnerability in requests (GHSA-pg2w-x9wp-vw92) [CVE-2015-2296]

Python Requests Session Fixation  Affected versions: >=2.1.0,<2.6.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-pg2w-x9wp-vw92 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-pg2w-x9wp-vw92

#### 🟢 osv-PYSEC-2014-13-3472225b  Known vulnerability in requests (PYSEC-2014-13) [CVE-2014-1829]

PYSEC-2014-13  Affected versions: >=0,<2.3.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2014-13 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2014-13

#### 🟢 osv-PYSEC-2014-14-f83b6134  Known vulnerability in requests (PYSEC-2014-14) [CVE-2014-1830]

PYSEC-2014-14  Affected versions: >=0,<2.3.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2014-14 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2014-14

#### 🟢 osv-PYSEC-2015-17-94436d69  Known vulnerability in requests (PYSEC-2015-17) [CVE-2015-2296]

PYSEC-2015-17  Affected versions: >=0,<3bd8afbff29e50b38f889b2f688785a669b9aafc; >=2.1.0,<2.6.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2015-17 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2015-17

#### 🟢 osv-PYSEC-2018-28-9a16ce24  Known vulnerability in requests (PYSEC-2018-28) [CVE-2018-18074]

PYSEC-2018-28  Affected versions: >=0,<c45d7c49ea75133e52ab22a8e9e13173938e36ff; >=0,<2.20.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2018-28 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2018-28

#### 🟢 osv-PYSEC-2023-74-b6ba6514  Known vulnerability in requests (PYSEC-2023-74) [CVE-2023-32681]

PYSEC-2023-74  Affected versions: >=0,<74ea7cf7a6a27a4eeb2ae24e162bcc942a6706d5; >=2.3.0,<2.31.0.  Package: requests >=2.28.0.

**Affected:** `pkg:pypi/requests`  

**Remediation:** Upgrade requests to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2023-74 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2023-74

### 🟢 `pkg:npm/vite@5.2.11` (12 finding(s))

#### 🟢 osv-GHSA-356w-63v5-8wf4-e1abe914  Known vulnerability in vite (GHSA-356w-63v5-8wf4)

GHSA-356w-63v5-8wf4  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-356w-63v5-8wf4 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-356w-63v5-8wf4

#### 🟢 osv-GHSA-4r4m-qw57-chr8-35c58c9c  Known vulnerability in vite (GHSA-4r4m-qw57-chr8)

GHSA-4r4m-qw57-chr8  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-4r4m-qw57-chr8 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-4r4m-qw57-chr8

#### 🟢 osv-GHSA-4w7w-66w2-5vf9-8a025a3b  Known vulnerability in vite (GHSA-4w7w-66w2-5vf9)

GHSA-4w7w-66w2-5vf9  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-4w7w-66w2-5vf9 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-4w7w-66w2-5vf9

#### 🟢 osv-GHSA-64vr-g452-qvp3-ca0a35ac  Known vulnerability in vite (GHSA-64vr-g452-qvp3)

GHSA-64vr-g452-qvp3  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-64vr-g452-qvp3 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-64vr-g452-qvp3

#### 🟢 osv-GHSA-859w-5945-r5v3-9d32b762  Known vulnerability in vite (GHSA-859w-5945-r5v3)

GHSA-859w-5945-r5v3  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-859w-5945-r5v3 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-859w-5945-r5v3

#### 🟢 osv-GHSA-93m4-6634-74q7-1a1c5259  Known vulnerability in vite (GHSA-93m4-6634-74q7)

GHSA-93m4-6634-74q7  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-93m4-6634-74q7 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-93m4-6634-74q7

#### 🟢 osv-GHSA-9cwx-2883-4wfx-5a44a47b  Known vulnerability in vite (GHSA-9cwx-2883-4wfx)

GHSA-9cwx-2883-4wfx  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-9cwx-2883-4wfx for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-9cwx-2883-4wfx

#### 🟢 osv-GHSA-g4jq-h2w9-997c-563c43a7  Known vulnerability in vite (GHSA-g4jq-h2w9-997c)

GHSA-g4jq-h2w9-997c  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-g4jq-h2w9-997c for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-g4jq-h2w9-997c

#### 🟢 osv-GHSA-jqfw-vq24-v9c3-2a0c8b3a  Known vulnerability in vite (GHSA-jqfw-vq24-v9c3)

GHSA-jqfw-vq24-v9c3  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-jqfw-vq24-v9c3 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-jqfw-vq24-v9c3

#### 🟢 osv-GHSA-vg6x-rcgg-rjx6-8131cf81  Known vulnerability in vite (GHSA-vg6x-rcgg-rjx6)

GHSA-vg6x-rcgg-rjx6  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-vg6x-rcgg-rjx6 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-vg6x-rcgg-rjx6

#### 🟢 osv-GHSA-x574-m823-4x7w-d90eee49  Known vulnerability in vite (GHSA-x574-m823-4x7w)

GHSA-x574-m823-4x7w  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-x574-m823-4x7w for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-x574-m823-4x7w

#### 🟢 osv-GHSA-xcj6-pq6g-qj4x-9b7a8257  Known vulnerability in vite (GHSA-xcj6-pq6g-qj4x)

GHSA-xcj6-pq6g-qj4x  Affected versions: see advisory.  Package: vite ^5.2.11.

**Affected:** `pkg:npm/vite@5.2.11`  

**Remediation:** Upgrade vite to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-xcj6-pq6g-qj4x for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-xcj6-pq6g-qj4x

### 🟢 `pkg:pypi/urllib3@1.25.11` (11 finding(s))

#### 🟢 osv-GHSA-2xpw-w6gg-jr37-f0373378  Known vulnerability in urllib3 (GHSA-2xpw-w6gg-jr37)

GHSA-2xpw-w6gg-jr37  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-2xpw-w6gg-jr37 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-2xpw-w6gg-jr37

#### 🟢 osv-GHSA-34jh-p97f-mpxf-47053470  Known vulnerability in urllib3 (GHSA-34jh-p97f-mpxf)

GHSA-34jh-p97f-mpxf  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-34jh-p97f-mpxf for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-34jh-p97f-mpxf

#### 🟢 osv-GHSA-38jv-5279-wg99-11dd0b7c  Known vulnerability in urllib3 (GHSA-38jv-5279-wg99)

GHSA-38jv-5279-wg99  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-38jv-5279-wg99 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-38jv-5279-wg99

#### 🟢 osv-GHSA-g4mx-q9vg-27p4-00ca6741  Known vulnerability in urllib3 (GHSA-g4mx-q9vg-27p4)

GHSA-g4mx-q9vg-27p4  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-g4mx-q9vg-27p4 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-g4mx-q9vg-27p4

#### 🟢 osv-GHSA-gm62-xv2j-4w53-bc08fcef  Known vulnerability in urllib3 (GHSA-gm62-xv2j-4w53)

GHSA-gm62-xv2j-4w53  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-gm62-xv2j-4w53 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-gm62-xv2j-4w53

#### 🟢 osv-GHSA-pq67-6m6q-mj2v-9e37005e  Known vulnerability in urllib3 (GHSA-pq67-6m6q-mj2v)

GHSA-pq67-6m6q-mj2v  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-pq67-6m6q-mj2v for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-pq67-6m6q-mj2v

#### 🟢 osv-GHSA-q2q7-5pp4-w6pg-243c0cf5  Known vulnerability in urllib3 (GHSA-q2q7-5pp4-w6pg)

GHSA-q2q7-5pp4-w6pg  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-q2q7-5pp4-w6pg for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-q2q7-5pp4-w6pg

#### 🟢 osv-GHSA-v845-jxx5-vc9f-b0733724  Known vulnerability in urllib3 (GHSA-v845-jxx5-vc9f)

GHSA-v845-jxx5-vc9f  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-v845-jxx5-vc9f for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-v845-jxx5-vc9f

#### 🟢 osv-PYSEC-2021-108-bf495fe9  Known vulnerability in urllib3 (PYSEC-2021-108)

PYSEC-2021-108  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2021-108 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2021-108

#### 🟢 osv-PYSEC-2023-192-c13a10cf  Known vulnerability in urllib3 (PYSEC-2023-192)

PYSEC-2023-192  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2023-192 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2023-192

#### 🟢 osv-PYSEC-2023-212-f7dbc016  Known vulnerability in urllib3 (PYSEC-2023-212)

PYSEC-2023-212  Affected versions: see advisory.  Package: urllib3 ==1.25.11.

**Affected:** `pkg:pypi/urllib3@1.25.11`  

**Remediation:** Upgrade urllib3 to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2023-212 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2023-212

### 🟢 `pkg:pypi/langchain-core` (9 finding(s))

#### 🟢 osv-GHSA-2g6r-c272-w58r-eee983c4  Known vulnerability in langchain-core (GHSA-2g6r-c272-w58r)

GHSA-2g6r-c272-w58r  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-2g6r-c272-w58r for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-2g6r-c272-w58r

#### 🟢 osv-GHSA-5chr-fjjv-38qv-7763105b  Known vulnerability in langchain-core (GHSA-5chr-fjjv-38qv)

GHSA-5chr-fjjv-38qv  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-5chr-fjjv-38qv for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-5chr-fjjv-38qv

#### 🟢 osv-GHSA-6qv9-48xg-fc7f-b320e5b9  Known vulnerability in langchain-core (GHSA-6qv9-48xg-fc7f)

GHSA-6qv9-48xg-fc7f  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-6qv9-48xg-fc7f for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-6qv9-48xg-fc7f

#### 🟢 osv-GHSA-926x-3r5x-gfhw-a58a8411  Known vulnerability in langchain-core (GHSA-926x-3r5x-gfhw)

GHSA-926x-3r5x-gfhw  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-926x-3r5x-gfhw for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-926x-3r5x-gfhw

#### 🟢 osv-GHSA-c67j-w6g6-q2cm-defff6c7  Known vulnerability in langchain-core (GHSA-c67j-w6g6-q2cm)

GHSA-c67j-w6g6-q2cm  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-c67j-w6g6-q2cm for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-c67j-w6g6-q2cm

#### 🟢 osv-GHSA-h59x-p739-982c-2b368ff2  Known vulnerability in langchain-core (GHSA-h59x-p739-982c)

GHSA-h59x-p739-982c  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-h59x-p739-982c for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-h59x-p739-982c

#### 🟢 osv-GHSA-q84m-rmw3-4382-8cd5802a  Known vulnerability in langchain-core (GHSA-q84m-rmw3-4382)

GHSA-q84m-rmw3-4382  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-q84m-rmw3-4382 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-q84m-rmw3-4382

#### 🟢 osv-GHSA-qh6h-p6c9-ff54-6efe9788  Known vulnerability in langchain-core (GHSA-qh6h-p6c9-ff54)

GHSA-qh6h-p6c9-ff54  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-qh6h-p6c9-ff54 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-qh6h-p6c9-ff54

#### 🟢 osv-PYSEC-2024-45-389dcb1d  Known vulnerability in langchain-core (PYSEC-2024-45)

PYSEC-2024-45  Affected versions: see advisory.  Package: langchain-core >=0.1.52.

**Affected:** `pkg:pypi/langchain-core`  

**Remediation:** Upgrade langchain-core to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2024-45 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2024-45

### 🔴 `pkg:pypi/fastmcp` (8 finding(s))

#### 🔴 osv-GHSA-vv7q-7jx5-f767-f505b086  Known vulnerability in fastmcp (GHSA-vv7q-7jx5-f767) [CVE-2026-32871]

FastMCP OpenAPI Provider has an SSRF & Path Traversal Vulnerability  Affected versions: >=0,<3.2.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-vv7q-7jx5-f767 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-vv7q-7jx5-f767

#### 🟠 osv-GHSA-5h2m-4q8j-pqpj-4b26d4b5  Known vulnerability in fastmcp (GHSA-5h2m-4q8j-pqpj) [CVE-2025-69196]

FastMCP OAuth Proxy token reuse across MCP servers  Affected versions: >=0,<2.14.2.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-5h2m-4q8j-pqpj for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-5h2m-4q8j-pqpj

#### 🟠 osv-GHSA-c2jp-c369-7pvx-2a6e72a5  Known vulnerability in fastmcp (GHSA-c2jp-c369-7pvx)

FastMCP Auth Integration Allows for Confused Deputy Account Takeover  Affected versions: >=0,<2.13.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-c2jp-c369-7pvx for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-c2jp-c369-7pvx

#### 🟠 osv-GHSA-rcfx-77hg-w2wv-d0762049  Known vulnerability in fastmcp (GHSA-rcfx-77hg-w2wv)

FastMCP updated to MCP 1.23+ due to CVE-2025-66416  Affected versions: >=0,<2.14.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-rcfx-77hg-w2wv for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-rcfx-77hg-w2wv

#### 🟠 osv-GHSA-rww4-4w9c-7733-2ac98d44  Known vulnerability in fastmcp (GHSA-rww4-4w9c-7733) [CVE-2026-27124]

FastMCP: Missing Consent Verification in OAuth Proxy Callback Facilitates Confused Deputy Vulnerabilities  Affected versions: >=0,<3.2.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-rww4-4w9c-7733 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-rww4-4w9c-7733

#### 🟡 osv-GHSA-m8x7-r2rg-vh5g-17a13d67  Known vulnerability in fastmcp (GHSA-m8x7-r2rg-vh5g) [CVE-2025-64340]

FastMCP has a Command Injection vulnerability - Gemini CLI  Affected versions: >=0,<3.2.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-m8x7-r2rg-vh5g for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-m8x7-r2rg-vh5g

#### 🟡 osv-GHSA-mxxr-jv3v-6pgc-94019e77  Known vulnerability in fastmcp (GHSA-mxxr-jv3v-6pgc) [CVE-2025-62800]

FastMCP vulnerable to reflected XSS in client's callback page  Affected versions: >=0,<2.13.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-mxxr-jv3v-6pgc for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-mxxr-jv3v-6pgc

#### 🟡 osv-GHSA-rj5c-58rq-j5g5-0c99a3ea  Known vulnerability in fastmcp (GHSA-rj5c-58rq-j5g5) [CVE-2025-62801]

FastMCP vulnerable to windows command injection in FastMCP Cursor installer via server_name  Affected versions: >=0,<2.13.0.  Package: fastmcp >=3.2.0.

**Affected:** `pkg:pypi/fastmcp`  

**Remediation:** Upgrade fastmcp to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-rj5c-58rq-j5g5 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-rj5c-58rq-j5g5

### 🟢 `pkg:pypi/langchain-community` (8 finding(s))

#### 🟢 osv-GHSA-3hjh-jh2h-vrg6-31f74f84  Known vulnerability in langchain-community (GHSA-3hjh-jh2h-vrg6)

GHSA-3hjh-jh2h-vrg6  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-3hjh-jh2h-vrg6 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-3hjh-jh2h-vrg6

#### 🟢 osv-GHSA-45pg-36p6-83v9-8c3a5baa  Known vulnerability in langchain-community (GHSA-45pg-36p6-83v9)

GHSA-45pg-36p6-83v9  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-45pg-36p6-83v9 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-45pg-36p6-83v9

#### 🟢 osv-GHSA-f2jm-rw3h-6phg-bdf39097  Known vulnerability in langchain-community (GHSA-f2jm-rw3h-6phg)

GHSA-f2jm-rw3h-6phg  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-f2jm-rw3h-6phg for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-f2jm-rw3h-6phg

#### 🟢 osv-GHSA-h5gc-rm8j-5gpr-3bb3ed3c  Known vulnerability in langchain-community (GHSA-h5gc-rm8j-5gpr)

GHSA-h5gc-rm8j-5gpr  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-h5gc-rm8j-5gpr for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-h5gc-rm8j-5gpr

#### 🟢 osv-GHSA-pc6w-59fv-rh23-561321ec  Known vulnerability in langchain-community (GHSA-pc6w-59fv-rh23)

GHSA-pc6w-59fv-rh23  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-pc6w-59fv-rh23 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-pc6w-59fv-rh23

#### 🟢 osv-GHSA-q25c-c977-4cmh-e5f8b04c  Known vulnerability in langchain-community (GHSA-q25c-c977-4cmh)

GHSA-q25c-c977-4cmh  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-q25c-c977-4cmh for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-q25c-c977-4cmh

#### 🟢 osv-PYSEC-2024-115-49dd1fbc  Known vulnerability in langchain-community (PYSEC-2024-115)

PYSEC-2024-115  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2024-115 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2024-115

#### 🟢 osv-PYSEC-2025-70-e6ae6448  Known vulnerability in langchain-community (PYSEC-2025-70)

PYSEC-2025-70  Affected versions: see advisory.  Package: langchain-community >=0.0.38.

**Affected:** `pkg:pypi/langchain-community`  

**Remediation:** Upgrade langchain-community to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2025-70 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2025-70

### 🟠 `pkg:pypi/celery` (4 finding(s))

#### 🟠 osv-GHSA-q4xr-rc97-m4xx-ecd4b692  Known vulnerability in celery (GHSA-q4xr-rc97-m4xx) [CVE-2021-23727]

OS Command Injection in celery  Affected versions: >=0,<5.2.2.  Package: celery [redis]>=5.4.0.

**Affected:** `pkg:pypi/celery`  

**Remediation:** Upgrade celery to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-q4xr-rc97-m4xx for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-q4xr-rc97-m4xx

#### 🟡 osv-GHSA-rpc6-h455-3rx5-643fa82b  Known vulnerability in celery (GHSA-rpc6-h455-3rx5) [CVE-2011-4356]

Celery local privilege escalation vulnerability  Affected versions: >=2.1.0,<2.2.8; >=2.3.0,<2.3.4; >=2.4.0,<2.4.4.  Package: celery [redis]>=5.4.0.

**Affected:** `pkg:pypi/celery`  

**Remediation:** Upgrade celery to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-rpc6-h455-3rx5 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-rpc6-h455-3rx5

#### 🟢 osv-PYSEC-2011-17-53c4374d  Known vulnerability in celery (PYSEC-2011-17)

PYSEC-2011-17  Affected versions: see advisory.  Package: celery [redis]>=5.4.0.

**Affected:** `pkg:pypi/celery`  

**Remediation:** Upgrade celery to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2011-17 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2011-17

#### 🟢 osv-PYSEC-2021-858-9bc7368f  Known vulnerability in celery (PYSEC-2021-858)

PYSEC-2021-858  Affected versions: see advisory.  Package: celery [redis]>=5.4.0.

**Affected:** `pkg:pypi/celery`  

**Remediation:** Upgrade celery to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2021-858 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2021-858

### 🟠 `pkg:pypi/uvicorn` (4 finding(s))

#### 🟠 osv-GHSA-33c7-2mpw-hg34-99046f12  Known vulnerability in uvicorn (GHSA-33c7-2mpw-hg34) [CVE-2020-7694]

Log injection in uvicorn  Affected versions: >=0,<0.11.7.  Package: uvicorn [standard]>=0.24.0.

**Affected:** `pkg:pypi/uvicorn`  

**Remediation:** Upgrade uvicorn to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-33c7-2mpw-hg34 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-33c7-2mpw-hg34

#### 🟠 osv-GHSA-f97h-2pfx-f59f-e6a4de0d  Known vulnerability in uvicorn (GHSA-f97h-2pfx-f59f) [CVE-2020-7695]

HTTP response splitting in uvicorn  Affected versions: >=0,<0.11.7.  Package: uvicorn [standard]>=0.24.0.

**Affected:** `pkg:pypi/uvicorn`  

**Remediation:** Upgrade uvicorn to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-f97h-2pfx-f59f for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-f97h-2pfx-f59f

#### 🟢 osv-PYSEC-2020-150-98039830  Known vulnerability in uvicorn (PYSEC-2020-150) [CVE-2020-7694]

PYSEC-2020-150  Affected versions: >=0,<0.11.7.  Package: uvicorn [standard]>=0.24.0.

**Affected:** `pkg:pypi/uvicorn`  

**Remediation:** Upgrade uvicorn to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2020-150 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2020-150

#### 🟢 osv-PYSEC-2020-151-b10148e4  Known vulnerability in uvicorn (PYSEC-2020-151) [CVE-2020-7695]

PYSEC-2020-151  Affected versions: >=0,<0.11.7.  Package: uvicorn [standard]>=0.24.0.

**Affected:** `pkg:pypi/uvicorn`  

**Remediation:** Upgrade uvicorn to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2020-151 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2020-151

### 🟢 `pkg:pypi/websockets` (4 finding(s))

#### 🟢 osv-GHSA-6g87-ff9q-v847-2939bc6a  Known vulnerability in websockets (GHSA-6g87-ff9q-v847)

GHSA-6g87-ff9q-v847  Affected versions: see advisory.  Package: websockets >=12.0.

**Affected:** `pkg:pypi/websockets`  

**Remediation:** Upgrade websockets to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-6g87-ff9q-v847 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-6g87-ff9q-v847

#### 🟢 osv-GHSA-8ch4-58qp-g3mp-064e4b3b  Known vulnerability in websockets (GHSA-8ch4-58qp-g3mp)

GHSA-8ch4-58qp-g3mp  Affected versions: see advisory.  Package: websockets >=12.0.

**Affected:** `pkg:pypi/websockets`  

**Remediation:** Upgrade websockets to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-8ch4-58qp-g3mp for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-8ch4-58qp-g3mp

#### 🟢 osv-PYSEC-2018-79-162692ea  Known vulnerability in websockets (PYSEC-2018-79)

PYSEC-2018-79  Affected versions: see advisory.  Package: websockets >=12.0.

**Affected:** `pkg:pypi/websockets`  

**Remediation:** Upgrade websockets to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2018-79 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2018-79

#### 🟢 osv-PYSEC-2021-95-0fd1bc4a  Known vulnerability in websockets (PYSEC-2021-95)

PYSEC-2021-95  Affected versions: see advisory.  Package: websockets >=12.0.

**Affected:** `pkg:pypi/websockets`  

**Remediation:** Upgrade websockets to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2021-95 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2021-95

### 🟠 `pkg:pypi/fastapi` (3 finding(s))

#### 🟠 osv-GHSA-8h2j-cgx8-6xv7-d64f0965  Known vulnerability in fastapi (GHSA-8h2j-cgx8-6xv7) [CVE-2021-32677]

Cross-Site Request Forgery (CSRF) in FastAPI  Affected versions: >=0,<0.65.2.  Package: fastapi >=0.104.0.

**Affected:** `pkg:pypi/fastapi`  

**Remediation:** Upgrade fastapi to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-8h2j-cgx8-6xv7 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-8h2j-cgx8-6xv7

#### 🟡 osv-PYSEC-2024-38-21e7080d  Known vulnerability in fastapi (PYSEC-2024-38) [CVE-2024-24762]

PYSEC-2024-38  Affected versions: >=0,<9d34ad0ee8a0dfbbcce06f76c2d5d851085024fc; >=0,<0.109.1.  Package: fastapi >=0.104.0.

**Affected:** `pkg:pypi/fastapi`  

**Remediation:** Upgrade fastapi to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2024-38 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2024-38

#### 🟢 osv-PYSEC-2021-100-d4b8104d  Known vulnerability in fastapi (PYSEC-2021-100) [CVE-2021-32677]

PYSEC-2021-100  Affected versions: >=0,<fa7e3c996edf2d5482fff8f9d890ac2390dede4d; >=0,<0.65.2.  Package: fastapi >=0.104.0.

**Affected:** `pkg:pypi/fastapi`  

**Remediation:** Upgrade fastapi to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2021-100 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2021-100

### 🟢 `pkg:pypi/pydantic` (3 finding(s))

#### 🟢 osv-GHSA-5jqp-qgf6-3pvh-64624f68  Known vulnerability in pydantic (GHSA-5jqp-qgf6-3pvh)

GHSA-5jqp-qgf6-3pvh  Affected versions: see advisory.  Package: pydantic >=2.0.0.

**Affected:** `pkg:pypi/pydantic`  

**Remediation:** Upgrade pydantic to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-5jqp-qgf6-3pvh for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-5jqp-qgf6-3pvh

#### 🟢 osv-GHSA-mr82-8j83-vxmv-5929d769  Known vulnerability in pydantic (GHSA-mr82-8j83-vxmv)

GHSA-mr82-8j83-vxmv  Affected versions: see advisory.  Package: pydantic >=2.0.0.

**Affected:** `pkg:pypi/pydantic`  

**Remediation:** Upgrade pydantic to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-mr82-8j83-vxmv for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-mr82-8j83-vxmv

#### 🟢 osv-PYSEC-2021-47-8135a80a  Known vulnerability in pydantic (PYSEC-2021-47)

PYSEC-2021-47  Affected versions: see advisory.  Package: pydantic >=2.0.0.

**Affected:** `pkg:pypi/pydantic`  

**Remediation:** Upgrade pydantic to a version outside the affected range. See https://osv.dev/vulnerability/PYSEC-2021-47 for details.  

**References:**  

- https://osv.dev/vulnerability/PYSEC-2021-47

### 🟢 `pkg:pypi/anthropic` (2 finding(s))

#### 🟢 osv-GHSA-q5f5-3gjm-7mfm-e1323646  Known vulnerability in anthropic (GHSA-q5f5-3gjm-7mfm)

GHSA-q5f5-3gjm-7mfm  Affected versions: see advisory.  Package: anthropic >=0.27.0.

**Affected:** `pkg:pypi/anthropic`  

**Remediation:** Upgrade anthropic to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-q5f5-3gjm-7mfm for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-q5f5-3gjm-7mfm

#### 🟢 osv-GHSA-w828-4qhx-vxx3-1792a841  Known vulnerability in anthropic (GHSA-w828-4qhx-vxx3)

GHSA-w828-4qhx-vxx3  Affected versions: see advisory.  Package: anthropic >=0.27.0.

**Affected:** `pkg:pypi/anthropic`  

**Remediation:** Upgrade anthropic to a version outside the affected range. See https://osv.dev/vulnerability/GHSA-w828-4qhx-vxx3 for details.  

**References:**  

- https://osv.dev/vulnerability/GHSA-w828-4qhx-vxx3

### 🟠 `command-r-plus, gpt-4o-mini` (1 finding(s))

#### 🟠 nga-NGA-002-c8112f7f  LLM models with no output guardrail (sub-check A)

2 LLM model node(s) produce output with no output-validation or guardrail step detected anywhere in the SBOM graph.

**Affected:** `command-r-plus, gpt-4o-mini`  

**Remediation:** Implement structured output parsing and validation. Add a GUARDRAIL component (response classifier, PII filter, or output validator) between model output and downstream consumers.  

**ATLAS Techniques:** AML.T0051, AML.T0054, AML.T0015, AML.T0047  

### 🟡 `fetch_external_feed, fetch_market_report, invoke_admin_api` (1 finding(s))

#### 🟡 atlas-ATLAS-NC-004-c3ac9276  Agent or tool with outbound external API capability

AGENT or TOOL nodes are present that make outbound calls to external services (inferred from node name, metadata, or tool type). This provides an adversary with a capability-development or exfiltration channel.

**Affected:** `fetch_external_feed, fetch_market_report, invoke_admin_api`  

**Remediation:** Enumerate all outbound domains reachable by agents and tools. Apply an allow-list policy for external API calls and log all outbound requests from AI components.  

**ATLAS Techniques:** AML.T0036, AML.T0024  

### 🟠 `generic` (1 finding(s))

#### 🟠 nga-NGA-003-ade892e8  Secrets exposed as env vars or no secret store configured

1 deployment resource(s) have no secret management store configured. Plaintext secrets appear in process listings, 'docker inspect' output, and CI system logs.

**Affected:** `generic`  

**Remediation:** Migrate to a dedicated secret management service: AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, or HashiCorp Vault. For GitHub Actions, replace static 'secrets.X' with OIDC federation.  

**ATLAS Techniques:** AML.T0040, AML.T0016  

### 🟢 `nginx:1.25-alpine, node:20-alpine, python:3.11-slim, generic` (1 finding(s))

#### 🟢 nga-NGA-013-6c81e602  AI workload missing health check

4 deployment/container node(s) have no health check configured. Without a health check, orchestration platforms cannot detect a hung or degraded AI service and will continue routing traffic to a broken instance.

**Affected:** `nginx:1.25-alpine, node:20-alpine, python:3.11-slim, generic`  

**Remediation:** Add a HEALTHCHECK instruction to Dockerfiles and configure liveness/readiness probes in K8s pod specs. The health endpoint should verify the model is loaded and responding within an acceptable latency threshold.  
