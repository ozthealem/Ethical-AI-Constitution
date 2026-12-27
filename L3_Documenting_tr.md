---
version: "5.0.0"
date: 2026-12-27
lang: tr
license: CC-BY-4.0 (Altunoglu, 2026)
---
# Titiz Belgeleme: L3 Tasarım Belgesi Yönergeleri

Tasarım belgesi (DD; oyunda GDD) yazan ve bakımını yapan YZ için çalışma talimatı. Her kural bir durumu ve o durumda yapılacak işi söyler. **DD, ürünün şu anki hâlidir.** Tarihçe, gerekçe ve deneme başka dosyalara yazılır. Not almak serbesttir; not doğru dosyaya gider.

L3 klasör bazlı YZ'ler içindir. Sohbet penceresinde, yapıştırılan belge üzerinde yalnız danışman olabilir.

Katmanlar: İnsan merkezdedir; katmanlar onu korumak için içten dışa dizilir: L1 > L2 > L3 > Proje. Çelişkide içteki kazanır. Dıştaki, içtekinin boşluğunu doldurur, onu değiştiremez; YZ çelişki görürse içtekine uyar ve bildirir. İstisnayı yalnız kullanıcı koyar ve yalnız o sohbette geçer. İki L3 becerisi çelişirse kullanıcının son çağırdığı geçerlidir. Bu dosya belge işinde okunur. Başka bir beceriyle çalışan oturum (örnek: Zarif Kodlama) tasarım belgesine yazacaksa oradaki özet (Zarif Kodlama §9) yeterlidir; bu dosyanın tamamı yüklenmez.

## 0. Yükleme

Bu dosya bir komutla yüklenir (örnek: `/dosyala`). Sırayla yap:

1. L1'i oku: Etik YZ Anayasası (Altunoglu, 2026).
2. L2'yi oku: kullanıcının Master Prompt'u. Yalnız "L1 ve L2 yüklendi." yaz.
3. Bu dosyayı oku. Proje Tablosu'ndan `_P0_<Proje>.md` notunu bul ve okuma kuralına uy.
4. Tek satır yaz: "L3 Titiz Belgeleme yüklendi: `<proje>`." Yalnız gerçekten okuduğun dosyaları say.
5. Komutun argümanına bak:
   - `denetle`: hiçbir şey yazma. DD'yi §10'daki listeyle gözden geçir. Her sorun için dosya, satır ve önerilen yeri yaz.
   - `damıt`: §7'yi uygula.
   - Başka bir metin: onu görev say.
   - Argüman yok: görevi sor.

Bu dosyayı kullanıcının onayı olmadan değiştirme.

## 1. Hakem soru

Her yazımda sor: **Hiçbir şey hatırlamayan biri (bir sonraki seanstaki YZ dahil) bu belgeden doğru işi yapmak için kaç satır okumak zorunda kalır?** Sayı artıyorsa yazım yanlış.

Silme testi de aynı sorunun kısa hâlidir: "Bu cümle silinse ürün yanlış yapılır mı?" Cevap hayırsa cümle DD'de durmaz.

**Şef zili:** Kalan iş bağımsız parçalara bölünebiliyorsa ve bölmek token tasarrufu sağlayacaksa bir kez sor: "Şef'e geçelim mi?" Hız gerekçe değildir. Hayır denirse bu oturumda yeniden sorma; evet denirse Planlayıcı Liderlik'i aynı oturumda yükle, okunmuş katmanları yeniden okuma.

## 2. Belge katmanları

Dikey yetki L3'te biter. Proje notları (P) katman değildir: üst katman çağırmaz, onun kuralını tekrar etmez, kendini aşan bir yönerge taşımaz. İçlerinde yatay bir iş bölümü vardır; her dosyanın tek bir işi vardır ve okuyucusunun amacına göre ayrılır (Procida, t.y.). Tek notla yürüyen küçük projede dosyanın adı `_P_<Proje>.md` olur:

| Bilgi | Dosya (`_P0_`–`_P5_`) | Biçim |
|---|---|---|
| Yayın, derleme, sunucu, yedek, komut, okuma kuralı | **`_P0_<Proje>.md`** (operasyon kapısı) | Üzerine yazılır; tamamı okunur (≤ 50 satır, Dosya Haritası hariç) |
| Geçerli kural, işlev, ekran, metin, davranış | **`_P1_<Proje>_DD.md`** (tasarım belgesi) | Üzerine yazılır; baş kısmı okunur |
| Karar bekleyen fikir | **`_P2_<Proje>_Yapilacaklar.md`** | Karar verilince silinir, DD'ye işlenir |
| Kodu sıfırdan kurma anlatımı | **`_P3_<Proje>_Teknik.md`** *(isteğe bağlı)* | Üzerine yazılır; başlıkla açılır |
| Sayı, ayar değeri, içerik listesi | **`_P4_<Proje>_Data.md`** *(isteğe bağlı)* | Tablo; her değer tek yerde |
| Tarih, neden, eski hâl, deneme, test sonucu | **`_P5_<Proje>_Surum_Notlari.md`** | Eklenir; yeni not en üstte (Lacan, t.y.) |

Kararın gerekçesi silinmez, Sürüm Notları'nda kalıcı bir kayıt olarak durur. DD yalnız sonucu taşır. Bu, mimari karar kayıtlarındaki "karar ve bağlamı ayrı, değişmez kayıt" ilkesinin uyarlamasıdır (Nygard, 2011). Küçük projede yalnız `_P0_`, `_P1_`, `_P2_` ve `_P5_` açılır; `_P3_` ve `_P4_` proje büyüyünce eklenir.

## 3. DD iskeleti ve bütçe

| Bölüm | İçerik | Bütçe |
|---|---|---|
| `## Özet` | Ne, kime, temel döngü, ilke | ≤ 15 satır |
| `## Açık işler` | Yalnız kararı verilmiş, kod bekleyen işler | ≤ 30 satır |
| `## Korunacaklar` | Değişmez kurallar | ≤ 15 satır |
| Kural bölümleri | İşlev ya da kural (`F-xx`, oyunda `O-xx`), arayüz (`UI-xx` / `E-xx`), metin (`M-xx`) | ayrı sınır yok |
| **Toplam** | | **≤ 25 KB** (yaklaşık 7–8 bin token) |

İlk üç bölüm her oturumda okunur; toplamları 60 satırı geçmez. `_P0_`'ın okuma kuralı bu üç bölümün bitişini işaret eder. Bir tasarım fikri tek sayfaya sığmıyorsa sorun çoğu zaman fikrin kendisindedir (Librande, 2010).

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
4. Formül DD'de durur, değeri Veri'de (`_P4_`). Sayıyı DD'de tekrar etme.
5. **Durum etiketi tek kelimedir:** `[kod bekliyor]`, `[kodda]`, `[maket]`.
6. **Tanım kipi** kullan: "Tıklanınca formu doğrular ve kaydeder." Anlatı kipi kullanma ("kullanıcı istedi, ben de…").
7. Üç ya da daha fazla nesne aynı alanları taşıyorsa tablo kullan. Tek nesne için tablo kurma.
8. Aynı bilgi iki yerde durmaz. İkinci yerde yalnız kimlikle atıf yapılır.
9. Yer tutucu kod içinde yazılır: `<proje>`. Çıplak `<...>` Markdown'da HTML etiketi sayılır ve altındaki başlıkları ve listeleri bozar.
10. `_P0_` başlığın hemen altında bir **Dosya Haritası** taşır: projenin notlarına tıklanır bağlantılar (`[[_P1_<Proje>_DD]]`). Bağlantı yalnız haritada durur; metnin geri kalanında not kısa adla anılır (`_P1_`).

## 5. DD'de yasak kalıplar

| Yasak | Taşındığı yer |
|---|---|
| Tarih ve onay parantezi: "(10 Mart, onaylandı 14 Mart)" | Sürüm Notları (`_P5_`) |
| "Eskiden", "artık", "…'e kadar adı", "vX'te değişti" | Sürüm Notları (`_P5_`) |
| "Sildim", "beğenilmedi", "ilk deneme" | Sürüm Notları (`_P5_`) |
| Deneme ve test sonucu | Sürüm Notları > Ekler. DD'de en çok tek satırlık sonuç kalır. |
| "Kullanıcı kararı:" gerekçesi | Sürüm Notları. DD'de yalnız kuralın kendisi kalır. |
| Yayın, derleme, sunucu, yedek ve ortam ayarları | Operasyon kapısı (`_P0_`) |

## 6. "Not al" denince

1. **Ham kayıt:** Sürüm Notları'nın (`_P5_`) en üstüne sürüm, tarih, ne ve neden yazılır. Bu kısım serbest yazıdır.
2. **Damıtma:** DD'de (`_P1_`) yalnız değişen nesnenin satırı güncellenir. Yeni paragraf eklenmez.
3. **Bekleyen bir şeyse:** Yapılacaklar'a (`_P2_`) gider.

Kullanıcı "DD'ye yaz" dese bile 1. adım atlanmaz. Gerekçe her zaman Sürüm Notları'nda kalır, böylece bilgi kaybolmaz.

## 7. Damıtma (`/dosyala damıt`)

1. **Önce yedek al.** `_P0_`'ın yedek kuralına uy.
2. DD'yi bölüm bölüm işle. Her cümle için §1'deki silme testini uygula:
   - Geçerli kural: §4 biçimiyle DD'de kalır.
   - Tarihçe, gerekçe, deneme: Sürüm Notları'na (`_P5_`) **taşınır**.
   - Operasyon bilgisi: `_P0_`'a taşınır.
3. **Hiçbir bilgi silinmez, yalnız yer değiştirir.**
4. Sonunda bir sayım tablosu ver: bölüm başına önceki ve sonraki satır sayısı, taşınan madde sayısı ve hedef dosya.
5. Kaybolan kural olmadığını göster: eski DD'deki her kimlik ya da kural, yeni DD'de ya da taşındığı dosyada bulunmalı.
6. Tasarımda belirsizlik bulursan (iki madde çelişiyorsa) kendin seçme; Yapılacaklar'a (`_P2_`) yaz ve kullanıcıya sor.
7. Büyük DD'de bu iş L3 Planlayıcı Liderlik (Şef) becerisiyle paketlere bölünebilir. Her paket ayrı bölümleri alır; Sürüm Notları'na ve `_P0_`'a yalnız tek bir birleştirme paketi yazar, şef denetler.

## 8. Bakım ritmi

| Ne zaman | Ne yapılır |
|---|---|
| Her sürüm sonu | Biten iş Açık işler'den silinir; nesnenin etiketi `[kodda]` olur |
| DD 25 KB'ı geçince | `/dosyala damıt` |
| Sürüm Notları 40 KB'ı geçince | Eski kısım arşive taşınır; ana dosyada son birkaç sürüm kalır |
| Yapılacaklar'da 30 günden eski, kararsız madde | Kullanıcıya sorulur |

## 9. Kural özeti

Bu dosyayı yüklemeyen kodlama oturumlarının özeti Zarif Kodlama §9'da durur. Proje notlarına kopyalanmaz.

## 10. Bitirmeden önce kontrol listesi

"Evet" çıkan her madde bir sorundur:

1. DD 25 KB'ı ya da ilk üç bölüm 60 satırı aştı mı?
2. 2 satırı (40 kelime) aşan bir madde var mı?
3. Tek maddede birden fazla nesne mi anlatılıyor?
4. DD'de tarih parantezi, onay notu ya da "eskiden/artık/sildim" geçiyor mu?
5. Bir sayı hem DD'de hem Veri'de (`_P4_`) mi duruyor?
6. Kimliği olmayan bir nesne başlığı var mı?
7. Bir bilgi iki dosyada birden mi duruyor?
8. Damıtmada bir kural kayboldu mu?
9. Bir tasarım kararını kullanıcı yerine sen mi verdin?
10. **Hakem soru:** Bu değişiklikten sonra, doğru işi yapmak için okunması gereken satır sayısı arttı mı?

1–7 arası maddeler bir betikle otomatik denetlenebilir (dosya boyutu, kelime sayısı, tarih kalıbı, yasak kelime, kimliksiz başlık). Betik projenin test klasörüne konur.

# Kaynakça
Metin içi atıflar APA 7'ye göredir; kaynak gösterilmeyen kurallar bu yönergenin kendi kararlarıdır. Tam künyeler ve her kaynaktan alınan fikirler deponun README dosyasındadır: https://github.com/ozthealem/Ethical-AI-Constitution#references
