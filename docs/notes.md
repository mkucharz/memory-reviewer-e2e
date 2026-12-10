# Notes

The service is intentionally tiny so review feedback stays focused on one change.

## Service surface

- `get_user(conn, username)` returns a single `(id, username)` row using a
  parameterised query.
- `render_health()` returns `"ok"` for health checks.

## CI fixtures

`.github/workflows/ci.yml` runs on pull requests. Labels opt into deterministic
behaviour: `test:ci-fail` fails the job, and `test:ci-slow` adds a 30 second
delay.
