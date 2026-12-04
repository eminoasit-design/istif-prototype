# İstif 0.2

Kişisel içerik arşivi prototipi. Kayıtlar tarayıcının yerel depolama alanında tutulur; uygulama sunucusuna gönderilmez. Orijinal sosyal medya videoları indirilmez.

## ChatGPT ile analiz edilmiş kayıt aktarımı

Bu sürüm, ChatGPT'nin ürettiği yapılandırılmış JSON kaydını **Ayarlar → ChatGPT'den aktar** alanından içe alabilir. Örnek:

```json
{
  "type": "istif-record",
  "record": {
    "title": "İçerik başlığı",
    "url": "https://example.com/content",
    "source": "YouTube",
    "category": "Teknoloji",
    "tags": ["tasarım", "araştırma"],
    "summary": "İçeriğin kısa özeti.",
    "notes": "Önemli noktalar ve kişisel değerlendirme."
  }
}
```

ChatGPT'ye içeriği/bağlantıyı gönderip şu talimat verilebilir: "Bu içeriği İstif için analiz et ve yalnızca geçerli JSON döndür. Şema: type=istif-record; record alanları title, url, source, category, tags (dizi), summary, notes."

JSON çıktısı kopyalanıp İstif'teki aktarım alanına yapıştırılır. Bu, ChatGPT'yi uygulama içinde arka planda çalıştırmaz; kullanıcı kontrollü aktarım köprüsüdür. iOS'ta üçüncü taraf bir PWA'nın başka uygulamadan paylaşılan içeriği her koşulda otomatik alması desteklenmediğinden bu sürüm güvenilir bir manuel aktarım adımı kullanır.

## Veri ve gizlilik

- Kayıtlar cihazdaki tarayıcı depolamasında tutulur.
- ChatGPT'ye gönderilen içerik, ChatGPT'nin kendi hizmeti üzerinden işlenir.
- İstif'e yapıştırılan JSON cihazda kalır.
- Düzenli olarak JSON yedeği alınmalıdır.
- Bu prototipte kullanıcı hesabı, sunucu, otomatik AI API bağlantısı veya cihazlar arası eşitleme yoktur.

## Yayınlama

GitHub Pages, main dalı ve kök klasör üzerinden yayınlanır.
