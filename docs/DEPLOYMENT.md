# Deployment, acceptance and rollback

Use Python 3.11+, Node 22+, Git and Docker Compose 2.24.4+. Runtime installation requires at least 2 GiB free and 8 GiB system RAM. Have the existing local image, model, TLS CA and running GENIE.AI baseline available. The installer verifies pinned Git ancestry and the checked-in snapshot anchors. It accepts only the known baseline digest, the package digest or a listed pristine upstream copy for the touched paths. Inventory any local UI configuration hosted outside the checkout. The release defaults to a distinct frontend image tag so the prior image can remain cached. Validate available backend and Docker image disk where the daemon stores data if it is on another filesystem.

Run these commands from the extracted correction directory.

```sh
bash install.sh --verify-package
bash install.sh --dry-run /workspaces/rivne-energy-assistant/genie-ai
bash install.sh --install /workspaces/rivne-energy-assistant/genie-ai
bash verify.sh /workspaces/rivne-energy-assistant/genie-ai
```

For the database-host binding and Kong access-log hardening, add `--harden-infrastructure` to Dry Run and Install during the same maintenance window. Those two services are recreated and may briefly interrupt requests. The installer uses existing images and volumes and checks resulting ArangoDB loopback publication when that option is selected. For an installation already made without this option, apply the checked Compose changes in a maintenance window with the same three overlay flags, using `docker compose -f docker-compose.yaml -f docker-compose.rivne.yaml -f docker-compose.rivne-advisory.yaml up -d --no-deps --no-build --pull never --force-recreate --wait arango-vector-db kong` from the checkout. Include `--harden-infrastructure` when running Verify to check the binding. If infrastructure was recreated outside the installer, recreate those two services from the restored overlays after rollback.

Use `RIVNE_CA` for the certificate used by your established tunnel. For a non-localhost gateway set `RIVNE_ACCEPTANCE_URL` to its HTTPS origin and set `RIVNE_EXPECTED_ISSUERS` to the exact configured public realm issuer or comma-separated allowlist. `RIVNE_EXPECTED_CLIENT` defaults to `genie-app`. To enable audience binding, confirm the Keycloak audience mapper and the minted token's intended API audience before setting `RIVNE_JWT_AUDIENCE` in the existing deployment configuration and exercising an authenticated request. Changing Keycloak realm configuration remains an operator action.

## Authenticated checks

```sh
bash install.sh --acceptance /workspaces/rivne-energy-assistant/genie-ai
```

The API runner first confirms an unauthenticated 401. It prompts privately for a fresh browser-client Keycloak access token and checks its format, expiry, issuer and configured binding. The gateway and backend validate it cryptographically. The runner then checks General Chat, the exact intensity result and Ukrainian heating follow-up on separate request sessions. Use a dedicated account and synthetic building data. A 401 after valid preliminary claims requires checking the server's issuer discovery aliases and JWKS, client audience mapper, token clock and forwarded Authorization header. A 503 calls for a gateway, backend and private inference health check. The earlier acceptance tool could not distinguish these cases and the private deployment was unavailable to identify the historical 401 root cause.

For actual browser acceptance on a visible desktop with trusted access to the Codespace, install `playwright-core` into a test-only directory, set `RIVNE_PLAYWRIGHT` to its module path, and set `CHROMIUM` if required. Run the browser acceptance command from the package directory.

```sh
RIVNE_BROWSER_LIVE=1 RIVNE_BROWSER_URL=https://localhost node tests/browser.cjs
```

Sign in with the dedicated acceptance account in the browser it opens. The script uses the active browser session and normal controls. It does not save authentication state to disk. For a manual check, repeat the eight scenarios printed by the runner from independent conversations. Start a fresh conversation before language and calculation trials and retain a saved chat to confirm reopen. Exercise both sidebars at 390 px, 1366 px and 1536 px. Tab through scope, language, calculator and composer. Escape from the calculator and verify that focus returns to its trigger. Check that the tab title and favicon identify Rivne, and that blocked geolocation does not interrupt the application. Confirm the synthetic test transcript opens in a Unicode text editor when exported in Ukrainian. Fixture mode is for isolated frontend testing and uses local synthetic OIDC state and mocked HTTP responses.

## Rollback

```sh
bash install.sh --rollback /workspaces/rivne-energy-assistant/genie-ai
```

Rollback uses the recorded hashes and mode of each touched file. Later edits stop rollback before a file is overwritten. Original files are backed up in the private `.rivne-consolidated-correction` directory. A build failure restores source changes automatically. A health failure also recreates services already changed using the prior Compose configuration and locally cached images. If the process is interrupted, use the same rollback command with the retained journal. The installer leaves the Git index, Keycloak configuration, trusted certificate, tunnel, volumes and inference model in place.

The following commands rehearse a source-only installation on the extracted snapshot.

```sh
bash install.sh --dry-run --source-only /path/to/snapshot
bash install.sh --install --source-only /path/to/snapshot
bash verify.sh --source-only /path/to/snapshot
bash install.sh --rollback --source-only /path/to/snapshot
```
