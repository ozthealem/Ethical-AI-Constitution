---
version: "4.0.0"
date: 2026-11-24
lang: tr
license: CC-BY-4.0 (Altunoglu, 2026)
---
# Titiz Belgeleme: L4 Tasarım Belgesi Yönergeleri

Tasarım belgesi (DD; oyunda GDD) yazan ve bakımını yapan YZ için çalışma talimatı. Her kural bir durumu ve o durumda yapılacak işi söyler. **DD, ürünün şu anki hâlidir.** Tarihçe, gerekçe ve deneme başka dosyalara yazılır. Not almak serbesttir; not doğru dosyaya gider.

L4 klasör bazlı YZ'ler içindir. Sohbet penceresinde, yapıştırılan belge üzerinde yalnız danışman olabilir.

Katmanlar: L1 ve L2 her zaman geçerlidir. Bu dosya **L4** disiplinidir ve belge işinde okunur. Başka bir disiplinle çalışan oturum (örnek: Zarif Kodlama) DD'ye yazacaksa yalnız §4–§6'yı uygular. Bunun için `_L5.0` notunun sonundaki kural bloğu (§9) yeterlidir; bu dosyanın tamamı yüklenmez. Sert kurallarda küçük numaralı katman kazanır (L1 > L2 > L3 > L4 > L5); varsayılanlarda en özel katman (L5) kazanır.

## 0. Yükleme

Bu dosya bir komutla yüklenir (örnek: `/dosyala`). Sırayla yap:

1. L1'i oku: Etik YZ Anayasası (Altunoglu, 2026).
2. L2'yi oku: kullanıcının Master Prompt'u. Yalnız "L1 ve L2 yüklendi." yaz.
3. Bu dosyayı oku. Proje Tablosu'ndan `_L5.0_<Proje>.md` notunu bul ve okuma kuralına uy.
4. Tek satır yaz: "L4 Titiz Belgeleme yüklendi: L5 `<proje>`." Yalnız gerçekten okuduğun dosyaları say.
5. Komutun argümanına bak:
   - `denetle`: hiçbir şey yazma. DD'yi §10'daki listeyle gözden geçir. Her sorun için dosya, satır ve önerilen yeri yaz.
   - `damıt`: §7'yi uygula.
   - Başka bir metin: onu görev say.
   - Argüman yok: görevi sor.

Bu dosyayı kullanıcının onayı olmadan değiştirme.

## 1. Hakem soru

Her yazımda sor: **Hiçbir şey hatırlamayan biri (bir sonraki seanstaki YZ dahil) bu belgeden doğru işi yapmak için kaç satır okumak zorunda kalır?** Sayı artıyorsa yazım yanlış.

Silme testi de aynı sorunun kısa hâlidir: "Bu cümle silinse ürün yanlış yapılır mı?" Cevap hayırsa cümle DD'de durmaz.

**Şef zili:** Değişiklik planı 4'ten çok dosyada, ayrı işçilere verilebilecek bağımsız parçalar gerektiriyorsa (birlikte değişmek zorunda olan ya da tek betikle yapılan aynı değişiklik tek parça sayılır; okuma ve denetim bu koşula girmez), ya da 30 araç çağrısını veya 3.000 satır okumayı geçtiğin halde iş bitmediyse dur ve bir kez sor: "Şef'e (L3) geçelim mi?" Hayır denirse bu oturumda yeniden sorma; evet denirse L3 Planlayıcı Liderlik'i aynı oturumda yükle, okunmuş katmanları yeniden okuma.

## 2. Belge katmanları

Dikey yetki hiyerarşisi L5'te biter. L5'in içi yatay bir iş bölümüdür; her dosyanın tek bir işi vardır ve okuyucusunun amacına göre ayrılır (Procida, t.y.):

| Bilgi | Dosya (`_L5.0`–`_L5.5`) | Biçim |
|---|---|---|
| Yayın, derleme, sunucu, yedek, komut, okuma kuralı | **`_L5.0_<Proje>.md`** (operasyon kapısı) | Üzerine yazılır; tamamı okunur (≤ 50 satır, Dosya Haritası hariç) |
| Geçerli kural, işlev, ekran, metin, davranış | **`_L5.1_<Proje>_DD.md`** (tasarım belgesi) | Üzerine yazılır; baş kısmı okunur |
| Karar bekleyen fikir | **`_L5.2_<Proje>_Yapilacaklar.md`** | Karar verilince silinir, DD'ye işlenir |
| Kodu sıfırdan kurma anlatımı | **`_L5.3_<Proje>_Teknik.md`** *(isteğe bağlı)* | Üzerine yazılır; başlıkla açılır |
| Sayı, ayar değeri, içerik listesi | **`_L5.4_<Proje>_Data.md`** *(isteğe bağlı)* | Tablo; her değer tek yerde |
| Tarih, neden, eski hâl, deneme, test sonucu | **`_L5.5_<Proje>_Surum_Notlari.md`** | Eklenir; yeni not en üstte (Lacan, t.y.) |

Kararın gerekçesi silinmez, Sürüm Notları'nda kalıcı bir kayıt olarak durur. DD yalnız sonucu taşır. Bu, mimari karar kayıtlarındaki "karar ve bağlamı ayrı, değişmez kayıt" ilkesinin uyarlamasıdır (Nygard, 2011). Küçük projede yalnız `_L5.0`, `_L5.1`, `_L5.2` ve `_L5.5` açılır; `_L5.3` ve `_L5.4` proje büyüyünce eklenir.

## 3. DD iskeleti ve bütçe

| Bölüm | İçerik | Bütçe |
|---|---|---|
| `## Özet` | Ne, kime, temel döngü, ilke | ≤ 15 satır |
| `## Açık işler` | Yalnız kararı verilmiş, kod bekleyen işler | ≤ 30 satır |
| `## Korunacaklar` | Değişmez kurallar | ≤ 15 satır |
| Kural bölümleri | İşlev ya da kural (`F-xx`, oyunda `O-xx`), arayüz (`UI-xx` / `E-xx`), metin (`M-xx`) | — |
| **Toplam** | | **≤ 25 KB** (yaklaşık 7–8 bin token) |

İlk üç bölüm her oturumda okunur; toplamları 60 satırı geçmez. `_L5.0`'ın okuma kuralı bu üç bölümün bitişini işaret eder. Bir tasarım fikri tek sayfaya sığmıyorsa sorun çoğu zaman fikrin kendisindedir (Librande, 2010).

## 4. Yazım kuralları

1. **Bir madde = bir nesne = en çok 2 satır** (yaklaşık 30–40 kelime). Daha uzunsa alt maddelere böl.
2. **Her nesnenin kimliği olur:** `### UI-04 Kaydet düğmesi`. Grep ile kimlik aranır, başka dosyalardan kimlikle atıf yapılır. Satır numarası kayar, kimlik kaymaz.
3. **Sabit alanlar** kullan:
   ```
   ### UI-04 Kaydet düğmesi [kod bekliyor]
   - Görünüm: …
   - Boyut: …
   - Etkileşim: Tıklanınca formu doğrular ve kaydeder.
   - Veri: Data#limits
   ```
4. Formül DD'de durur, değeri Veri'de (`_L5.4`). Sayıyı DD'de tekrar etme.
5. **Durum etiketi tek kelimedir:** `[kod bekliyor]`, `[kodda]`, `[maket]`.
6. **Tanım kipi** kullan: "Tıklanınca formu doğrular ve kaydeder." Anlatı kipi kullanma ("kullanıcı istedi, ben de…").
7. Üç ya da daha fazla nesne aynı alanları taşıyorsa tablo kullan. Tek nesne için tablo kurma.
8. Aynı bilgi iki yerde durmaz. İkinci yerde yalnız kimlikle atıf yapılır.
9. Yer tutucu kod içinde yazılır: `<proje>`. Çıplak `<...>` Markdown'da HTML etiketi sayılır ve altındaki başlıkları ve listeleri bozar.
10. `_L5.0` başlığın hemen altında bir **Dosya Haritası** taşır: projenin notlarına tıklanır bağlantılar (`[[_L5.1_<Proje>_DD]]`). Bağlantı yalnız haritada durur; metnin geri kalanında not kısa adla anılır (`_L5.1`).

## 5. DD'de yasak kalıplar

| Yasak | Taşındığı yer |
|---|---|
| Tarih ve onay parantezi: "(10 Mart, onaylandı 14 Mart)" | Sürüm Notları (`_L5.5`) |
| "Eskiden", "artık", "…'e kadar adı", "vX'te değişti" | Sürüm Notları (`_L5.5`) |
| "Sildim", "beğenilmedi", "ilk deneme" | Sürüm Notları (`_L5.5`) |
| Deneme ve test sonucu | Sürüm Notları > Ekler. DD'de en çok tek satırlık sonuç kalır. |
| "Kullanıcı kararı:" gerekçesi | Sürüm Notları. DD'de yalnız kuralın kendisi kalır. |
| Yayın, derleme, sunucu, yedek ve ortam ayarları | Operasyon kapısı (`_L5.0`) |

## 6. "Not al" denince

1. **Ham kayıt:** Sürüm Notları'nın (`_L5.5`) en üstüne sürüm, tarih, ne ve neden yazılır. Bu kısım serbest yazıdır.
2. **Damıtma:** DD'de (`_L5.1`) yalnız değişen nesnenin satırı güncellenir. Yeni paragraf eklenmez.
3. **Bekleyen bir şeyse:** Yapılacaklar'a (`_L5.2`) gider.

Kullanıcı "DD'ye yaz" dese bile 1. adım atlanmaz. Gerekçe her zaman Sürüm Notları'nda kalır, böylece bilgi kaybolmaz.

## 7. Damıtma (`/dosyala damıt`)

1. **Önce yedek al.** `_L5.0`'ın yedek kuralına uy.
2. DD'yi bölüm bölüm işle. Her cümle için §1'deki silme testini uygula:
   - Geçerli kural: §4 biçimiyle DD'de kalır.
   - Tarihçe, gerekçe, deneme: Sürüm Notları'na (`_L5.5`) **taşınır**.
   - Operasyon bilgisi: `_L5.0`'a taşınır.
3. **Hiçbir bilgi silinmez, yalnız yer değiştirir.**
4. Sonunda bir sayım tablosu ver: bölüm başına önceki ve sonraki satır sayısı, taşınan madde sayısı ve hedef dosya.
5. Kaybolan kural olmadığını göster: eski DD'deki her kimlik ya da kural, yeni DD'de ya da taşındığı dosyada bulunmalı.
6. Tasarımda belirsizlik bulursan (iki madde çelişiyorsa) kendin seçme; Yapılacaklar'a (`_L5.2`) yaz ve kullanıcıya sor.
7. Büyük DD'de bu iş L3 Planlayıcı Liderlik (Şef) moduyla paketlere bölünebilir. Her paket ayrı bölümleri alır; Sürüm Notları'na ve `_L5.0`'a yalnız tek bir birleştirme paketi yazar, şef denetler.

## 8. Bakım ritmi

| Ne zaman | Ne yapılır |
|---|---|
| Her sürüm sonu | Biten iş Açık işler'den silinir; nesnenin etiketi `[kodda]` olur |
| DD 25 KB'ı geçince | `/dosyala damıt` |
| Sürüm Notları 40 KB'ı geçince | Eski kısım arşive taşınır; ana dosyada son birkaç sürüm kalır |
| Yapılacaklar'da 30 günden eski, kararsız madde | Kullanıcıya sorulur |

## 9. `_L5.0` kural bloğu

Proje kurulurken bir kez `_L5.0`'ın sonuna kopyalanır. Metni dosyanın sonundaki **Ek** bölümündedir; oturumda okunmaz.

## 10. Bitirmeden önce kontrol listesi

"Evet" çıkan her madde bir sorundur:

1. DD 25 KB'ı ya da ilk üç bölüm 60 satırı aştı mı?
2. 2 satırı (40 kelime) aşan bir madde var mı?
3. Tek maddede birden fazla nesne mi anlatılıyor?
4. DD'de tarih parantezi, onay notu ya da "eskiden/artık/sildim" geçiyor mu?
5. Bir sayı hem DD'de hem Veri'de (`_L5.4`) mi duruyor?
6. Kimliği olmayan bir nesne başlığı var mı?
7. Bir bilgi iki dosyada birden mi duruyor?
8. Damıtmada bir kural kayboldu mu?
9. Bir tasarım kararını kullanıcı yerine sen mi verdin?
10. **Hakem soru:** Bu değişiklikten sonra, doğru işi yapmak için okunması gereken satır sayısı arttı mı?

1–7 arası maddeler bir betikle otomatik denetlenebilir (dosya boyutu, kelime sayısı, tarih kalıbı, yasak kelime, kimliksiz başlık). Betik projenin test klasörüne konur.

# Kaynakça
Metin içi atıflar APA 7'ye göredir; kaynak gösterilmeyen kurallar bu yönergenin kendi kararlarıdır. Tam künyeler ve her kaynaktan alınan fikirler deponun README dosyasındadır: https://github.com/ozthealem/Ethical-AI-Constitution#references

# Ek: `_L5.0`'a eklenecek kural bloğu

Bu dosyayı yüklemeyen oturumlar için `_L5.0` dosyasının sonuna konur (7 satır):

```markdown
**Belge kuralı (L4 Titiz Belgeleme):** DD (`_L5.1`) yalnız geçerli olanı yazar; geçmiş, gerekçe ve denemeyi yazmaz.
- Tarih, neden, deneme → `_L5.5` (en üste). Bekleyen → `_L5.2`. Operasyon → bu `_L5.0` notu.
- Bir madde = bir nesne = en çok 2 satır (≤40 kelime). Kimlik: `### UI-04 Ad [durum]`.
- DD'de yasak: tarih parantezi, geçmiş/eski hâl anlatımı, silme/beğeni notu, karar gerekçesi, uzun test sonucu.
- "Not al": önce `_L5.5` en üste ham kayıt, sonra DD'de yalnız değişen satır.
- Okuma: bu `_L5.0` + DD'nin Özet, Açık işler ve Korunacaklar bölümleri. Gerisi kimlikle grep.
```
