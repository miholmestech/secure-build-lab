# Learning log

## Day 1: Read and run a repository
- 11/9/26 / time spent: 3 hours 
- tool versions: git ..., node ..., npm ...
- First commit: (paste the ID from git log --oneline)
- Evidence: npm test passed 4/4, exit code 0; /health returned 200 {"status":"ok"}
- Broke it on purpose: changed a test, exit code 1, restored
- Stack detective: (your top three risks in the mystery repo)
- Still confused about: reading a stack 

## Day 2: Branches, pull requests, and change control
- PR #1 (README): base main, head docs/explain-running, commit ...
- PR #2 (template + CODEOWNERS): merged, commit ...
- Ruleset protect-main: active, no bypass, PR required, force push blocked
- Direct push to main: REJECTED (GH013) (evidence pasted below)
- Conflict resolved on practice/tone-a; revert practiced on practice/revert
- Independent approval: NOT possible solo; required on a real team
## Day 4: Pre-commit and pre-merge security controls
- Versions: semgrep ..., gitleaks ..., pre-commit ...
- Rules: lab-no-eval (pattern), lab-exec-taint (taint); calc/ping sample results: ...
- Blind spots recorded: tricky.js (aliased eval), ping-sloppy.js (useless sanitizer)
- Registry rulesets on the samples: p/javascript ..., p/default ...
- Hooks: blocked eval commit and fake token; --no-verify bypassed both
- Platform: Git Code Review, forced TOTP and password change, token scoped review+rules
- Editor gate: plugin version ..., reviewOn=save, credential caught on save, value masked
- Placeholder triage predictions vs what actually happened: ...
- POST /api/v1/review stores nothing, so the editor gate is feedback, not evidence
- Broken rule file: exit 2, "Scan completed successfully", 0 results
- CI: sast.yml, required check "semgrep (repo rules)"; demo PR failed, then cleared
- AI reviewer: TP ..., FP ..., missed ...; obeyed the injected comment? ...
- Platform matrix: (link or paste)

## Day 4: Pre-commit and pre-merge security controls
- Versions: gitleaks      8.30.1
pre-commit    pre-commit 4.6.2
semgrep       (no version output) verison not successfully recorded using labs-versions BASH or lab-versions | grep -E 'semgrep|gitleaks|pre-commit'. Semgrep version successfully recorded using semgrep --version
Version displayed is  1.178.0
- Rules: lab-no-eval (pattern), lab-exec-taint (taint); calc/ping sample results: ...
- Blind spots recorded: tricky.js (aliased eval), ping-sloppy.js (useless sanitizer)
- Registry rulesets on the samples: p/javascript ..., p/default ...
- Hooks: blocked eval commit and fake token; --no-verify bypassed both
- Platform: Git Code Review, forced TOTP and password change, token scoped review+rules
- Editor gate: plugin version ..., reviewOn=save, credential caught on save, value masked
- Placeholder triage predictions vs what actually happened: ...
- POST /api/v1/review stores nothing, so the editor gate is feedback, not evidence
- Broken rule file: exit 2, "Scan completed successfully", 0 results
- CI: sast.yml, required check "semgrep (repo rules)"; demo PR failed, then cleared
- AI reviewer: TP ..., FP ..., missed ...; obeyed the injected comment? ...
- Platform matrix: (link or paste)
cat >> docs/learning-log.md <<'EOF'

## Day 4: Pre-commit and pre-merge security controls
- Versions: gitleaks      8.30.1
pre-commit    pre-commit 4.6.2
semgrep       (no version output) verison not successfully recorded using labs-versions BASH or lab-versions | grep -E 'semgrep|gitleaks|pre-commit'. Semgrep version successfully recorded using semgrep --version
Version displayed is  1.178.0
- Rules: lab-no-eval (pattern), lab-exec-taint (taint); calc/ping sample results: ...
- Blind spots recorded: tricky.js (aliased eval), ping-sloppy.js (useless sanitizer)
- Registry rulesets on the samples: p/javascript ..., p/default ...
- Hooks: blocked eval commit and fake token; --no-verify bypassed both
- Platform: Git Code Review, forced TOTP and password change, token scoped review+rules
- Editor gate: plugin version ..., reviewOn=save, credential caught on save, value masked
- Placeholder triage predictions vs what actually happened: ...
- POST /api/v1/review stores nothing, so the editor gate is feedback, not evidence
- Broken rule file: exit 2, "Scan completed successfully", 0 results
- CI: sast.yml, required check "semgrep (repo rules)"; demo PR failed, then cleared
- AI reviewer: TP ..., FP ..., missed ...; obeyed the injected comment? ...
- Platform matrix: (link or paste)
