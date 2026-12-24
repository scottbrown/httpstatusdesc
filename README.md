# httpstatusdesc

A very simple module that maps HTTP status codes from their text
descriptions.  The HTTP status descriptions are taken straight
from [RFC 9110](https://httpwg.org/specs/rfc9110.html#overview.of.status.codes).

This was mainly created because some systems want
you to return both a status code and description, and I don't
want to recreate the wheel each time.

## Contributing

1. Fork the repo
1. Make a pull request
1. Make sure all the status checks pass.

## GitHub Actions lockfile

Every action used by the workflows is pinned to a commit in `.github/workflows/actions.lock`, and the `verify-lockfile` workflow fails if it is out of date. After adding a workflow or changing a `uses:` line, regenerate it and commit both together:

```sh
gh extension install github/gh-actions-lock
gh actions-lock
```

## License

[MIT](LICENSE)
