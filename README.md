# node-jws
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

An implementation of [JSON Web Signatures](http://self-issued.info/docs/draft-ietf-jose-json-web-signature.html).

## Features
- Supports multiple signing algorithms including HMAC, RSA, ECDSA, and more
- Provides both synchronous and streaming APIs for signing and verifying
- Able to handle encrypted private keys

## Usage
### Install
```bash
$ npm install jws
```

### Sign
```js
const signature = jws.sign({
  header: { alg: 'HS256' },
  payload: 'h. jon benjamin',
  secret: 'has a van',
});
```

### Verify
```js
const valid = jws.verify(signature, 'HS256', 'has a van');
```

### Streaming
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

## License
This project is licensed under the [MIT License](LICENSE).
