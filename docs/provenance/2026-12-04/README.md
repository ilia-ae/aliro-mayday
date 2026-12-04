# Aliro source deposit · 4 December 2026

[Русский](README.ru.md)

[deposit.mayday](https://deposit.mayday.software/) recorded [public main commit `7c1a836`](https://github.com/ilia-ae/aliro-mayday/tree/7c1a83604c4a840ab2b3a5470791e858dc040684). The manifest identifies the commit, an index of 2,475 files and the **Mayday / Ilia Arestov** authorship statement for the original changes, website and documentation. The repository credits third-party authors and records their licences.

DigiCert and FreeTSA issued timestamps on **4 December 2026 at 12:04:49 UTC**. Both signatures, the file digest and the original request nonce were verified. Three OpenTimestamps calendars accepted the digest. Their receipts are combined in the `.ots` file. Bitcoin block confirmation for this December snapshot is pending.

## Independent verification

Extract the ZIP and open the directory containing the [manifest](authorship-manifest.json). Compare its SHA-256 with the digest below. Set `CA_BUNDLE` to your system's trusted root certificate bundle for DigiCert. Compare the supplied FreeTSA certificates with the [provider's published certificates](https://www.freetsa.org/).

`69da2fa6828dc31f52ea418a2f3a259daf02b0f39fdb57a99e326c791c9606a9`

```sh
openssl dgst -sha256 authorship-manifest.json
openssl ts -verify -in authorship-manifest.json.tsr.digicert -data authorship-manifest.json -CAfile "$CA_BUNDLE"
openssl ts -verify -in authorship-manifest.json.tsr.freetsa -data authorship-manifest.json -CAfile freetsa-ca.pem -untrusted freetsa-tsa.pem
ots --no-cache info authorship-manifest.json.ots
```

Each OpenSSL timestamp check should return `Verification: OK`. To also check the request nonce, repeat both checks using `-queryfile authorship-manifest.tsq` in place of `-data authorship-manifest.json`. The [verification record](verification.json) lists the evidence file hashes. Use the [source index](https://github.com/ilia-ae/aliro-mayday/blob/7c1a83604c4a840ab2b3a5470791e858dc040684/SOURCE_MANIFEST.json) to compare individual files with their versions in this commit.

Once the calendars publish a Bitcoin attestation, upgrade a copy of the receipt and verify it with a synced Bitcoin Core node.

```sh
cp authorship-manifest.json.ots december-upgrade.ots
ots --no-cache upgrade december-upgrade.ots
ots --no-cache verify -f authorship-manifest.json december-upgrade.ots
```

[October snapshot and Bitcoin confirmation](https://github.com/ilia-ae/aliro-mayday/blob/main/docs/provenance/2026-10-15/README.md)
