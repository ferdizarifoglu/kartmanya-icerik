# KartManya içerikleri

KartManya uygulamasının indirdiği bütün içerikler tek depodadır.

| Klasör | Dosya | İçerik |
|---|---|---|
| `oyun/` | `taboo.json` | Taboo kelimeleri ve yasaklı kelimeler |
| `oyun/` | `dogruluk_cesaret.json` | Doğruluk ve cesaret soruları |
| `oyun/` | `bilgi.json` | Bilgi Düellosu soruları |
| `egitim/` | `universiteler.json` | Üniversite listesi; logolar `egitim/logo/` içinde |
| `muzik/` | `muzikler.json` | Video müzikleri; sesler `muzik/ses/`, lisans metinleri `muzik/lisanslar/` içinde |

Dosya ve klasör adlarını değiştirme: uygulama içerikleri bu yollardan indirir.

## Oyun içeriği ekleme

Oyun dosyaları günde en fazla bir kez indirilir. İnternet yoksa uygulamayla gelen içerik kullanılır.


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

Bilgi sorusu (`c`: dört seçenek, `d`: doğru seçeneğin sırası, 0'dan başlar):

```json
{"id": "B001", "k": "BILIM", "s": "Güneş'e en yakın gezegen hangisidir?", "c": ["Venüs", "Dünya", "Mars", "Merkür"], "d": 3}
```

## Üniversite ekleme

1. Logoyu `egitim/logo/` klasörüne küçük harfli, Türkçe karaktersiz bir adla yükle (örnek: `ankara-universitesi.svg`).
2. `egitim/universiteler.json` dosyasına yeni kaydı benzersiz bir `id` ile ekle.

## Müzik ekleme

1. Ses dosyasını `muzik/ses/` altına, lisans metnini `muzik/lisanslar/` altına yükle. Yalnızca kullanım izni olan müzikleri ekle.
2. `muzik/muzikler.json` dosyasına kaydı ekle. `ses` ve `lisansDosyasi` yolları `muzik/` klasörüne göre yazılır.
