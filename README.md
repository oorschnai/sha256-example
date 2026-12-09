# Apps SHA-256 staging smoke test

Minimal Dockerfile App for checking a SHA-256 Git repository through the
Apps panel, apps-api and Builder on staging.

This directory is a separate Git repository initialized with
`git init --object-format=sha256`. Check its format and full commit ID:

```bash
git rev-parse --show-object-format
git rev-parse HEAD
```

Create an empty **SHA-256** repository on GitHub (do not initialize it with a
README), then publish this repository:

```bash
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

In the Apps staging panel, create a backend App from this Git repository.
Choose the Dockerfile at the repository root and port 8080 if the panel asks.
After the deploy succeeds, open the App URL and look for
`sha256-git-commit-ok`. Compare the deployed commit with `git rev-parse HEAD`.

