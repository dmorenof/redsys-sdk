# Changelog

## [0.2.0] — 2026-12-04

**Breaking: the runtime namespace is now `SDKGenerator\Runtime`** (it was `Dmorenof\SdkRuntime`). Requires `sdk-generator/sdk-runtime` `^2.0.0`. The SDK's own namespace (`Redsys\`) and its classes are unchanged, so code that only uses them keeps working. Code that names runtime classes directly (for example `ApiException`, `Security\SecurityCredentials` or `Transport\RetryPolicy`) changes `Dmorenof\SdkRuntime\` to `SDKGenerator\Runtime\`. No behavior change. The gateway code is written by hand; only its references to the runtime change.

## [0.1.1] — 2026-12-03

New package name: `sdk-generator/redsys-sdk`. The repository moved to the [sdk-generator](https://github.com/sdk-generator) organization; install it with `composer require sdk-generator/redsys-sdk`. The package declares `replace: dmorenof/redsys-sdk`, and `dmorenof/redsys-sdk` is abandoned in favour of the new name. Requires `sdk-generator/sdk-runtime` `^1.15.0` (the new name of `dmorenof/sdk-runtime`). The namespace and the code are unchanged.

## [0.1.0]

First release. Redsys TPV Virtual for PHP 8.4 on `dmorenof/sdk-runtime` ^1.12.0:

- Redirection payments (`RedirectForm`) and REST payments with 3-D Secure (`Gateway`: `iniciaPeticionREST` and `trataPeticionREST`).
- Signed requests (HMAC_SHA512_V2, plus the older HMAC_SHA256_V1 and SHA256_V1 versions) and verified answers (`InvalidSignatureException`).
- Typed parameters and results (`Dto\Parameters`, `Dto\Result`, `Dto\Emv3ds`), environments (development, integration, test, live) and response codes.
- Verified against the real Redsys test environment (see the README for what that covers and what it does not).
