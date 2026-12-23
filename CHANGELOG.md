## 0.1.4

- The plugin's Android package, method channel and iOS keychain names are now
  under `com.firesatlab.auroprint`. An iOS app upgrading from an earlier
  version generates a new signing key on first use, so its public key changes
  once.
- iOS: the public key is now PEM-encoded as a standard SubjectPublicKeyInfo
  structure, so it parses with common X.509 libraries. Earlier versions put the
  raw X9.63 point under the `PUBLIC KEY` header, which verifiers rejected.
  A server that stored the earlier key string will see a different one.
- iOS: the minimum deployment target is now 13.0 (CryptoKit is required).
- iOS: `requestIntegrityToken` throws a `PlatformException` with code
  `UNSUPPORTED` instead of a missing-plugin error. Play Integrity is
  Android-only.

## 0.1.3

- Android: the device ID no longer changes on screen rotation, multi-window,
  display-size changes or bootloader updates. Display metrics and
  `Build.BOOTLOADER` are no longer part of it.
- Android: the device ID is cached after it is first computed.
- Android: reading the Widevine ID is retried on transient failures, and
  `generateAuroprint` fails instead of returning an ID built from fewer inputs.

## 0.1.2

- Android: fixed a crash when the Flutter engine detached while a key or
  Play Integrity operation was still running.

## 0.1.1

- `generateAuroprint` runs off the main thread on Android and iOS.
- Android: key generation falls back to the TEE when StrongBox is unavailable.

## 0.1.0

- Initial release: hardware-backed signed device fingerprint for Android and
  iOS, Android key attestation chain, and Play Integrity token requests.
