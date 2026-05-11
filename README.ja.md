# ecdsa-sig-formatter

[
![Build Status](https://travis-ci.org/Brightspace/node-ecdsa-sig-formatter.svg?branch=master)
](https://travis-ci.org/Brightspace/node-ecdsa-sig-formatter) [
![Coverage Status](https://coveralls.io/repos/Brightspace/node-ecdsa-sig-formatter/badge.svg)
](https://coveralls.io/r/Brightspace/node-ecdsa-sig-formatter)

ECDSA署名をASN.1/DER形式とJOSE形式（RとSの連結）の間で変換するための、小規模なNode.jsモジュールです。

これは、異なる暗号化ライブラリを扱う際に便利です。たとえば、Node.jsのネイティブな`crypto`モジュールやOpenSSLはDERエンコードされた署名を生成しますが、Web Crypto APIや多くのJWTライブラリ（JWS）はRとSの連結形式を使用します。

## インストール

```sh
npm install ecdsa-sig-formatter --save
```

## 使い方

このパッケージはESモジュールです。

```js
import format from 'ecdsa-sig-formatter';

// ASN.1/DERエンコードされた署名（例: OpenSSLから）
const derSignature = 'MEUCIQD0nDQE4uBS6JuklnyACfPQRB/LMEh5Stq6sAfp38k6ewIgHvhX59iuruBiFpVkg3dQKJ3+Wk29lJmXfxp6ciRdj+Q=';

// JOSE形式（RとSの連結）に変換
const joseSignature = format.derToJose(derSignature, 'ES256');

console.log('JOSE Signature:', joseSignature);
// => JOSE Signature: PNScNATi4FLom6SWfIAJ89BEH8swSHlK2rqwB-nf...

// DER形式に戻す
const derBuffer = format.joseToDer(joseSignature, 'ES256');

console.log('DER Signature:', derBuffer.toString('base64'));
// => DER Signature: MEUCIQD0nDQE4uBS6JuklnyACfPQRB/LMEh5Stq6sAfp38k6ewIgHvhX59iuruBiFpVkg3dQKJ3+Wk29lJmXfxp6ciRdj+Q=
```

## API

### `format.derToJose(signature, alg)`

ASN.1/DERエンコードされた署名をJOSEスタイル（RとSの連結）の署名に変換します。

-   **`signature`** `<Buffer> | <string>` ASN.1/DERエンコードされた署名。文字列を指定する場合は、base64エンコードされている必要があります。
-   **`alg`** `<string>` アルゴリズム。`ES256`、`ES384`、`ES512`のいずれかである必要があります。
-   **戻り値** `<string>` base64url文字列としてエンコードされたJOSE署名。

### `format.joseToDer(signature, alg)`

JOSEスタイル（RとSの連結）の署名をASN.1/DERエンコードされた署名に変換します。

-   **`signature`** `<Buffer> | <string>` JOSE署名。文字列を指定する場合は、base64urlエンコードされている必要があります。
-   **`alg`** `<string>` アルゴリズム。`ES256`、`ES384`、`ES512`のいずれかである必要があります。
-   **戻り値** `<Buffer>` ASN.1/DERエンコードされた署名。

## 貢献

1.  リポジトリを**フォーク**します。このリポジトリに直接コミットすることは強く非推奨です。

2.  ブランチ上で変更を行い、必要に応じて`spec`ディレクトリ内のユニットテストを更新または新規作成します。

3.  `npm test`を実行し、すべてのテストに合格することを確認します。

4.  変更をmasterに対して`rebase`します。*マージはしないでください*。

5.  このリポジトリにプルリクエストを送信します。テストが実行され、誰かがコメントするのを待ちます。

### コードスタイル

このリポジトリは、[EditorConfig][EditorConfig]および[ESLint][ESLint]のルールで構成されています。

[EditorConfig]: http://editorconfig.org/
[ESLint]: http://eslint.org
