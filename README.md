# security-action

Run security checks against the current repository. The current check set includes [`zizmor`](https://docs.zizmor.sh/) for GitHub Actions workflows and conditional [`cargo-deny`](https://embarkstudios.github.io/cargo-deny/) checks when `Cargo.lock` exists and has changed.

## Usage

This action checks out the repository internally and runs the configured security checks. Today, that includes `zizmor --config "${{ github.action_path }}/zizmor.yml" --strict-collection --show-audit-urls=always --min-severity=medium .`, so the job fails on collection errors and on medium-severity or higher findings.

If the checked-out repository has `Cargo.lock` and the current pull request or push diff changes it, the action also installs `cargo-deny` 0.22.3 and runs `cargo deny --config "${{ github.action_path }}/deny.toml" check`.

## Configuration

The zizmor check passes its bundled config file at `${{ github.action_path }}/zizmor.yml` to `zizmor`. The current shared config includes:

```yaml
rules:
  dangerous-triggers:
    ignore:
      # oxc-project/oxc: the `issue_comment` job only starts on an exact `/monitor-oxc run`
      # comment on a pull request. Its first step fails unless the commenter has triage
      # permission, before any secret is used. The workflow never checks out or runs
      # pull request code, and passes the branch name to scripts only through `env`.
      - monitor-oxc.yml
      # oxc-project/oxc: anyone can trigger the `issue_comment` job, and the text reaches an
      # AI agent with a shell. The agent's commands run in a container without secrets, in a
      # job without a write token. A separate job applies the resulting patch from a clean
      # checkout and never runs the agent or the patched code. Remove this entry if that changes.
      - triage.yml
  secrets-outside-env:
    config:
      allow:
        - APP_ID
        - APP_PRIVATE_KEY
```

The cargo-deny check passes its bundled config file at `${{ github.action_path }}/deny.toml` to `cargo-deny`.

The license policy allows `Apache-2.0 WITH LLVM-exception` and skips license checks for unpublished workspace crates (`publish = false`). Dependencies are still checked.

# [Sponsored By](https://oxc.rs/sponsor)

<p align="center">
  <a href="https://oxc.rs/sponsor">
    <img src="https://raw.githubusercontent.com/oxc-project/sponsors/main/sponsors.svg" alt="Our sponsors" />
  </a>
</p>
