# Creating a GitHub Personal Access Token (PAT)

1. Choose token type (recommended: Fine‑grained)
- Fine‑grained: per-repo, expiry, minimal scopes.
- Classic token: broader scopes (repo) if you prefer.

2. Create the token on GitHub (web UI)
- Sign in to github.com.
- Profile → Settings → Developer settings → Personal access tokens.
- For Fine‑grained: select \"Fine‑grained tokens\" → \"Generate new token\".
- Name the token (e.g., \"anomaly_detection_odoo push token\") and set resource owner (your user/org).
- Select repository access (specific repo(s) or org). If the repo doesn't exist yet, allow access at the org/user level.
- Permissions (minimum for push & submodule work):
  * Repositories → Contents: Read & write
  * Repositories → Metadata: Read
- Set an expiration (30 or 90 days recommended).
- Generate and COPY the token now (GitHub shows it only once).

For classic token (less granular):
- Developer settings → \"Tokens (classic)\" → \"Generate new token (classic)\".
- Choose the `repo` scope (or `public_repo` for public-only), set expiration, generate and COPY.

3. Store the token securely
- Save the token in your password manager. Do NOT paste it into chat or commit it.

4. Recommended local usage (Windows) — use Git Credential Manager (GCM)
- Install GCM: https://github.com/GitCredentialManager/git-credential-manager (if not already installed).
- Configure Git to use it:
  git config --global credential.helper manager
- Set remote WITHOUT embedding the token:
  cd anomaly_detection_odoo
  git remote set-url origin https://github.com/myuser/anomaly_detection_odoo.git
- Push and authenticate when prompted:
  git push -u origin main
  - When asked, enter your GitHub username and paste the PAT as the password.
- GCM will securely cache the credential.

5. One-off (less secure) — embed token in HTTPS URL
- Format: https://<TOKEN>@github.com/myuser/anomaly_detection_odoo.git
- Set remote and push:
  git remote set-url origin https://<TOKEN>@github.com/myuser/anomaly_detection_odoo.git
  git push -u origin main
- Immediately remove the token from the remote URL afterwards:
  git remote set-url origin https://github.com/myuser/anomaly_detection_odoo.git
- Rotate (revoke) the token after use to avoid leaks.

6. Adding the submodule to the parent repo (after the subrepo is on GitHub)
- From workspace root:
  git submodule add https://github.com/myuser/anomaly_detection_odoo.git anomaly_detection_odoo
  git add .gitmodules anomaly_detection_odoo
  git commit -m \"chore: add anomaly_detection_odoo submodule\"
  git push
- Authenticate via GCM / PAT when prompted.

7. Security & best practices
- Prefer fine‑grained tokens with short expirations.
- Use GCM / OS credential helpers instead of embedding tokens in URLs.
- Revoke tokens when they are no longer needed.
- Never share tokens in chat or commit them to source control.

If you create the PAT now, paste the HTTPS URL with the token (https://<TOKEN>@github.com/myuser/anomaly_detection_odoo.git) or paste the token only and I will assemble the URL and finish:
- Push the new repo (anomaly_detection_odoo),
- Add the submodule to the parent repo and commit & push parent changes.

If you prefer, I can proceed local-only (convert parent repo to reference the local subrepo) without any remote pushes.