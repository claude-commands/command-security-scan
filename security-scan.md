---
argument-hint: "[path-or-focus]"
description: "Security vulnerability assessment and secrets detection"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Glob", "Grep", "WebSearch", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Run comprehensive security scan on the entire project.

**Usage:** `/security-scan [path-or-focus]`

**Examples:**

- `/security-scan` - Full security audit
- `/security-scan src/` - Scan specific directory
- `/security-scan --secrets` - Secrets detection only
- `/security-scan --deps` - Dependency vulnerabilities only
- `/security-scan --code` - Code vulnerabilities only

**Workflow:**

1. Scan for hardcoded secrets
2. Check dependency vulnerabilities
3. Analyze code for security issues
4. Generate prioritized report
5. Provide remediation guidance

Proceed with full security scan.

---

**If `$ARGUMENTS` is provided:**

Run focused security scan on specified area.

## Configuration

- **Target**: `$ARGUMENTS`
  - Path: Scan specific directory
  - `--secrets`: Hardcoded secrets only
  - `--deps`: Dependency CVEs only
  - `--code`: Code vulnerabilities only
  - `--owasp`: OWASP Top 10 check

## Steps

1. **Secrets Detection**

   Scan for hardcoded credentials:

   ```bash
   # Look for common secret patterns
   rg -i "(api[_-]?key|secret|password|token|credential|auth)" --type-not=md --type-not=txt -g '!*.lock' -g '!node_modules' -g '!vendor' | head -100
   ```text

   Check for:
   - API keys (AWS, GCP, Azure, Stripe, etc.)
   - Database connection strings
   - JWT secrets
   - Private keys
   - OAuth tokens
   - Passwords in config files

   **High-entropy string detection:**

   ```bash
   # Find base64-like strings that could be secrets
   rg "[A-Za-z0-9+/=]{32,}" --type-not=md -g '!*.lock' -g '!node_modules'
   ```text

   **Check specific files:**
   - `.env` files (should be in .gitignore)
   - `config/` directories
   - `credentials.json`, `secrets.yaml`
   - `.npmrc`, `.pypirc` with tokens

2. **Dependency Vulnerability Scan**

   **Node.js:**

   ```bash
   npm audit --json 2>/dev/null || yarn audit --json 2>/dev/null
   ```text

   **Go:**

   ```bash
   govulncheck ./... 2>/dev/null || go list -m -json all | grep -i vuln
   ```text

   **Python:**

   ```bash
   pip-audit --format=json 2>/dev/null || safety check --json 2>/dev/null
   ```text

   **Rust:**

   ```bash
   cargo audit --json 2>/dev/null
   ```text

   Parse results by severity:
   - **Critical**: CVSS 9.0-10.0
   - **High**: CVSS 7.0-8.9
   - **Medium**: CVSS 4.0-6.9
   - **Low**: CVSS 0.1-3.9

3. **Code Vulnerability Analysis**

   Scan for OWASP Top 10 patterns:

   **a. Injection (SQL, Command, etc.)**

   ```bash
   # SQL injection patterns
   rg "execute\(.*\+|query\(.*\+|\$\{.*\}.*SELECT|f['\"].*SELECT" --type=py --type=js --type=ts

   # Command injection
   rg "exec\(|spawn\(|system\(.*\+" --type=py --type=js --type=ts --type=go
   ```text

   **b. Broken Authentication**

   ```bash
   # Weak password patterns
   rg "password.*=.*['\"]|md5\(|sha1\(" --type=py --type=js --type=ts

   # Session issues
   rg "session.*cookie.*secure.*false|httpOnly.*false" --type=js --type=ts
   ```text

   **c. Sensitive Data Exposure**

   ```bash
   # Logging sensitive data
   rg "console\.log\(.*password|logger\.(info|debug).*token" --type=js --type=ts
   ```text

   **d. XSS Vulnerabilities**

   ```bash
   # React dangerouslySetInnerHTML
   rg "dangerouslySetInnerHTML|innerHTML\s*=" --type=js --type=ts

   # Template injection
   rg "\{\{.*\}\}|v-html=" --type=vue --type=html
   ```text

   **e. Insecure Deserialization**

   ```bash
   rg "pickle\.load|yaml\.load\(.*Loader|eval\(|JSON\.parse\(.*user" --type=py --type=js
   ```text

   **f. Security Misconfiguration**

   ```bash
   # CORS issues
   rg "Access-Control-Allow-Origin.*\*|cors\(\)" --type=js --type=ts

   # Debug mode in production
   rg "DEBUG.*=.*True|NODE_ENV.*development" --type=py --type=js
   ```text

4. **Git History Secrets Check**

   ```bash
   # Check if secrets were ever committed
   git log --diff-filter=A --summary -- "*secret*" "*credential*" "*.pem" "*.key" 2>/dev/null | head -50
   ```text

   Look for:
   - Previously committed .env files
   - Key files that were removed
   - Secrets in commit messages

5. **Configuration Security**

   Check security headers and configs:

   **a. Docker**

   ```bash
   # Check Dockerfile for issues
   rg "FROM.*:latest|USER root|--privileged" Dockerfile*
   ```text

   **b. CI/CD**

   ```bash
   # Check workflow security
   rg "secrets\.|env\.|password" .github/workflows/*.yml
   ```text

   **c. Infrastructure**

   ```bash
   # Terraform/CloudFormation issues
   rg "publicly_accessible.*true|encrypted.*false" --type=tf
   ```text

6. **Generate Security Report**

   ```markdown
   # Security Scan Report

   **Project**: my-app
   **Scan Date**: 2025-01-15
   **Risk Level**: HIGH

   ## Executive Summary

   | Category | Critical | High | Medium | Low |
   |----------|----------|------|--------|-----|
   | Secrets | 1 | 2 | 0 | 0 |
   | Dependencies | 0 | 3 | 5 | 2 |
   | Code | 0 | 1 | 4 | 3 |
   | **Total** | **1** | **6** | **9** | **5** |

   ## Critical Issues

   ### 1. Hardcoded AWS Credentials
   - **File**: `src/config/aws.ts:15`
   - **Type**: Secret Exposure
   - **Risk**: Full AWS account compromise
   - **Remediation**:
     1. Immediately rotate the exposed credentials
     2. Move to environment variables
     3. Add file to .gitignore
     4. Consider git history cleanup

   ```typescript
   // BEFORE (vulnerable)
   const awsConfig = {
     accessKeyId: 'AKIA...',  // EXPOSED
     secretAccessKey: '...'   // EXPOSED
   };

   // AFTER (secure)
   const awsConfig = {
     accessKeyId: process.env.AWS_ACCESS_KEY_ID,
     secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
   };
   ```text

   ## High Severity Issues

   ### 2. SQL Injection Vulnerability

   - **File**: `src/api/users.ts:45`
   - **Type**: Injection (OWASP A03)
   - **Risk**: Database compromise

   ```typescript
   // BEFORE (vulnerable)
   const query = `SELECT * FROM users WHERE id = ${userId}`;

   // AFTER (secure)
   const query = 'SELECT * FROM users WHERE id = $1';
   const result = await db.query(query, [userId]);
   ```text

   ### 3. Vulnerable Dependency: lodash < 4.17.21

   - **CVE**: CVE-2021-23337
   - **CVSS**: 7.2 (High)
   - **Fix**: `npm install lodash@4.17.21`

   ## Medium Severity Issues

   ### 4. XSS via dangerouslySetInnerHTML

   - **File**: `src/components/Comment.tsx:23`
   - **Remediation**: Sanitize input with DOMPurify

   ## Dependency Vulnerabilities

   | Package | Current | Fixed | CVE | Severity |
   |---------|---------|-------|-----|----------|
   | lodash | 4.17.19 | 4.17.21 | CVE-2021-23337 | High |
   | axios | 0.21.0 | 0.21.1 | CVE-2021-3749 | High |
   | minimist | 1.2.5 | 1.2.6 | CVE-2021-44906 | Medium |

   ## Secrets Found

   | Type | File | Line | Status |
   |------|------|------|--------|
   | AWS Key | src/config/aws.ts | 15 | ACTIVE |
   | API Token | .env.example | 3 | Example only |

   ## Recommendations

   ### Immediate Actions (This Week)

   1. Rotate exposed AWS credentials
   2. Fix SQL injection vulnerability
   3. Update lodash and axios

   ### Short Term (This Sprint)

   1. Add secrets scanning to CI/CD
   2. Implement parameterized queries everywhere
   3. Add security linting (eslint-plugin-security)

   ### Long Term

   1. Conduct full penetration test
   2. Implement security training
   3. Add dependency update automation

   ## CI/CD Integration

   Add to your pipeline:

   ```yaml
   - name: Security Scan
     run: |
       npm audit --audit-level=high
       npx eslint --plugin security .
   ```text

   ```text

7. **Provide Fix Commands**

   ```bash
   # Fix dependency vulnerabilities
   npm audit fix

   # Update specific vulnerable package
   npm install lodash@latest

   # Add security ESLint rules
   npm install -D eslint-plugin-security

   # Set up pre-commit hooks
   npx husky add .husky/pre-commit "npm run security-check"
   ```text

## Output Structure

```markdown
# Security Scan Report

## Summary
[Risk level and issue counts]

## Critical Issues
[Must fix immediately]

## High Severity
[Fix this sprint]

## Medium/Low
[Plan to address]

## Dependency CVEs
[Vulnerable packages]

## Secrets Found
[Exposed credentials]

## Recommendations
[Prioritized remediation]
```text

## OWASP Top 10 Checks

| Risk | Check |
|------|-------|
| A01 Broken Access Control | Auth bypass patterns |
| A02 Cryptographic Failures | Weak encryption, exposed secrets |
| A03 Injection | SQL, command, LDAP injection |
| A04 Insecure Design | Missing security controls |
| A05 Security Misconfiguration | Debug mode, default creds |
| A06 Vulnerable Components | Outdated dependencies |
| A07 Auth Failures | Weak passwords, session issues |
| A08 Data Integrity Failures | Insecure deserialization |
| A09 Logging Failures | Missing audit logs |
| A10 SSRF | Server-side request forgery |

## Notes

- This is a static analysis scan, not a penetration test
- False positives may occur, verify findings
- Secrets should be rotated even if .gitignore'd
- Regular scans should be part of CI/CD
- Consider professional security audit for critical apps
