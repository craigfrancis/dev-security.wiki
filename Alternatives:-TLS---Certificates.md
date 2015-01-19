- Show initial packet size, to help reduce round trips (ideally less than 10KB on a server with an IW10).
- List paths, fingerprints, etc.
- Identifies weak signatures (SHA1).
- Identifies missing intermediate certificates (requiring browser to download separately).
- Identifies extra root certificate (adding to overall packet size).
- Help debug connection errors (e.g. accidentally using the intermediate cert for the main cert).

[View demo](https://craigfrancis.github.io/dev-security/#tls-certs)

---

## Firefox

[![Firefox Network Tab](https://raw.githubusercontent.com/craigfrancis/dev-security/master/resources/Alternatives/Firefox/security-panel.png)](https://raw.githubusercontent.com/craigfrancis/dev-security/master/resources/Alternatives/Firefox/security-panel.png)

Could include these features, but could also include too much information.