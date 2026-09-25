# Hi, I'm Milan Aryal 👋

I build practical, transparent open-source tools that make repository
maintenance safer and easier to review.

## Featured project

[![OSS Link Auditor: Broken links. Visible redirects. Human review.](https://raw.githubusercontent.com/Aryalmilan-max/oss-link-auditor/main/assets/social-preview.png)](https://github.com/Aryalmilan-max/oss-link-auditor)

### [OSS Link Auditor](https://github.com/Aryalmilan-max/oss-link-auditor)

A dependency-free Python CLI and GitHub Action that turns broken links, silent
redirects, and unsafe network targets into one source-aware trust report.

- Reports the exact Markdown file and line for every finding
- Separates healthy links, redirects, cross-host redirects, failures, and blocked targets
- Produces text, Markdown, and JSON output for both humans and automation
- Blocks private and loopback network targets by default
- Keeps TLS verification enabled and never rewrites content automatically

```yaml
- uses: Aryalmilan-max/oss-link-auditor@v0.1.0
  with:
    paths: |
      README.md
      docs
    fail-on-broken: "true"
```

## Engineering interests

- Developer tools and maintainable command-line interfaces
- Documentation quality and trustworthy automation
- GitHub Actions and open-source contributor experience
- Security-conscious network tooling

If the project is useful, try the
[60-second demo](https://github.com/Aryalmilan-max/oss-link-auditor#see-it-in-60-seconds),
open a focused issue, or contribute a test for a real maintainer workflow.

