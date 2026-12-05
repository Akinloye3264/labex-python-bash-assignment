# Encoding vs. Encryption

This lab demonstrated reversible text representations. Base64, URL encoding, and hexadecimal can all be decoded without a secret key. Encryption uses a key to protect confidentiality.

| Step | Observed result |
| --- | --- |
| [Base64](01-base64.png) | Encoded a sample file and decoded it back to the original text. |
| [URL encoding](02-url-encoding.png) | Used Python's `urllib.parse.quote()` and `unquote()` to encode and recover a sample URL string. |
| [Hexadecimal](03-hexadecimal.png) | Used `xxd` to represent sample text as hex and reverse the conversion. |
| [Mystery string](04-decode-mystery-string.png) | Decoded the supplied Base64 sample and passed the LabEx check. |
| [Lab completion](05-lab-completion.png) | LabEx displayed its completion confirmation. |
