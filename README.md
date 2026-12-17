# xizaw

xizaw validates JSON Web Tokens for jwks score and reports problems in a stable, sortable format.

Jwks score checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/xizaw/releases) and [wiki](https://github.com/tahuq/xizaw/wiki)

## The problem

Edge cases drive this project. Example one: HS256 and RS256 confusion lets a public key be used as an HMAC secret. Example two: the payload is only encoded, not encrypted, unless it is a JWE.

## Quick start

```sh
python -m xizaw sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.

## Setup

```sh
pip install git+https://github.com/tahuq/xizaw
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] xizaw token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] xizaw token=2 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] xizaw token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] xizaw token=4 clock skew between issuer and verifier needs a small leeway
[WARN] xizaw token=5 alg none must be rejected, or anyone can forge a token
[FIXABLE] xizaw token=6 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] xizaw token=7 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] xizaw token=8 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] xizaw token=9 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
