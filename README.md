# Accessibility-audian-# Accessibility Baseline & Repository Architecture Audit

Intern: MANIKANDAN R
Domain: Full Stack Web Development
Website Audited: https://example.com

## Lighthouse Audit Summary
Performance: 92
Accessibility: 88
Best Practices: 95
SEO: 90

## 5 Issues Found

1. Images missing alt text - Priority: High
Fix: Add descriptive alt text to all images.

2. Low color contrast in footer text - Priority: High
Fix: Increase contrast ratio to 4.5:1.

3. Buttons not reachable by keyboard Tab key - Priority: Medium
Fix: Add tabindex and visible focus outline.

4. Heading order is not proper (h1 to h3) - Priority: Medium
Fix: Follow sequential heading structure.

5. Form inputs missing labels - Priority: High
Fix: Add label tag for every input field.

## Project Architecture
client/ - Frontend code
server/ - Backend code
docs/ - Documentation and audit report
tests/ - Test files
