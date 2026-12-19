# Project workflow

Work directly on `main` and stay on it. Do not create a separate branch unless
the user requests one.

After completing changes, run the relevant checks, then automatically commit
and push all project changes to the current branch on `origin`. Do not wait for
a separate request or confirmation to commit or push.

Use a descriptive commit message. If checks, committing, or pushing fail,
report the failure and preserve the work. Never force-push to resolve a failure.

## GitHub Pages

When this project has a web app for GitHub Pages, include a deployment workflow
with its first deployable version. Reuse an existing Pages workflow when
available. On pushes to `main`, build the app if needed and deploy only the
public site files with GitHub Actions. Use the repository's Pages base path
for asset URLs. Verify the first deployment and report the live site URL.
