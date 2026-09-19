# Security Hardening

A checklist for taking a Ragmux installation public, or just making an internal one
harder to get wrong. This doesn't repeat [SECURITY.md](https://github.com/Ragmux/ragmux/blob/main/SECURITY.md)
— that's where to report a vulnerability and what's in scope. This page is the
operational steps.

1. **Terminate TLS in front, and only turn on `TRUST_PROXY_HEADERS` once you actually
   are behind a proxy.** Set `TRUSTED_PROXY_CIDRS` and `SECURE_COOKIES` alongside it.
   Turning `TRUST_PROXY_HEADERS` on without a proxy in front lets any client hand the
   gateway whatever source address it likes — every IP-based decision (login rate
   limiting, audit log entries) starts trusting a header the client itself controls.

2. **Keep `SECRET_KEY` out of the image and with your backups.** The
   `DATA_DIR/secret.key` file fallback exists for development only — it means each
   replica invents its own key, which is exactly the mismatch in
   [Troubleshooting → Startup failures](Troubleshooting#3-startup-failures). Rotation
   path: [Operations Runbook → Rotate SECRET_KEY](Operations-Runbook#4-rotate-secret_key).

3. **Lock down `/metrics`.** `METRICS_ENABLED=true` refuses to start unless you also
   set `METRICS_TOKEN` or bind `METRICS_LISTEN` to a loopback address — the metric set
   names every project and model and reports per-project spend, so it won't start
   silently unauthenticated. In every recipe on this wiki the gateway runs in a
   container, so a loopback `METRICS_LISTEN` only binds *the container's own* loopback
   and stays unreachable from a Prometheus next to it — `METRICS_TOKEN` is the one that
   actually applies to a containerised deployment; the loopback route only helps a bare
   `ragmux` binary running directly on a host next to Prometheus. Details:
   [Operations Runbook → Metrics and traces](Operations-Runbook#7-metrics-and-traces).

4. **Leave the SSRF guard on.** `ALLOW_PRIVATE_UPSTREAMS=true` turns the filter off
   entirely and re-enables `HTTP_PROXY`/`HTTPS_PROXY` for provider calls with it; a
   single host only needs an entry in `PRIVATE_UPSTREAM_ALLOWLIST` instead. The image
   download path **does not inherit this exemption and cannot** — a key holder chooses
   the `image_url`, not an operator, so it runs its own stricter policy regardless of
   what the upstream allowlist says. See
   [Troubleshooting → Private upstream refused](Troubleshooting#6-private-upstream-refused).

5. **Practice key hygiene.** Scope keys narrowly, set `expires_at`, give sub-limits to
   keys you hand to less-trusted callers, and revoke what's unused. A key with
   attributed request history can't be deleted, only revoked
   ([Troubleshooting → Admin API errors](Troubleshooting#2-admin-api-errors)) — that's
   by design, so usage history survives the key that produced it.

6. **Understand what a role does and does not bound.** Roles gate the **admin
   surface** — who can see the Users screen, edit prices, mint a management key. They
   do not gate `/v1` spend: any active user can mint their own gateway key and spend
   against whatever a project and that key allow, regardless of role (ADR-003). That
   makes demoting and deactivating two different tools: demoting a user to `viewer`
   narrows their `sk-mgmt-…` key's admin access immediately, but does nothing to a
   `sk-user-…` gateway key they already hold — it keeps spending. Deactivating the
   account is what actually stops it (`401 key_owner_inactive`). See
   [FAQ](FAQ#a-viewer-created-an-api-key-and-spent-money) for the concrete case this
   bit someone on.

7. **Pin and verify the image.** Pin a version or digest rather than tracking `latest`,
   and verify the signature before deploying it — every image from v0.3.1 onward is
   cosign-signed:

   ```sh
   cosign verify ghcr.io/ragmux/ragmux:<tag> \
     --certificate-identity-regexp '^https://github.com/[Rr]agmux/ragmux/.github/workflows/release.yml@refs/tags/v' \
     --certificate-oidc-issuer https://token.actions.githubusercontent.com
   ```

8. **Treat budgets and rate limits as a blast radius.** Give every project a ceiling —
   a project with no `rate_limit_rpm`, `rate_limit_tpm`, `budget_daily_tokens` or
   `budget_monthly_tokens` set can spend without bound. And once more, because it's the
   single most common misconfiguration in this codebase: `0` on any of these fields
   means **unlimited**, not zero — see [FAQ](FAQ#i-set-a-limit-to-0-and-nothing-is-limited).

9. **Know your retention.** `LOG_RETENTION_DAYS` (default 90) and
   `AUDIT_RETENTION_DAYS` (default 365) control how long request logs and the audit
   trail live; `0` keeps rows forever on either. The audit log is what answers "who did
   this" after the fact — decide how long you need that answer available before an
   incident makes you wish you'd set it differently. Full behaviour:
   [Users and limits → Metrics and retention](https://ragmux.com/docs/users-and-limits/#metrics-and-retention).

10. **Mind the AGPL network clause.** Ragmux is AGPL-3.0-or-later: if you run a
    modified version of it and let users interact with it over a network, you must
    offer those users the modified source, not just users you hand a binary to.
    Unmodified use, including behind your own auth and branding, doesn't trigger this.

## Next

- [Operations Runbook](Operations-Runbook) — the backup, rotation and upgrade
  procedures referenced above.
- [Troubleshooting](Troubleshooting) — what it looks like when one of these isn't
  configured yet.
- [SECURITY.md](https://github.com/Ragmux/ragmux/blob/main/SECURITY.md) — reporting a
  vulnerability, supported versions, image verification details.
