# Security Audit

Agent skill for security auditing and pentesting.

## Features

- 🔍 **Vulnerability Analysis** - Identifies security issues in code
- 🎯 **Attacker Mindset** - How would exploit each vulnerability
- 📋 **OWASP Checklists** - Top 10 and more
- 🔧 **Remediations** - Example code to fix issues

## Installation

```bash
npx skills add Prismas33/security-audit
```

## Usage

Ask the agent:
- "Analyze the security of this API"
- "How would you attack this endpoint?"
- "Do a security audit on auth"
- "Pentester mode: check for vulnerabilities"
- "OWASP check on this code"

## Structure

```
security-audit/
├── SKILL.md                      # Main instructions
├── README.md                     # This file
└── references/
    └── attack-patterns.md        # Detailed attack patterns
```

## Limitations

This skill **DOES NOT replace** a professional pentest. It's useful for:
- ✅ Security code review
- ✅ Identify obvious vulnerabilities
- ✅ Attack education
- ✅ Best practices checklist

## Author

Prismas33

## License

MIT
