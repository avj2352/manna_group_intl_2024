# Contributing

Always create a branch before making changes. Open a pull request (PR) into
`master` and merge it to trigger the website deployment. Do not commit or push
changes directly to `master`.

> NOTE: To read and access API. Refer to the [Swagger Docs on API](https://manna-grp-intl-api.fly.dev/docs)

## Run the app on localhost

Install Git, Node.js 22, and Bun. The deployment pipeline also uses Node.js 22
and Bun to build the UI.

Clone the repository and create your working branch:

```sh
git clone git@github.com:avj2352/manna_group_intl_2024.git
cd manna_group_intl_2024
git switch master
git pull --ff-only origin master
git switch -c feature/your-change
```

For an existing checkout, start from a clean working tree, update `master`, and
create a new branch using the last three commands above. Use `feature/`, `fix/`,
`refactor/`, or `docs/` prefixes as appropriate.

Install the UI dependencies and create a local configuration file:

```sh
cd ui
bun install
cp .env.example .env
```

If `.env` already exists, keep it rather than overwriting it. Fill in its values
using the configuration provided by a maintainer:

| Variable | Purpose |
| --- | --- |
| `VITE_APP_VERSION` | Version displayed in the UI; keep aligned with the release |
| `VITE_AUTH0_DOMAIN` | Auth0 tenant domain |
| `VITE_AUTH0_CLIENT` | Auth0 application's public client ID |
| `VITE_AUTH0_AUDIENCE` | Auth0 API identifier; this is not the website URL |
| `VITE_STRIPE_KEY` | Stripe publishable key |
| `VITE_API_URL` | Backend API base URL |

The example points to the deployed backend, so a local API server is not
required for UI development. Requests from localhost use that backend's data;
use a development backend and Stripe test configuration when testing mutations
or checkout. Ask a maintainer for the appropriate configuration.

Auth0 must allow your local origin, `http://localhost:5173`, in the application's
callback, logout, and web origin settings. Ask a maintainer to configure these
if local login fails. The “Switch Role” menu appears only after the backend
confirms that the signed-in account is an admin.

Start the app:

```sh
bun run dev -- --port 5173 --strictPort
```

Open **http://localhost:5173**. Restart the server after changing environment
or styling configuration.

The tracked `ui/postcss.config.cjs` and `ui/tailwind.config.cjs` generate the
Tailwind and DaisyUI styles automatically. Keep these files and their `.cjs`
extensions; no CSS download or separate styling command is needed.

Never commit `.env` files or credentials. `VITE_*` variables are included in the
browser bundle, so they must contain public client configuration only. Backend
secrets, AWS credentials, and Stripe secret keys do not belong in these values.

## Validate and open a PR

From `ui/`, verify the production build and check the affected pages locally:

```sh
bun run build
bun run preview
```

Open the preview URL printed by Vite. Run relevant tests for behavior changes
with `bun run test -- --run`. Update `CHANGELOG.md` when documenting a release
or user-visible change.

From the repository root, review and commit only the intended files:

```sh
git status
git diff
git add <changed-files>
git commit -m "Describe the change"
git push -u origin HEAD
```

Open a PR on GitHub with **base: `master`** and **compare: your branch**. Include
what changed and how you tested it. Alternatively, with GitHub CLI installed
and authenticated, run:

```sh
gh pr create --base master --fill
```

Collaborators with write access or higher can review and merge PRs into
`master`, including their own PRs. Approvals are currently optional; review is
encouraged. GitHub does not permit literal self-approval, but a contributor can
merge their own PR without another approval. Resolve review conversations
before merging. Force pushes and deletion of `master` are blocked.

## Merge and deploy

Merge the PR into `master` when it is ready to go live. The
[`deploy_UI` workflow](.github/workflows/deploy_UI.yml) listens for closed PRs
targeting `master` and deploys only when the PR was **merged**. Opening a PR,
pushing commits, or closing it without merging does not deploy the website.

The workflow checks out the merged commit, installs dependencies, injects the
six UI configuration values from GitHub Actions repository secrets, builds the
UI, and deploys `MannaGroupIntlAppSiteStack` through AWS CDK. It does not deploy
the Python API or every infrastructure stack.

Local `.env` changes do not update GitHub Actions secrets. A repository
administrator must update the corresponding secret when deployment settings
change. For release bumps, also update the `VITE_APP_VERSION` repository secret
so it agrees with the UI, API, infrastructure metadata, and changelog. Keep
secret values out of PR descriptions, documentation, and logs.

Follow the run in [GitHub Actions](https://github.com/avj2352/manna_group_intl_2024/actions/workflows/deploy_UI.yml).
A merged PR does not by itself confirm deployment success: wait for the run to
succeed, then verify the version and affected pages at
[mannagroupintl.com](https://mannagroupintl.com/).
