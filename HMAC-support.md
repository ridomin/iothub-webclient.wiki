# Sign with HMAC

The official IoTHub client SDK for node uses the `nodejs` crypto package.
This library uses the native HMAC support in modern browsers

```js
const cryptoKey = await window.crypto.subtle.importKey(
    'raw', keyBytes, { name: 'HMAC', hash: 'SHA-256' },
    true, ['sign']

window.crypto.subtle.sign('HMAC', cryptoKey, msgBytes)

```