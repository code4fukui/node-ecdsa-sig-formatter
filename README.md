# ecdsa-sig-formatter

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

[
![Build Status](https://travis-ci.org/Brightspace/node-ecdsa-sig-formatter.svg?branch=master)
](https://travis-ci.org/Brightspace/node-ecdsa-sig-formatter) [
![Coverage Status](https://coveralls.io/repos/Brightspace/node-ecdsa-sig-formatter/badge.svg)
](https://coveralls.io/r/Brightspace/node-ecdsa-sig-formatter)

A small Node.js module to translate ECDSA signatures between the ASN.1/DER format and the JOSE (concatenated R & S) format.

This is useful when working with different cryptographic libraries. For example, Node's native `crypto` module and OpenSSL produce DER-encoded signatures, while the Web Crypto API and many JWT libraries (JWS) use the concatenated R & S format.

## Install

```sh
npm install ecdsa-sig-formatter --save
```

## Usage

This package is an ES module.

```js
import format from 'ecdsa-sig-formatter';

// An ASN.1/DER encoded signature (e.g., from OpenSSL)
const derSignature = 'MEUCIQD0nDQE4uBS6JuklnyACfPQRB/LMEh5Stq6sAfp38k6ewIgHvhX59iuruBiFpVkg3dQKJ3+Wk29lJmXfxp6ciRdj+Q=';

// Convert to JOSE format (concatenated R & S)
const joseSignature = format.derToJose(derSignature, 'ES256');

console.log('JOSE Signature:', joseSignature);
// => JOSE Signature: PNScNATi4FLom6SWfIAJ89BEH8swSHlK2rqwB-nf...

// Convert back to DER format
const derBuffer = format.joseToDer(joseSignature, 'ES256');

console.log('DER Signature:', derBuffer.toString('base64'));
// => DER Signature: MEUCIQD0nDQE4uBS6JuklnyACfPQRB/LMEh5Stq6sAfp38k6ewIgHvhX59iuruBiFpVkg3dQKJ3+Wk29lJmXfxp6ciRdj+Q=
```

## API

### `format.derToJose(signature, alg)`

Converts an ASN.1/DER encoded signature to a JOSE-style (concatenated R & S) signature.

-   **`signature`** `<Buffer> | <string>` The ASN.1/DER encoded signature. If a string is provided, it must be base64 encoded.
-   **`alg`** `<string>` The algorithm. Must be one of `ES256`, `ES384`, or `ES512`.
-   **Returns** `<string>` The JOSE signature, encoded as a base64url string.

### `format.joseToDer(signature, alg)`

Converts a JOSE-style (concatenated R & S) signature to an ASN.1/DER encoded signature.

-   **`signature`** `<Buffer> | <string>` The JOSE signature. If a string is provided, it must be base64url encoded.
-   **`alg`** `<string>` The algorithm. Must be one of `ES256`, `ES384`, or `ES512`.
-   **Returns** `<Buffer>` The ASN.1/DER encoded signature.

## Contributing

1.  **Fork** the repository. Committing directly against this repository is
    highly discouraged.

2.  Make your modifications in a branch, updating and writing new unit tests
    as necessary in the `spec` directory.

3.  Ensure that all tests pass with `npm test`

4.  `rebase` your changes against master. *Do not merge*.

5.  Submit a pull request to this repository. Wait for tests to run and someone
    to chime in.

### Code Style

This repository is configured with [EditorConfig][EditorConfig] and
[ESLint][ESLint] rules.

[EditorConfig]: http://editorconfig.org/
[ESLint]: http://eslint.org