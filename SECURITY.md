# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 3.5.x   | :white_check_mark: |
| < 3.5   | :x:                |

## Reporting a Vulnerability

If you discover a security vulnerability in AURUM Framework, please report it responsibly.

### How to Report

1. **Do NOT** open a public GitHub issue
2. Email details to: joaolozano-lendario@users.noreply.github.com
3. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### What to Expect

- Acknowledgment within 48 hours
- Status update within 7 days
- Fix timeline based on severity

### Scope

**In Scope:**
- Code execution vulnerabilities
- Data exposure risks
- Authentication/authorization issues
- Injection vulnerabilities in commands

**Out of Scope:**
- Issues in dependencies (report to upstream)
- Theoretical attacks without proof of concept
- Social engineering attacks

## Security Best Practices

When using AURUM:

1. **Never commit secrets** to STATE.yaml or config.yaml
2. **Use config.example.yaml** as a template
3. **Review external sources** before deep mining
4. **Keep Claude Code updated** to latest version

## Acknowledgments

We appreciate responsible disclosure and will acknowledge security researchers who report valid vulnerabilities.
