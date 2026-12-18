# Enkidux releases

Signed binary releases of **Enkidux**, the HAProxy-native WAF (https://enkidux.pro).
Source is not published here; this repository exists only to carry release assets.

## Verify before you install

Every asset and `SHA256SUMS` carries a detached [minisign](https://jedisct1.github.io/minisign/) signature.

```bash
minisign -Vm SHA256SUMS -p enkidux-release.pub
sha256sum -c SHA256SUMS
```

Release public key (key id `373A20481342037D`):

```
RWR9A0ITSCA6N733RlTF0ZtCuyID3H24GRIagGtiUeMJqPNUzrQ+BiRO
```

Each signature's trusted comment names the version, commit, file and its sha256, so a valid
signature cannot be moved onto another file. Releases marked *pre-release* are candidates.
