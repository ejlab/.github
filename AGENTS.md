# Maintaining organization community defaults

This public repository supplies default contribution files to repositories under the same owner. Keep examples generic and suitable for public use. A change to a default can affect multiple repositories.

- Edit web issue forms in .github/ISSUE_TEMPLATE/ and the pull request body in .github/PULL_REQUEST_TEMPLATE.md. CONTRIBUTING.md is contributor-facing guidance.
- When changing a form label or PR heading, check the body parser in .github/workflows/standards.yml and notify maintainers of downstream CLI templates and validators in the change record. Keep required sections consistent.
- Test a complete body and one with a required section missing. A manual workflow dispatch runs the validator’s built-in smoke check. To verify inheritance, inspect the new-issue chooser in a repository without its own issue forms.
- Keep the workflow on a standard runner with minimal permissions. Use anonymized examples in issues, pull requests and test output.
