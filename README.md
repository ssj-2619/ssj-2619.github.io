# motorpool

Uygulama ve tek yayın dosyası `index.html`. Derleme gerekmez. Proje bakım aşamasında; mevcut tasarım ve tarayıcı kayıt biçimi korunur.

Garaj ve Spins işaretleri tarayıcı depolamasındadır. HTML dosyasının kopyası kullanıcı kayıtlarını içermez. Kayıtları uygulamanın Export backup düğmesiyle yedekleyebilirsin. Başka bir dosya veya site adresine geçmek kayıtları kendiliğinden taşımaz.

## Kayıt ve yedekleme

- Başka bir sekme garajı değiştirirse veya tarayıcı kayıtları okuyamazsa bekleyen sıfırlama iptal edilir. Düzenleme çakışmasında aracı silmeden önce “Save” ile değişikliğini onayla veya “Cancel” ile kayıtlı sürümü koru.
- Birden fazla model yılı bilinen araçlarda yılı önerilerden seçebilirsin. Otomatik yıl tamamlama özel etiketleri korur. Notlara Enter ile satır ekleyebilirsin.
- Spins listesinde boş ad bulunan yedekler garaj değiştirilmeden reddedilir. Güncel listede bulunmayan adlar yedekte korunur ve onay ekranında ayrı sayılır.

## 19 Aralık 2026 veri güncellemesi (v1.17_2)

- Nova taramasında 673 aracın mastery ağacı doğrulandı. Yeni 8 araçta takip edilen ödül bulunmadı. Spins & Unlocks listesi 170 araçta kaldı ve 8 eski ad eşleşmesi korundu.
- Çevrimdışı testler [Forza Wiki araç listesinin](https://forza.fandom.com/wiki/Forza_Horizon_6/Cars?oldid=179047) 680 araçlık kopyasını kullanıyor. Mazda TRMNL Racing RX-7 ve Toyota 4Runner TRD Pro ile birlikte 29 model, liste eksik yüklense bile otomatik yıl eklemeye karşı korunuyor.
- [Resmî yarış listesindeki](https://forza.net/fh6playlists) Kinkaku-ji Trail ve Legend Island Trail adları kullanılıyor. Ortalamaya giren 20 parkurun zemin oranları değişmedi.

## 13 Aralık 2026 bakım notu (v1.17_1)

- Yedek yüklerken mevcut garajı değiştirmeden önce araç sayılarını kontrol edip işlemi iptal edebilirsin. Garajı onayladıktan sonra Spins & Unlocks için ayrı seçim yapılır. “Keep mine” mevcut işaretleri korur. “Clear garage” yalnızca garajı sıfırlar.
- Biçim alanı bulunmayan eski sürüm 1 yedekleri desteklenir. Geçersiz biçim etiketi olan dosyalar reddedilir. Depolamadaki boş adlı araçlar kurtarma uyarısıyla yedek dışında bırakılır. Spins ilk okumada hata alırsa okuma yeniden mümkün olduğunda kayıtlı işaretler ve bekleyen seçimler birleştirilir.
- Spins araması eski adları, perk adlarını ve açılan araçları da bulur. Tek başına `CR` kredi ödüllerini, `CAR` araç açma ödüllerini filtreler. “Check all” ekrandaki açık grupların sonuçlarına uygulanır.
- Açık Coverage ayrıntıları diğer sekmedeki garaj değişikliklerini izler. Araç önerilerinde aynı model yılının iki kez görünmesi düzeltildi.

## Bakım dosyaları

- `data/wheelspin/`: doğrulanmış kaynak paketi ve uygulama listesi.
- `scripts/`: kaynak toplama ve doğrulama araçları.
- `tests/`: regresyonlar, erişilebilirlik, görsel kontrol ve performans araçları. `fixtures/` çevrimdışı test girdilerini içerir.

## Kontroller

Node.js 22 veya üzeri ve Playwright gerekir (`npm install`). Windows'ta kurulu Edge kullanılır. Diğer ortamlarda Playwright Chromium kurulmalı veya `BROWSER_EXE` tanımlanmalı. Farklı Playwright kurulumu için `PLAYWRIGHT_PACKAGE_PATH` kullanılabilir.

```powershell
npm test
npm run data:check
npm run visuals
npm run benchmark
npm run benchmark:storage
npm run benchmark:animations
```

Testler izole profiller ve örnek kayıtlar kullanır. Çıktılar varsayılan olarak sistemin geçici klasöründeki `motorpool-reports/` dizinine yazılır. Kalıcı çıktı için `MOTORPOOL_REPORT_DIR` değerini proje dışındaki bir klasöre ayarla. Araçların kaynak dosyadan sonraki çıktı argümanı bu ayarı geçersiz kılar.

Performans ölçümleri masaüstüne aittir. Kilitli kayıt ölçümü, kuyruk ve sekmeler arası kilit dahil tamamlanan kullanıcı işlemini kapsar.

## Wheelspin verisi

Liste Wheelspin, araç açma ve tek seferlik 150.000 veya 250.000 CR perklerini içerir. Kaynak verisi yenileme sırasında alınır. [Nova's Autoshow](https://forza.nerdyderg.com/)

Kaynak yenilemek için:

```powershell
node scripts/capture-nova-data.cjs
node scripts/build-wheelspin-data.cjs
```

İlk komut yalnız tamamlanan taramayı kaydeder. Hedef klasörde paket dışı dosya, alt klasör veya bağlantı varsa yenileme durur. `--dry-run` canlı tarama yapar ve dosya yazmadan yeni araçları, değişen ödül kategorilerini ve perk adlarını gösterir.

İkinci komut araç adı, ödül kategorileri ve aranabilir perk adlarını içeren `SPIN_UNLOCK_CARS` bloğunu terminale yazar. `index.html` içindeki aynı bloğu bu çıktıyla değiştirip `npm run data:check` ve `npm test` çalıştır.

Eski araç adları alias eşleşmeleriyle korunur; liste yenilenirken collected işaretleri tekrar oluşturulmaz.

10 Kasım 2026 taramasında 660 mastery ağacı ve 175 perk tanımı doğrulandı. Taramanın başındaki ve sonundaki dizinler eşleşti. Yeni Ford Mustang GTD ve Citroën Ami’nin listeye giren bir perki yok. CR ödülleri ana listeye 21 araç ekledi ve toplamı 169’a çıkardı. 31 araçta 150.000 CR, 24 araçta 250.000 CR var. Sekiz alias korundu.

22 Kasım 2026 taramasında 665 mastery ağacı ve 175 perk tanımı doğrulandı. 1983 Nissan 240RS normal Wheelspin perkiyle listeye eklendi. Liste 170 araca çıktı ve 8 alias korundu.

## 20 Ekim 2026 bakım notu (v1.16_25)

Araç önerisi seçimi, sekmeler arası klavye odağı, yedek yükleme penceresi ve dar ekran yerleşimi düzeltildi. Klasör 71 dosyadan 30 dosyaya indirildi. O tarihte 119 kontrolün tamamı geçti. [Test, ekran görüntüsü ve performans kayıtları](C:/Users/knoxv/.codex/visualizations/2026/10/20/01a1571d-cf74-7511-bd85-1bc0f95e0b9c/maintenance-cycle-20261020/final/summary.json)
