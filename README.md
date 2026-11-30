# Chest GUI Datapack Üreticisi

Minecraft Java Edition için tarayıcıda çalışan, tek dosyalık datapack üreticisi. Sandık, minecart, boat, barrel vb. konteynerler üzerinden özel menüler oluşturmanı sağlar. Hiçbir sunucu, veritabanı veya indirme gerekmez. Tüm üretim tarayıcıda gerçekleşir.

---

## Özellikler

- **Çoklu sayfa** desteği
- **15 widget türü**:
  - `button`, `label`, `separator`
  - `toggle`, `cycle`, `radio`, `tab`
  - `counter`, `progress`, `indicator`
  - `nav`, `confirm`, `close`
  - `random`, `link`
- **Koşullar (condition)**: skor, eşya sayısı, tag, gamemode, advancement, dimension, weather + `all` / `any` / `not`
- **Maliyet (cost)** ve **cooldown** sistemi
- **Canlı metin**: `{score:...}`, `{player}`, `{page}`, `{pages}` vb. placeholder’lar
- **Konteyner türleri**:
  - Entity: `chest_minecart`, `hopper_minecart`, çeşitli `*_chest_boat`
  - Block: `chest`, `large_chest`, `barrel`, `hopper`, `shulker_box`
- **Tıklama algılama**: `shift`, `left`, `drop` (UUID güvenli)
- Entity takip (`follow`) veya sabit mesafe kapatma
- Otomatik filler, layout, item modifier ve weather predicate üretimi
- `/trigger` ile açma / kapama / son menüyü yeniden açma
- Proje JSON dışa/içe aktarma
- Anında ZIP indirme

---

## Nasıl Kullanılır

1. HTML dosyasını tarayıcıda aç.
2. Sol taraftan menü ayarlarını yap (namespace, menü ID, konteyner türü, timer vb.).
3. Sayfa sekmelerinden sayfa ekle / sil.
4. Izgarada slot seç → sağ panelden widget türünü ve özelliklerini ayarla.
5. “Üretilen dosyalar” bölümünden istediğin `.mcfunction` / `.json` dosyasını kopyala veya **Zip indir**.
6. Zip’i Minecraft dünyandaki `datapacks/` klasörüne koy, oyunda `/reload` çalıştır.

### Açma komutları

```mcfunction
/function <namespace>:menu/<menu_id>/open

```

veya

```mcfunction
/trigger cg.<namespace>.<menu_id>.open

```

Kapatmak için:

```mcfunction
/trigger cg.<namespace>.<menu_id>.close

```

Son açılan menüyü tekrar açmak:

```mcfunction
/trigger cg.<namespace>.<menu_id>.last

```

---

## Widget Türleri (Kısa)

| Tür | Açıklama |
| --- | --- |
| `button` | Standart tıklanabilir buton |
| `label` | Sadece görsel, tıklanmaz |
| `separator` | Dolgu / ayırıcı |
| `toggle` | Açık/kapalı durum (skor ile) |
| `cycle` | Birden fazla seçenek arasında dönme |
| `radio` | Grup içinde tek seçim |
| `tab` | Sayfa değiştiren sekme |
| `counter` | Skoru artır/azalt |
| `progress` | Çubuk göstergesi |
| `indicator` | Skora göre farklı görünüm |
| `nav` | Belirli sayfaya git |
| `confirm` | Onay sayfasına yönlendir |
| `close` | Menüyü kapat |
| `random` | Ağırlıklı rastgele ödül |
| `link` | URL açan tıklanabilir metin |

---

## Teknik Notlar

* Üretilen pack formatı: **122** (Minecraft 1.21.5+ uyumlu)
* Tüm skorboard objective’leri `cg.` prefix’i ile başlar
* Custom data anahtarı: `cg`
* PID sistemi (`cg.pid`) sayesinde aynı menüyü birden fazla oyuncu aynı anda açabilir
* Block konteynerler paylaşımlıdır (kiosk tarzı)
* Entity konteynerler oyuncuya bağlanır ve takip edilebilir
* Drop detection UUID eşleştirmesi kullanır (yanlış oyuncuya işlem gitmez)

---

## Proje JSON

“Dışa aktar” butonu mevcut tüm sayfa + widget + ayarları JSON olarak verir. Başka bir oturumda “İçe aktar” ile devam edebilirsin.

---

## Sınırlamalar

* Üretilen komutlar Minecraft’ta test edilmeden yazılmıştır. Mutlaka kendi dünyanda dene.
* `pack_format` sabit 122’dir. Daha eski sürümler için manuel değişiklik gerekir.
* Çok karmaşık condition ağaçları komut limitine takılabilir.
* Resource pack / custom model data desteği sadece `custom_model_data` alanı üzerinden yapılır.

---

## Lisans

Bu araç tarayıcıda çalışan bağımsız bir üreticidir. Ürettiğin datapack’ler tamamen sana aittir.
