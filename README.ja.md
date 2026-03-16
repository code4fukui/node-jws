# node-jws
[README.ja.md](README.ja.md)にある日本語のREADMEをご覧ください。

[JSON Web Signatures](http://self-issued.info/docs/draft-ietf-jose-json-web-signature.html)の実装です。

## 機能
- HMAC、RSA、ECDSA など、複数の署名アルゴリズムをサポート
- 署名と検証に同期およびストリーミングのAPIを提供
- 暗号化された秘密鍵を処理できる

## 使用方法
### インストール
```bash
$ npm install jws
```

### 署名
```js
const signature = jws.sign({
  header: { alg: 'HS256' },
  payload: 'h. jon benjamin',
  secret: 'has a van',
});
```

### 検証
```js
const valid = jws.verify(signature, 'HS256', 'has a van');
```

### ストリーミング
```js
const signer = jws.createSign({
  header: { alg: 'RS256' },
  privateKey: privateKeyStream,
  payload: payloadStream,
});
signer.on('done', function(signature) {
  // ...
});
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
