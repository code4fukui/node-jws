# node-jws
English README is here: [README.md](README.md)

Node.jsで実装されたJSON Web Signatures (JWS)ライブラリです。

## 機能
- HMACアルゴリズム (HS256, HS384, HS512)
- RSASSAアルゴリズム (RS256, RS384, RS512) 
- RSASSA-PSSアルゴリズム (PS256, PS384, PS512)
- ECDSAアルゴリズム (ES256, ES384, ES512)
- 同期・非同期APIの提供
- ストリーミングAPI

## 必要環境
- Node.js 0.10以上

## 使い方
### インストール
```
$ npm install jws
```

### 署名
```javascript
const signature = jws.sign({
  header: { alg: 'HS256' },
  payload: 'h. jon benjamin',
  secret: 'has a van',
});
```

### 検証
```javascript
const isValid = jws.verify(signature, 'HS256', 'has a van');
```

### ストリーミング署名
```javascript
const signer = jws.createSign({
  header: { alg: 'RS256' },
  privateKey: privateKeyStream,
  payload: payloadStream,
});
signer.on('done', (signature) => {
  // ...
});
```

### ストリーミング検証
```javascript
const verifier = jws.createVerify({
  algorithm: 'RS256',
  signature: sigStream,
  publicKey: pubKeyStream,
});
verifier.on('done', (valid, obj) => {
  // ...  
});
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
