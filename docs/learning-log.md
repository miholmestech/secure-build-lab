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
## Day 3: CI/CD pipelines
- Workflow ci.yml merged (PR #...), first green run on main: run #...
- GITHUB_TOKEN permissions seen in "Set up job": Contents read, Metadata read
- Broke a test on purpose: exit 1 locally, ci / test red, merge button STILL clickable
- Required check added to protect-main; red PR blocked (evidence below)
- Reusable workflow: check renamed to "node / test", ruleset updated
- GitLab translation: ~/scratch/translated.yml validated with check-jsonschema
- Spot the bug: (list the problems you found)
- Three sentences: PR checks / build from merged revision / approve + deploy the artifact
