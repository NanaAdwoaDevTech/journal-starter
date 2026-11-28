# Phase 6 evidence

Text output captured on Nov 28, 2026 while the stack was live. No secret values are shown.

## Deployed commit

- Head of `main`: `7917484901e5a6cbf0925705f69743785f7ce03c` (merge of PR #17).
- `curl -s https://nana-journal.duckdns.org/version` returned `{"commit":"7917484901e5a6cbf0925705f69743785f7ce03c"}`.
- GitHub Deployments: production, Active, for `main` (#17), via CI run #55.
- CodeQL run #7 for `7917484` succeeded and code scanning shows 0 open alerts.
- Course verification "Secure Your Journal API": passed on Nov 28, 2026.

## 1. Service identity

- `aws eks list-pod-identity-associations` listed `journal journal-api` (and `observability otel-collector`).
- The pod environment contains `AWS_CONTAINER_CREDENTIALS_FULL_URI` and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE` (Pod Identity) and no access keys.
- The `journal-api` role can only call `secretsmanager:GetSecretValue` on two secrets.

## 2. Secrets from the vault

- Pod environment variable names include `SECRETS_SOURCE` and `AWS_REGION`. `DATABASE_URL` and `OPENAI_API_KEY` are not present.
- `kubectl -n journal get secrets` listed only `journal-tls` (the certificate).
- `GET /entries` returned `{"entries":[],"count":0}`, so the app obtained the database URL from Secrets Manager itself.

## 3. Private database

- `PubliclyAccessible` is `False`.
- The database name resolves to a private address (`10.0.21.181`).
- Its security group allows port 5432 only from another security group, with no IP ranges.
- From my Codespace, a connection to port 5432 failed with "No route to host" (`BLOCKED`).

## 4. HTTPS

- `curl -sI http://nana-journal.duckdns.org/entries` returned `308 Permanent Redirect` to `https://nana-journal.duckdns.org/entries`.
- `GET https://nana-journal.duckdns.org/version` returned `HTTP/2 200` with `strict-transport-security: max-age=31536000; includeSubDomains`.
- The certificate issuer is Let's Encrypt (CN=YR2), expiring Feb 26, 2027.

## 5. Audit logging (Nov 22, trail since destroyed)

- Trail `journal-audit-trail`: logging on, multi-region, log file validation on, 100-day S3 retention.
- A test security group's `CreateSecurityGroup` (12:44:36 UTC), `AuthorizeSecurityGroupIngress` (12:45:08) and `DeleteSecurityGroup` (12:45:44) appeared in the S3 log files.

## 6. Security alert (Nov 22, rule since destroyed)

- An EventBridge rule on security group changes publishes to an SNS topic with an email subscription.
- The test above produced three alert emails.

## Not done

- GuardDuty: `aws guardduty list-detectors` returned `SubscriptionRequiredException` on the Free Plan, so it was not enabled.
