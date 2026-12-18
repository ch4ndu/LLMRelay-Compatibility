# Signing and publishing

This is the proposed release format. The first release depends on a compatible
LLMRelay verifier and an approved signing key.

## Where each item belongs

| Item | Location |
| --- | --- |
| Signed catalog | GitHub Release asset named `compatibility.signed.json` |
| Ed25519 signatures | Inside the asset, in `signatures[].sig` |
| Trusted verification keys | Bundled with LLMRelay, with changes authorized by an existing trust root |
| Private signing key | Maintainer’s macOS Keychain |
| Recovery material | Separately protected offline storage |

GitHub hosts public data only. A GitHub login allows someone to upload a file.
The app still needs to verify that a trusted signer approved its contents.

## Format

Use a [DSSE JSON envelope](https://github.com/dsse-lf/dsse/blob/master/envelope.md).
The following example uses placeholders and cannot authorize an update.

```json
{
  "payloadType": "application/vnd.llmrelay.compatibility.v1+json",
  "payload": "<base64 of the complete UTF-8 catalog>",
  "signatures": [
    {
      "keyid": "<signing key identifier>",
      "sig": "<base64 of the Ed25519 signature>"
    }
  ]
}
```

Sign the payload type and exact catalog bytes using the
[DSSE protocol](https://github.com/dsse-lf/dsse/blob/master/protocol.md).
The key identifier is only a lookup hint. Verify against the app’s trusted keys
and consume the exact bytes verified. A key supplied by the download cannot
establish trust.

Include the sequence number, expiry, revocations and compatibility entries in the
signed payload. Each entry selects an existing app profile for a reviewed CLI
version, platform, architecture and feature. Exclude commands, permissions,
credentials, raw test evidence and local paths.

## Release checklist

1. Qualify the proposed changes and review the complete catalog, including any
   withdrawals. Keep the evidence in the maintainer’s environment.
2. Increase the sequence, set the expiry and sign locally. Check the file with
   the receiving app’s verifier. Reject invalid signatures, unexpected formats,
   rollbacks and expired updates. Preserve previously accepted revocations.
3. Create a draft release. Attach only `compatibility.signed.json`, review the
   release notes and publish as the latest stable release.
4. Download the [latest asset](https://github.com/ch4ndu/LLMRelay-Compatibility/releases/latest/download/compatibility.signed.json)
   without credentials. Verify its signature and compare it byte for byte with
   the approved file. Check offline import with the same file.
5. To withdraw an entry, publish a higher sequence with an explicit revocation.
   Deleting a release cannot invalidate a cached copy.
