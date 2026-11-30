# CS Host Bridge Lite — Nuvio

Bu depo, Nuvio'nun **yerel JavaScript sağlayıcı** biçiminde hazırlanmış küçük ve statik bir eklenti listesidir. Stremio manifest'i değildir ve Lanettirr'in yerel Node.js backend'ini çalıştırmaz.

## İçerik ve çalışma şekli

`manifest.json` dört Türkçe sağlayıcıyı listeler: HDFilmCehennemi, DiziPal, Dizilla ve FilmModu. Manifest, sağlayıcı JavaScript dosyalarını doğrudan [CSNuvio deposundan](https://github.com/csprofesor/csnuvio) alır; dosyalar bu depoda kopyalanmaz. Nuvio sağlayıcı kodunu cihazda çalıştırır ve ilgili dış sitelere doğrudan istek yapar.

Bu nedenle Ubuntu sunucusu, `cs-host-deps.zip`, localhost, proxy veya transcode bileşenleri bu sınırlı sürümde kullanılmaz. Lanettirr'in 46 dil/hub sistemi, kaynak birleştirme ve sunucu tarafındaki akış doğrulaması da bu paketin kapsamı dışındadır. Sağlayıcıların çalışması upstream koduna ve hedef sitelerin erişilebilirliğine bağlıdır; bu siteler değiştikçe sonuçlar değişebilir.

## Nuvio'ya ekleme

GitHub'a yayınlandıktan sonra Nuvio'da **Settings → Media → Content & Discovery → Plugins** bölümüne şu manifest URL'si eklenir:

```text
https://raw.githubusercontent.com/requmen/cs-host-bridge/main/manifest.json
```

Yayın öncesi taslak; kullanıcı incelemesi olmadan GitHub deposuna gönderilmez.
