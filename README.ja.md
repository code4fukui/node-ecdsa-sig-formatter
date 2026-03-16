# node-ecdsa-sig-formatter
English README is here: [README.md](README.md)

ECDSA(楕円曲線デジタル署名アルゴリズム)のJOSE形式とASN.1/DER形式の相互変換を行うJavaScriptライブラリです。

## 機能
- ECDSA署名をJOSE形式からASN.1/DER形式に、またはその逆に変換できます。
- ES256、ES384、ES512アルゴリズムをサポートしています。

## 使い方

```js
import formatEcdsa from "ecdsa-sig-formatter";
import { Buffer } from "https://taisukef.github.io/buffer/Buffer.js";

const bits = "256";
const signature = Buffer.from("aCpcy2A2Xgwzf0AniT6vpzgTSSw_qpOIp1XqJoE4rk6UZk1doG61_ff3UxX5UmCv_BWw2xUc6zJlWG4z8jj0qQ", "base64url");
const b = formatEcdsa.derToJose(signature, 'ES' + bits);
console.log(b.toString("base64url"));
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
