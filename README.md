# KartManya oyun içerikleri

KartManya uygulaması bu dosyaları günde en fazla bir kez indirir. İnternet yoksa uygulamayla gelen içerik kullanılır.

| Dosya | İçerik |
|---|---|
| `taboo.json` | Taboo kelimeleri ve yasaklı kelimeler |
| `dogruluk_cesaret.json` | Doğruluk ve cesaret soruları |

## Yeni içerik ekleme

1. Dosyaya yeni satırı **listenin sonuna** ekle.
2. Dosyanın başındaki `surum` sayısını **1 artır**. Sayı artmazsa uygulama yeni içeriği almaz.
3. Kaydet (commit). Uygulamalar yeni içeriği bir iki gün içinde alır.

Taboo kartı (`z`: 1 kolay, 2 orta, 3 zor):

```json
{"k": "Bilgisayar", "y": ["Ekran", "Klavye", "Fare", "Oyun", "İnternet"], "z": 1}
```

Soru (`tur`: DOGRULUK ya da CESARET, `mod`: NORMAL, CILGIN, SEVGILI ya da ITIRAF):

```json
{"id": "NOD051", "tur": "DOGRULUK", "mod": "NORMAL", "metin": "En son ne zaman çok güldün?"}
```

Soruların `id` değeri benzersiz olmalı ve sonradan değiştirilmemeli; çevrim içi oyunda telefonlar soruyu bu kimlikle bulur.
