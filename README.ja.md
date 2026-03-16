# ecdsa-sig-formatter

English README is here: [README.md](README.md)

The Japanese README is here: [README.ja.md](README.ja.md)

[![Build Status](https://travis-ci.org/Brightspace/node-ecdsa-sig-formatter.svg?branch=master)](https://travis-ci.org/Brightspace/node-ecdsa-sig-formatter) [![Coverage Status](https://coveralls.io/repos/Brightspace/node-ecdsa-sig-formatter/badge.svg)](https://coveralls.io/r/Brightspace/node-ecdsa-sig-formatter)

ECDSAシグネチャのJOSEとASN.1/DERエンコーディング間を変換します。

## インストール
```sh
npm install ecdsa-sig-formatter --save
```

## 使用方法
```js
var format = require('ecdsa-sig-formatter');

var derSignature = '..'; // ASN.1/DERエンコードされたecdsa署名

var joseSignature = format.derToJose(derSignature);

```

### API

---

#### `.derToJose(Buffer|String signature, String alg)` -> `String`

ASN.1/DERエンコードされた署名をJOSE形式の連結署名に変換します。
_base64 url_エンコードされた`String`を返します。

* _signature_が`String`の場合、_base64_エンコードされている必要があります
* _alg_は_ES256_、_ES384_、_ES512_のいずれかでなければなりません

---

#### `.joseToDer(Buffer|String signature, String alg)` -> `Buffer`

JOSE形式の連結署名をASN.1/DERエンコードされた署名に変換します。
`Buffer`を返します。

* _signature_が`String`の場合、_base64 url_エンコードされている必要があります
* _alg_は_ES256_、_ES384_、_ES512_のいずれかでなければなりません

## 貢献

1. このリポジトリを**フォーク**してください。このリポジトリに直接コミットすることは強くお勧めできません。

2. `spec`ディレクトリ内で必要に応じて新しいユニットテストを書きながら、ブランチ上で変更を行ってください。

3. `npm test`を実行して、すべてのテストが合格することを確認してください。

4. master ブランチに対して**rebase**してください。*マージはしないでください*。

5. このリポジトリにプルリクエストを送信してください。テストの実行を待ち、レビューをお待ちください。

### コードスタイル

このリポジトリは[EditorConfig][EditorConfig]と[ESLint][ESLint]のルールに従って設定されています。

[EditorConfig]: http://editorconfig.org/
[ESLint]: http://eslint.org

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
