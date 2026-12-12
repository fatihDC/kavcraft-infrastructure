# Security Policy

## Scope

This repository is documentation-only. It must not contain credentials, access tokens, private endpoints, production configurations, databases, player records, UUID lists, logs, worlds, plugin JARs, private keys, certificates, or VDS transfer snapshots.

## Reporting

Do not open a public issue containing a secret or personal data. Contact the repository owner through a private channel and include only the affected file/path and the type of exposure. Do not reproduce the value.

## If exposure is suspected

1. Remove the affected artifact from the publication set.
2. Revoke or rotate any real credential that may have been exposed.
3. Review repository history and any copies already distributed.
4. Re-audit the sanitized repository before publishing again.

The original KavCraft working directory is not a safe publication source. Only reviewed files from this separate portfolio directory are in scope.