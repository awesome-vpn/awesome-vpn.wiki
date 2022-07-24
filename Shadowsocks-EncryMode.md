### Shadowsocks EncryMode
| Shadowsocks EncryMode                     | Python                 |    libev    |     Go    |     Qt|
|-----------------------| --------- | ----------- | ----------| ---|
| SSL library (AES, etc) | Y | Y | Y | Y |
| RC4-MD5               | Y | Y | Y | Y |
| Salsa20, Chacha20     | Y | Y | Y | Y|

Deprecated Shadowsocks Ciphers

These legacy ciphers are either slow or not safe. Do not use them:

- rc4
- des-cfb
- table
- salsa20-ctr
