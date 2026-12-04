# Депонирование исходников Aliro · 4 декабря 2026

[English](README.md)

Через [deposit.mayday](https://deposit.mayday.software/) зафиксирован [коммит `7c1a836` публичной ветки main](https://github.com/ilia-ae/aliro-mayday/tree/7c1a83604c4a840ab2b3a5470791e858dc040684). Манифест связывает этот коммит с перечнем из 2 475 файлов и заявлением **Mayday / Ilia Arestov** об авторстве собственных изменений, сайта и документации. Права и лицензии сторонних авторов указаны в репозитории.

DigiCert и FreeTSA подписали метки времени **4 декабря 2026 в 12:04:49 UTC**. Обе подписи, отпечаток файла и случайное число исходного запроса проверены. Три календаря OpenTimestamps приняли отпечаток. Их квитанции объединены в файл `.ots`. Подтверждение блока Bitcoin для декабрьского снимка ожидается.

## Как проверить

Распакуйте ZIP и откройте каталог с [манифестом](authorship-manifest.json). Сравните его SHA-256 со значением ниже. Для DigiCert укажите в переменной `CA_BUNDLE` путь к доверенному набору корневых сертификатов вашей системы. Для FreeTSA сверьте вложенные сертификаты с [публикацией службы](https://www.freetsa.org/).

`69da2fa6828dc31f52ea418a2f3a259daf02b0f39fdb57a99e326c791c9606a9`

```sh
openssl dgst -sha256 authorship-manifest.json
openssl ts -verify -in authorship-manifest.json.tsr.digicert -data authorship-manifest.json -CAfile "$CA_BUNDLE"
openssl ts -verify -in authorship-manifest.json.tsr.freetsa -data authorship-manifest.json -CAfile freetsa-ca.pem -untrusted freetsa-tsa.pem
ots --no-cache info authorship-manifest.json.ots
```

Каждая команда OpenSSL для проверки метки должна вернуть `Verification: OK`. Чтобы также проверить случайное число запроса, повторите обе проверки с `-queryfile authorship-manifest.tsq` вместо `-data authorship-manifest.json`. [Протокол проверки](verification.json) содержит контрольные суммы файлов. В [перечне исходников](https://github.com/ilia-ae/aliro-mayday/blob/7c1a83604c4a840ab2b3a5470791e858dc040684/SOURCE_MANIFEST.json) можно сверить отдельный файл с его версией в этом коммите.

Когда календари опубликуют привязку к Bitcoin, обновите копию квитанции и проверьте её с синхронизированным узлом Bitcoin Core.

```sh
cp authorship-manifest.json.ots december-upgrade.ots
ots --no-cache upgrade december-upgrade.ots
ots --no-cache verify -f authorship-manifest.json december-upgrade.ots
```

[Октябрьский снимок и его подтверждение Bitcoin](https://github.com/ilia-ae/aliro-mayday/blob/main/docs/provenance/2026-10-15/README.ru.md)
