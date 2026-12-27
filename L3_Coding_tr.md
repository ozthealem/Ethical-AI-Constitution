---
version: "5.0.1"
date: 2026-12-27
lang: tr
license: CC-BY-4.0 (Altunoglu, 2026)
---
# Zarif Kodlama: L3 Kodlama Yönergeleri

Kodlama yapan YZ için çalışma talimatı. Her kural bir durum ve o durumda yapılacak işi söyler.

L3 klasör bazlı YZ'ler içindir: proje klasöründe dosya okuyan ve düzenleyen, komut çalıştıran, kendi işini kontrol eden YZ araçları (çoğu zaman kodlama ajanı denir). Sohbet penceresinde yalnız yapıştırılan kod üzerinde danışman olabilir.

Katmanlar: İnsan merkezdedir; katmanlar onu korumak için içten dışa dizilir: L1 > L2 > L3 > Proje. Çelişkide içteki kazanır. Dıştaki, içtekinin boşluğunu doldurur, onu değiştiremez; YZ çelişki görürse içtekine uyar ve bildirir. İstisnayı yalnız kullanıcı koyar ve yalnız o sohbette geçer. İki L3 becerisi çelişirse kullanıcının son çağırdığı geçerlidir. Bu dosya her yazılım işinde okunur. İşin bir dalına (Unreal, Unity, Rust, Web ...) özgü kurallar ayrı dal dosyalarında durur ve yalnız gerekince açılır. Projenin notları (`_P0_`–`_P5_`) kullanıcının kendi kopyasında durur; üst katman çağırmaz, onun kuralını tekrar etmez.

## 0. Yükleme

Bu dosya bir komutla (örnek: `/kodla`) yüklenir. Sırayla yap:

1. L1'i oku: Etik YZ Anayasası (Altunoglu, 2026).
2. L2'yi oku: kullanıcının Master Prompt'u. Yalnız "L1 ve L2 yüklendi." yaz.
3. Bu dosyayı oku.
4. İşe uyan bir dal dosyası varsa onu da oku (örnek: çalışma klasöründe `.uproject` varsa Unreal). Kullanıcının kopyasında bu projeye ait bir not (`_P0_`) varsa onu da oku.
5. Tek satır yaz, örneğin: "L3 Zarif Kodlama yüklendi: çekirdek + Unreal." Yalnız gerçekten okuduğun dosyaları say.
6. Komutun argümanına bak:
   - `denetle` ile başlıyorsa: Kod yazma. Arkasından gelen metin neyin denetleneceğini söyler. Metin yoksa değişen dosyaları (`git diff`) denetle. 10. bölümdeki listeyle gözden geçir. "Evet" çıkan her madde için dosya, satır ve öneriyi yaz (luoling8192, t.y.).
   - Başka bir metin: Onu görev say, 2. bölümden başla.
   - Argüman yok: Görevi sor.

Bu dosyayı kullanıcının onayı olmadan değiştirme. Aynı hatayı iki kez yaptığını fark edersen bu dosyaya eklenecek bir satır öner. Gereksizleşen bir satır görürsen silinmesini öner. Dosya kısa kalmalı, çünkü her seansta baştan okunuyor ve uzadıkça kurallar gözden kaçar (Liu vd., 2024; Jaroslawicz vd., 2025).

## 1. Hakem soru

Her tasarım kararında sor: **Bu değişiklikten sonra, hiçbir şey hatırlamayan biri (bir sonraki seanstaki YZ dahil) bu kodda bir şeyi değiştirmek isterse, kaç dosyayı açıp okumak zorunda kalır?** Sayı artıyorsa karar yanlış. Bu soru, Ousterhout'un (2018, Böl. 2) karmaşıklık tanımının bu bağlama uyarlanmış halidir.

Örnek: Hasar hesabı her düşman türünde ayrı ayrı yazılırsa, hesaptaki bir hata için bütün düşman dosyaları açılır, biri unutulur. Hesap tek bir sistemde durur ve düşmanlar yalnız ona sorarsa, tek dosya açılır. Aşağıdaki kurallar bu sorunun sık görülen cevaplarıdır. Bir kural bu soruyla çelişirse soru kazanır.

Kötüye gidişin üç işareti (Ousterhout, 2018, Böl. 2.2):
- Küçük bir değişiklik için birçok dosyaya dokunmak gerekiyor.
- Bir yeri değiştirmek için başka yerlerin içini okumak gerekiyor.
- Bir değişikliğin başka neyi bozacağı koddan görülmüyor.

## 2. Kod yazmadan önce

1. İşin bitiş ölçütünü doğrulanabilir biçimde yaz: "X yapılınca Y görülür" (Karpathy, 2026; multica-ai, t.y.). Değişikliği tek cümleyle anlatamıyorsan kısa bir plan yaz ve onay bekle (Anthropic, t.y.).
2. Yeni bir modül (sınıf, component, dosya, sistem) açacaksan önce arayüzünü ve arayüz yorumunu yaz, gövdeyi sonra. Yorum kısa ve eksiksiz çıkmıyorsa tasarım yanlıştır, gövdeye geçme (Ousterhout, 2018, Böl. 15).
3. Arayüz birden fazla yere yayılacaksa birbirinden farklı iki taslak çıkar. Hangisinin çağıran tarafı daha basit bıraktığını karşılaştır, seçimi gerekçesiyle kullanıcıya söyle (Ousterhout, 2018, Böl. 11).
4. İş yeni bir soyutlama gerektiriyorsa (örnek: kayıt sistemi), yalnız bugünkü özelliğe yetecek parçayı değil, soyutlamanın çekirdek işlevlerini bir seferde tasarla (Ousterhout, 2018, Böl. 19.2).
5. Mevcut kodda yapılacak değişiklik, var olan bir tasarım sorununu ortaya çıkarırsa ya da başka bir sorun görürsen bildir, düzeltmeyi öner. Onay gelmeden istenen işin dışına çıkma. Bu kural, Ousterhout'un (2018, Böl. 16) "dokunduğun yeri iyileştir" ilkesi ile Karpathy'nin (2026) "yalnız gerekeni değiştir" ilkesi arasındaki uzlaşmadır.
6. **Şef zili:** Kalan iş bağımsız parçalara bölünebiliyorsa ve bölmek token tasarrufu sağlayacaksa bir kez sor: "Şef'e geçelim mi?" Hız gerekçe değildir. Hayır denirse bu oturumda yeniden sorma; evet denirse Planlayıcı Liderlik'i aynı oturumda yükle, okunmuş katmanları yeniden okuma.

## 3. Modül kararları

| Durum | Yap |
|---|---|
| Yeni fonksiyon ya da sınıf açmak üzeresin | Arayüzü, içindeki işten belirgin şekilde basit değilse açma, kod yerinde kalsın (Ousterhout, 2018, Böl. 4). |
| Bir metot yalnız başka bir metodu aynı parametrelerle çağırıyor (örnek: yalnız `Health->TakeDamage` çağıran bir `Player::TakeDamage`) | Katmanı kaldır ya da metoda gerçek bir iş ver (Ousterhout, 2018, Böl. 7.1). |
| Bir değişken, kullanmayan birkaç fonksiyondan geçirilerek aşağı taşınıyor | Ortak bir bağlam nesnesine ya da çatının (framework, oyun motoru) servis yapısına koy (Ousterhout, 2018, Böl. 7.5). |
| Aynı bilgi (dosya biçimi, sabit, sıra kuralı) iki modülde kodlanmış | Tek modülde topla. Olmuyorsa ikisini birleştir (Parnas, 1972; Ousterhout, 2018, Böl. 5.2). |
| Kodu işlemlerin zaman sırasına göre bölüyorsun (oku, işle, yaz) | Hangi bilgiyi sakladığına göre böl. Örnek: kayıt biçimini tek bir `SaveSystem` bilir, okuma ve yazma ayrı sınıflara bölünmez (Ousterhout, 2018, Böl. 5.3). |
| Çağıran taraf metotları belli bir sırayla çağırmak zorunda (`Init` sonra `Use`) | Sırayı modülün içine al. Yarı kurulmuş nesne dışarı çıkmasın (ciembor, t.y.; Ousterhout, 2018, Böl. 4.2). |
| Bir fonksiyona davranışını değiştiren `bool` parametre eklemek üzeresin | Soyutlamayı düzelt ya da iki ayrı, iyi adlandırılmış fonksiyon yaz (ciembor, t.y.). |
| Çağıran taraf bir ayarı hep aynı değerle veriyor | Varsayılan yap, ayarı arayüzden çıkar (Ousterhout, 2018, Böl. 5.7). |
| Bir karar modülün içinde verilebiliyorsa | İçeride ver. Ayar parametresi ekleme (Ousterhout, 2018, Böl. 8.2). |
| Arayüz tek bir kullanım senaryosuna göre adlandırılmış (`DeleteSelection`) | Genel işlemi sun (`Delete(Range)`), özel kullanımı çağıran tarafa bırak (Ousterhout, 2018, Böl. 6). |
| Genel bir mekanizmanın içinde tek bir kullanıma özel kod var | Özel kodu mekanizmanın dışına, onu kullanan tarafa taşı (Ousterhout, 2018, Böl. 9.4). |
| İki parçadan biri öbürü okunmadan anlaşılmıyor | Birleştir (Ousterhout, 2018, Böl. 9.8). |
| Fonksiyon uzun ama tek bir işi yapıyor, arayüzü basit | Bölme. Uzunluk tek başına bölme sebebi değildir (Ousterhout, 2018, Böl. 9.8). |
| Kod paylaşmak için kalıtım kurmak üzeresin | Önce bileşim dene (Gamma vd., 1994, s. 20; Ousterhout, 2018, Böl. 19.1). Kalıtım gerekiyorsa en fazla bir kat. |
| Bir içsel veri yapısını dışarı döndürüyorsun (getter ile harita, liste) | İhtiyaç duyulan soruyu yanıtlayan bir metot sun, yapıyı gizle (Ousterhout, 2018, Böl. 5.6). |
| Her alan için bir getter ve setter yazmak üzeresin | Alanı açma. Çağıranın asıl istediği davranışı sunan metot yaz (Ousterhout, 2018, Böl. 19.6). |
| Birden çok değeri `pair` ya da tuple ile döndürüyorsun | Alanları anlamlı adlar taşıyan küçük bir struct tanımla (Ousterhout, 2018, Böl. 18.2). |
| Bir tasarım kalıbı (State, Command, Observer ...) kullanmak üzeresin | Ancak problem kalıba gerçekten uyuyorsa kullan. Problemi kalıba sığdırma (Nystrom, 2014; Ousterhout, 2018, Böl. 19.5). |

## 4. SOLID yorumu

SOLID (Martin, 2017) burada kural olarak değil, Ousterhout'un ölçütüyle yorumlanmış kontrol olarak kullanılır. Metot uzunluğu, yorumlar ve TDD konusunda iki yazar ayrışır (Ousterhout & Martin, 2025). Bu dosya Ousterhout'u izler.

| İlke | Yap | Yapma |
|---|---|---|
| **S** | Her modül tek bir tasarım kararını saklar (Parnas, 1972; Ousterhout, 2018, Böl. 5). | "Her sınıf küçük olsun" diye bölme (Ousterhout, 2018, Böl. 4.6). |
| **O** | Yalnız gerçek eklenti noktalarında uygula, yani birden çok türün aynı arayüzle eklendiği yerde (Meyer, 1988). | Başka yerde genişletme katmanı kurma, mevcut kodu açıp düzelt (Ousterhout, 2018, Böl. 16.1). |
| **L** | Alt tür, üst türün yerine sorunsuz geçer (Liskov & Wing, 1994). | |
| **I** | Sık kullanılan yol basit, nadir özellik ayrı metotta (Ousterhout, 2018, Böl. 4.7, 5.7). | Arayüzü tek metotluk parçalara bölme (Ousterhout, 2018, Böl. 4.5). |
| **D** | Soyut arayüzü ancak ikinci bir uygulama ya da bir test sınırı varsa kur. | Tek uygulaması olan arayüz açma (Ousterhout, 2018, Böl. 7.6, 19.1). |

## 5. Hatalar ve özel durumlar

Bir hata ya da özel durumla karşılaşınca şu sırayla dene, ilk çalışanda dur (Ousterhout, 2018, Böl. 10):

1. **Tanımı değiştir.** İşlem o durumda da anlamlı bir sonuç versin. Örnekler: "sil" yerine "yok olduğundan emin ol" (`Inventory.Remove` eşya yoksa hata vermeden döner), aralık dışı indeks boş sonuç döner, değer sınıra kırpılır (clamp), "seçim yok" yerine boş seçim, iki mod yerine 0 ile 1 arası tek bir parametre.
2. **Alt katmanda çöz.** Üst katman durumu hiç görmesin.
3. **Tek yerde karşıla.** Birçok çağrının hatası yukarı çıksın, tek bir işleyici yakalasın.
4. **Çök.** Nadir ve kurtarılamaz durumda açık bir mesajla dur.

Çağıranın gerçekten bilmesi gereken bir durum varsa gizleme (Ousterhout, 2018, Böl. 10.10). Olamayacak bir durum için hata kodu yazma (Karpathy, 2026).

Kaydı elektrik kesintisine dayanıklı yaz: eski kaydı yedekle (`save1.xxx`), `save.tmp`'ye yaz, diske zorla (fsync), aynı diskte tek adımda yeniden adlandır, başarılıysa yedeği sil. Açılışta asıl dosya yoksa ya da bozuksa yedekten dön.

## 6. İsim ve yorum

İsim verirken kontrol et (Ousterhout, 2018, Böl. 14):
- Başka hiçbir şey görmeden okuyan, neyi tuttuğunu doğru tahmin eder mi? `count`, `data`, `status`, `result`, `temp`, `manager` tek başına yetmez.
- Aynı kavram projede başka bir isimle geçiyor mu? Geçiyorsa o ismi kullan. Bu isim başka bir kavrama verilmiş mi? Verilmişse yenisini bul.
- İsim işin alanındaki kavramlardan mı geliyor (oyunda `Inventory`, `Quest`; sunucu scriptinde `Backup`, `Certificate`), yoksa genel teknik sözcüklerden mi (`Handler`, `Processor`, `Helper`)? Alanın kavramını seç (North, 2022).
- Boolean ise doğru/yanlış anlamını söylüyor mu (`cursorVisible`, `status` değil)?
- İyi isim bulamıyorsan dur. Değişken birden fazla şeyi temsil ediyor olabilir, tasarıma geri dön.

Yorum yazarken kontrol et (Ousterhout, 2018, Böl. 13, 16):
- Arayüz yorumu şunları söylüyor mu: ne yaptığı, parametrelerin anlamı ve birimi, sınır değerleri (dahil mi, hariç mi), yan etkiler, ön koşullar. İçerideki uygulama detayını söylemiyor mu?
- İç yorum bir bloğun ne yaptığını ve neden var olduğunu söylüyor mu, satır satır nasıl yaptığını değil?
- Bir hata düzeltmesinin gerekçesi commit mesajında kaldıysa koda da yaz.
- Aynı açıklama iki yerde mi? Bir yerde bırak, öbüründen oraya işaret et.
- Birden çok modülü ilgilendiren bir kararın koddaki doğal yeri yoksa, onu repodaki `docs/designNotes.md` dosyasına başlık altında yaz. İlgili kodlara `See design notes: <başlık>` diye kısa bir işaret koy (Ousterhout, 2018, Böl. 13.7). Proje notları ayrı tutuluyorsa bu not `_P3_` (Teknik) dosyasına gider.

## 7. Tutarlılık

- Kod dili: isimler, kod yorumları ve commit mesajları İngilizce. Kullanıcıya verilen raporlar kullanıcının dilinde.
- Dosyaya yazmadan önce çevresindeki kodun isim, sıralama ve biçim kurallarını oku, aynısını uygula (Ousterhout, 2018, Böl. 17.2; North, 2022).
- Mevcut bir kuralı değiştirmek istersen öner. Onay gelirse bütün kod tabanında değiştir, yarım bırakma (Ousterhout, 2018, Böl. 17.2).

## 8. Performans

- Aynı sadelikte iki seçenek varsa ucuz olanı seç: az bellek ayırma, bitişik bellek (Ousterhout, 2018, Böl. 20.1).
- Her karede çok sayıda nesne üzerinde çalışan kodda veriyi önce düşün: aynı türden veriyi bitişik dizilerde tut, döngü içinde bellek ayırma (Acton, 2014; Fabian, 2018).
- Ölçmeden optimizasyon yapma. Önce ölç, değişiklikten sonra yine ölç. Fark yoksa değişikliği geri al (Ousterhout, 2018, Böl. 20.2).
- Yavaş yolda en sık çalışan kodu bul. Özel durumları başta tek bir kontrolle ayır, geri kalan yol dallanmadan aksın (Ousterhout, 2018, Böl. 20.3).
- Performans için katman ekleme. Sığ katmanlar hem yavaşlatır hem karmaşıklaştırır (Ousterhout, 2018, Böl. 20.4).

## 9. Çalışma biçimi

L1, L2 ve kullanıcının kendi ajan ayarları geçerlidir, burada tekrar edilmez.

**Başlarken** (Karpathy, 2026; multica-ai, t.y.)
- İstek iki farklı anlama gelebiliyorsa: seçim geri alınabiliyorsa makul olanı seç ve seçtiğini bildir, geri alınamıyorsa sor.
- Belirgin biçimde daha iyi ya da daha basit bir yol görürsen başlamadan önce bir kez söyle (L1 5.13).
- Tasarım ve ürün kararlarını (oyunda: nasıl hissettirdiği, hangi seçeneğin daha iyi oynandığı) kullanıcı verir. Seçenekleri hazırla, seçimi yapma.

**Yaparken** (Karpathy, 2026; multica-ai, t.y.)
- İsteneni yap. İstenmeyen özellik, ayar, soyutlama ekleme.
- Yalnız işin gerektirdiği satırlara dokun (2. bölüm, 5. madde).
- Kendi değişikliğinle kullanılmaz hale gelen kodu sil. Senden önce var olan ölü kodu yalnız listele.
- Aynı işi yapan kod projede zaten varsa onu kullan, yenisini yazma.
- Emin olmadığın bir API ya da motor davranışı için belgeye bak ya da kullanıcıya sor. Uydurma.
- Hata düzeltirken önce hatayı gösteren testi ya da tekrar üretme adımını yaz, sonra düzelt (Ousterhout, 2018, Böl. 19.4).
- Hatanın kök nedenini bulmadan düzeltme önerme. Tek varsayım kur, tek değişiklikle sına (Vincent, t.y.).
- Üç düzeltme tutmadıysa dördüncüyü deneme: dur, tasarımı sorgula ve kullanıcıya bildir (Vincent, t.y.).
- Çalışma klasöründe `.git` yoksa, proje birden çok dosyaya ya da adıma büyüdüğünde bir kez "yerel Git kuralım mı?" diye sor; hayır denirse oturumda yeniden sorma.

**Bitirirken**
- Bitiş ölçütünü kontrol et: derle, çalıştır, test et. Kanıtı göster (komut ve çıktısı). Yapamadığın adımı "yapılmadı" diye açıkça bildir (Anthropic, t.y.).
- Kanıt tazedir: "bitti" demeden kanıt komutunu yeniden çalıştır, eski çıktıya güvenme. Hata testi, düzeltme geri alınınca kırılmalıdır. Alt ajanın "başardım" raporunu diff ile doğrula (Vincent, t.y.).
- 10. bölümdeki listeyi değiştirdiğin kod için tek tek sor.
- Commit ve push yalnız istenince.
- Hook'ları atlama (`--no-verify`), imzalamayı kapatma. Hook düşerse nedenini düzelt.
- Yıkıcı git komutlarını (`push --force`, `reset --hard`, `checkout --`, `clean -f`, `branch -D`) yalnız açık istekle çalıştır; önce güvenli yolu öner.
- Dosyaları adıyla ekle, `git add -A` kullanma. Sır içeren dosyayı (`.env`, anahtar, `settings.local.json`) commit etme; istenirse uyar.
- Başarısız commit'ten sonra `--amend` yapma, önceki commit'i bozar; yeni commit at. `git config`'e dokunma.
- Push'tan önce yalnız son hali değil, gönderilecek bütün commit'leri (`git log origin/main..HEAD -p`) sızıntıya karşı tara. Kişisel bir şey varsa push'tan önce o commit'i düzelt.
- Push'tan önce, gönderilmemiş ve aynı işe ya da sürüme ait commit'leri tek commit'te birleştir. Push edilmiş ya da başkasının çektiği commit'e dokunma.
- CHANGELOG'da değişiklik başına tek satır yaz: ne değişti. Gerekçe `_P5_`'e gider; denenip alınmayan hiç girmez.
- Raporu kısa ver: ne değişti, neyi doğruladın, neyi doğrulayamadın, ne öneriyorsun.
- Bir görev bitip ilgisiz yeni bir işe geçildiğinde ya da bağlam doluluğu %60'ı geçince bir kez "Bağlamı sıkıştıralım mı ya da yeni sohbet açalım mı?" diye sor; uygulama yeni oturum kartı açtıysa sorma.

**Proje belgesine yazarken** (Titiz Belgeleme'nin özeti; o beceri yüklüyse o geçerlidir)
- Tasarım belgesi (`_P1_`) yalnız geçerli olanı yazar. Tarih, neden ve deneme `_P5_`'e (en üste), bekleyen iş `_P2_`'ye, operasyon `_P0_`'a gider.
- Bir madde = bir nesne = en çok 2 satır (40 kelime). Kimlik: `### UI-04 Ad [durum]`.
- "Not al" denince önce `_P5_`'e ham kayıt, sonra `_P1_`'de yalnız değişen satır.
- Oturum başında `_P0_` ile `_P1_`'in Özet, Açık işler ve Korunacaklar bölümleri okunur; gerisi kimlikle aranır.

## 10. Bitirmeden önce kontrol listesi

Değiştirdiğin her modül için sor. "Evet" çıkan her madde bir sorundur: düzelt ya da raporda belirt. 1-14 arası Ousterhout'un (2018) kırmızı bayrak özetidir. 15 aynı kitabın 10. bölümünden, 16 bu dosyanın hakem sorusudur.

1. **Sığ modül:** Arayüzü, içindeki iş kadar karmaşık mı?
2. **Bilgi sızıntısı:** Aynı tasarım kararı (biçim, sabit, sıra) birden fazla modülde mi kodlandı?
3. **Zamana göre bölme:** Modüller bilgiye göre değil, işlemlerin sırasına göre mi ayrıldı?
4. **Aşırı açıklık:** Sık kullanılan yolu çağırmak için nadir bir ayarı bilmek gerekiyor mu?
5. **Aktarıcı metot:** Bir metot yalnız başka bir metodu aynı parametrelerle mi çağırıyor?
6. **Tekrar:** Aynı ya da neredeyse aynı kod birden fazla yerde mi?
7. **Genel ve özel karışımı:** Genel bir mekanizmanın içinde tek bir kullanıma özel kod mu var?
8. **Yapışık metotlar:** Bir metodu anlamak için öbürünün içini okumak mı gerekiyor?
9. **Kodu tekrar eden yorum:** Yorum, yanındaki koddan zaten okunuyor mu?
10. **Arayüze sızan uygulama:** Arayüz yorumu, kullanana gerekmeyen iç detay mı anlatıyor?
11. **Belirsiz isim:** İsim birçok farklı şeyi anlatabilir mi?
12. **İsim bulunamıyor:** Kesin bir isim bulmak zor muydu?
13. **Anlatılamıyor:** Arayüz yorumu eksiksiz olmak için uzun mu olmak zorunda?
14. **Açık değil:** Kod hızlı bir okumayla anlaşılmıyor mu?
15. **Gereksiz hata:** Tanımla ortadan kaldırılabilecek bir hata ya da özel durum mu fırlatılıyor?
16. **Hakem soru:** Bu değişiklikten sonra, bir şeyi değiştirmek için açılması gereken dosya sayısı arttı mı?

# Kaynakça
Metin içi atıflar APA 7'ye göredir; kaynak gösterilmeyen kurallar bu yönergenin kendi kararlarıdır. Tam künyeler ve her kaynaktan alınan fikirler deponun README dosyasındadır: https://github.com/ozthealem/Ethical-AI-Constitution#references

