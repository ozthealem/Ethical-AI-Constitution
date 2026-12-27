# Etik YZ Anayasası
[English](README.md) | **Türkçe**

Bu depo (repo/sitory), **Etik YZ Anayasası**'nı içerir: bilişsel borç biriktirmeden ve yaratıcı özerklikten vazgeçmeden yapay zekâ sistemleriyle çalışmak için insanı öne alan bir çerçeve ve işleyiş protokolü sunar. **Asimov'un Robot Yasaları** [[1]](#kaynakça) fiziksel güvenliğe yani "insan ve robot gerilimine" odaklanmıştı; bu Anayasa ise bilişsel özgürlüğe yani "bireysel egemenlik ve YZ firmalarının çıkarları arasındaki gerilime" odaklanır. Metin, YZ modellerinin çapraz sorgulanmasıyla geliştirilmiş, [ICDS 2026](https://icds.aydin.edu.tr/) [[11]](#kaynakça) sempozyumunda sunulmuş ve yinelenen testlerle geliştirilmeye devam etmektedir. İnsanı merkeze alan bu soğan yapılı sistemde L1 temel ilkeleri, L2 kişisel verileri, L3 ise becerileri (skill) yönetir.

- **L1 (Etik YZ Anayasası):** [Türkçe](L1_Ethical_AI_Constitution_tr.md) | [English](L1_Ethical_AI_Constitution_en.md)
- **L2 (Master Prompt Şablonu):** [Türkçe](L2_Master_Prompt_Template_tr.md) | [English](L2_Master_Prompt_Template_en.md)
- **L3 (Beceri: Liderlik):** [Türkçe: Planlayıcı Liderlik (Şef)](L3_Leading_tr.md) | [English: The Chief](L3_Leading_en.md)
- **L3 (Beceri: Kodlama):** [Türkçe: Zarif Kodlama](L3_Coding_tr.md) | [English: Kanso Coding](L3_Coding_en.md)
- **L3 (Beceri: Belgeleme):** [Türkçe: Titiz Belgeleme](L3_Documenting_tr.md) | [English: Meticulous Documenting](L3_Documenting_en.md)

Katman dosyalarının Türkçe ve İngilizce sürümleri aynı bölüm numaralarını kullanır. Köşeli parantezli numaralar sayfanın sonundaki [kaynakçaya](#kaynakça) gönderir.

## Temel İlkeler
**Etik YZ Anayasası**, YZ'nin insana nasıl yardım edeceğini belirleyen, pazarlığa kapalı ilkeleri (L1) tanımlar:
- **İnsan Egemenliği:** YZ düşünmeyi hızlandırır, onun yerini almaz.
- **Bilişsel Borcu Önleme:** Kestirme yollar yalnız verimlilik konusu değildir, bilişsel kapasite için risk sayılır. [[2]](#kaynakça)
- **Brain-AI-Brain (ByzB):** İnsan niyeti başlatır, YZ uygular, insan yargısı döngüyü kapatır. [[3]](#kaynakça)
- **Şeffaflık Yükümlülüğü:** YZ, hatalarının ve halüsinasyonlarının kök nedenini bildirmek zorundadır.
- **Kaynak Dürüstlüğü:** YZ bilgisinin nereden geldiğini söyler, eğitiminden sonra değişmiş olabilecek bilgiyi doğrular, aklanmış veriyi kendi buluşu ya da kullanıcının buluşu gibi sunmaz. [[4]](#kaynakça)[[5]](#kaynakça)

## Nasıl Kullanılır
- 1. seviye bir kullanıcı (sadece sohbet kutusundan tek oturumluk bir konuşma yapıyorsa): L1 katman dosyasını vermesi yeterlidir.
- 2. seviye bir kullanıcı (tarafsız bir YZ deneyimi değil kendi kişisel yapısına uygun cevaplar almak istiyorsa): L1 katmanı üstüne kendi doldurduğu L2 şablonunu YZ'ye vermesi yeterlidir.
- 3. seviye ve üstü kullanıcı (Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, OpenCode gibi klasör tabanlı bir araçla proje yöneten): Depo bağlantısını YZ'ye verip [kurulum metnini](#kurulumu-yzye-yaptırın) yapıştırması yeterlidir. YZ sistemi ona göre uyarlar ve her oturumda yalnız gereken dosyaları okur.

## Sınırlar
- **Uyma garantisi yoktur.** Bu bir yönerge metnidir, teknik bir kilit değildir. YZ bir kuralı gözden kaçırabilir; metin ve oturum uzadıkça bu ihtimal artar [[7]](#kaynakça)[[8]](#kaynakça).
- **Sağlayıcının talimatları önüne geçebilir.** YZ, firmasının verdiği ve sizin göremediğiniz talimatlarla çalışır. L1, uygulayamadığı maddeyi açıkça söylemesini ister, ama onu buna zorlayamaz.
- **Hukuki bir düzenleme değildir.** Yasaların ve kurum kurallarının yerine geçmez.
- **Son karar ve sorumluluk insandadır.** Çıktıyı denetlemek yine size düşer.

## İşleyiş Mimarisi: Çok Katmanlı Sistem
Sistem en yüksek token verimi ve veri mahremiyeti için katmanlı bir yapıyla kurulmuştur. Merkezde insan vardır; katmanlar onu korumak için içten dışa dizilir: İnsan > L1 > L2 > L3 > Proje.
- **Çelişkide içteki kazanır.** Dıştaki katman, içtekinin boşluğunu doldurur, onu değiştiremez. İki L3 becerisi çelişirse kullanıcının son çağırdığı geçerlidir.
- **İstisnayı yalnız insan koyar,** çünkü sorumluluk onundur. YZ kendine istisna tanıyamaz. İstisna yalnız o sohbette geçer; kalıcı olması istenen istisna yeni bir madde olarak yazılır.

Bu sıralama "komuta zinciri" fikrini izler: üst düzeydeki kural alttakinin önüne geçer [[9]](#kaynakça).
1. **Katman 1: Anayasa (evrensel, sabit):** Kullanıcıya ya da işe göre değişmeyen tek katman. Pazarlığa kapalı etik değerleri, egemenlik protokollerini (ByzB) ve bilişsel borcu önleyen kuralları içerir. YZ'nin ilkelerini ve sınırlarını tanımlar. Herkese açıktır, evrenseldir, kişisel veri içermez.
2. **Katman 2: Master Prompt (kişisel):** Kişisel çalışma bağlamınız: kim olduğunuz, araçlarınız, sınırlarınız. Depodaki açık şablonla kendi özel sürümünüzü oluşturun ve yerelde tutun.

*L1 ve L2, düz bir sohbet penceresi dahil her YZ arayüzünde çalışır. L3 klasör bazlı YZ düzenekleri için yazılmıştır: proje klasöründe çalışan, dosya okuyup düzenleyen, komut çalıştıran ve kendi işini kontrol eden araçlar (çoğu zaman kodlama ajanı denir). Sohbet penceresinde L3 yalnız yapıştırdığınız kod üzerinde danışmanlık yapabilir; projeyi göremez, derleyip doğrulayamaz.*

3. **Katman 3: Beceriler (işin nasıl yapılacağı):** Her beceri tek bir iş türünün çalışma kurallarıdır ve kendi komutuyla çağrılır. Bir oturumda birden fazla beceri kullanılabilir. Komut yazılmazsa hiçbir katman yüklenmez; katmansız başlamak kullanıcının hakkıdır.
   - *Şef* (`/yonet` / `/lead`): bölmenin token tasarrufu sağlayıp sağlamayacağına karar verir, işi birbiriyle çakışmayan en çok 4 pakete ayırır, alt oturumları yönetir ve sonucu bağımsız olarak doğrular. Şef, yönettiği her becerinin yalnız kontrol listesini okur; işçiler sohbetin bağlamını bilmez, ihtiyaç duydukları kuralları brief'lerinde alır.
   - *Zarif Kodlama* (`/kodla` / `/code`): yazılım tasarımı, modülerlik ve test disiplini. Unreal, Unity, Web gibi alt dallar henüz yayımlanmadı.
   - *Titiz Belgeleme* (`/dosyala` / `/docs`): yaşayan Tasarım Belgeleri, tek sorumluluklu proje dosyaları (`_P0_`–`_P5_`) ve damıtma.
   - Kişisel beceriler de olabilir (örneğin günlük planlama); bunlar kullanıcının kendi notlarında durur ve yayımlanmaz. Bir becerinin dalları (bir oyun motoru, bir dil, bir tasarım alanı) yalnız gerektiğinde açılır.

**Proje Notları (yalnız yerel, `_P0_`–`_P5_`):** Dikey yetki L3'te biter. Proje notları numaralı bir katman değildir, çünkü herkesin projesi başkadır: üst katman çağırmaz, onun kuralını tekrar etmez, kendini aşan bir yönerge taşımaz. Tek bir projenin notları, her biri tek işe yarayan ayrı dosyalar arasında yatay bir iş bölümü kurar (hiçbiri yayımlanmaz). Küçük proje tek notla yürür: `_P_<Proje>.md`.
   - `_P0_<Proje>.md` (**Operasyon Kapısı**): komutlar, yollar, yayın ve okuma kuralları. Oturum başında tamamı okunur (≤ 50 satır).
   - `_P1_<Proje>_DD.md` (**Tasarım Belgesi**): yalnız şu an geçerli olan; tarihçe ve gerekçe yok. Oturum başında yalnız baş kısmı (`Özet`, `Açık işler`, `Korunacaklar`, ≤ 60 satır) okunur, gerisi kimlik numarasıyla (`grep`) bulunur.
   - `_P2_<Proje>_Todo.md` (**Yapılacaklar**): karara bağlanmamış fikirler ve açık sorular.
   - `_P3_<Proje>_Tech.md` (**Teknik**, isteğe bağlı): kodu sıfırdan yeniden kurmak için mimari rehberi.
   - `_P4_<Proje>_Data.md` (**Veri**, isteğe bağlı): ayar sayıları ve tablolar, her değer için tek kaynak.
   - `_P5_<Proje>_Release_Notes.md` (**Sürüm Notları**): tarihler, gerekçeler, vazgeçilen denemeler ve test kayıtları, en yenisi üstte.

   Bu notları proje klasörünün dışında tutuyorsanız (örneğin depo YZ dosyalarından arınmış kalsın diye bir not kasasında), YZ klasöre bakarak onları bulamaz. Bunu küçük bir **Proje Tablosu** çözer: her proje için bir satır, çalışma klasörünü `_P0_` notuna ve okuma kuralına bağlar. Diğer bütün dosyalar bu tabloyu gösterir, böylece yeni proje tek yere eklenir.

Bu katmanları birleştirerek genel amaçlı bir YZ'yi, teknik ortamına hâkim olurken bilişsel sınırlarına saygı duyan, yüksek performanslı ve uzmanlaşmış bir araca dönüştürürsünüz.

### Katmanların Sebebi: Tokenomi
**Tokenomi** (Tokenomy), bir YZ sisteminin en küçük işlem birimi olan token'ların en verimli şekilde yönetimini karşılar. Tokenomi bir tasarım disiplinidir. Yüklenen ya da üretilen her token, yerini hak etmek zorundadır. Tokenomi kavramı burada yeni bir anlamda kullanılır. Kripto token'larının tasarımına verilen ad olan *tokenomics* ya da LLM token'larının fiyatını, bütçesini ve pazarını inceleyen *token economics* [[10]](#kaynakça) değildir. Tokenominin sorusu şudur: "Bu yönergelerdeki hangi token'ları çıkarırsak sistem aynı şekilde çalışır?" **Tokenomi Testi**'nde oturumda yüklenen her satır için "silinse YZ'nin davranışı değişir mi?" diye bakılır.

Katmanlı yapı ise görev odaklı bir sistemdir. Sık kullanılan temel token'ları iç katmanlara koymak ve daha nadir kullanılan özelleştirilmiş token'ları gerektiğinde çağırmak için böyle bir yapı kurulmuştur. YZ'nin okuduğu her kural token harcar ve uzun yönerge dosyalarına kısa olanlardan daha az uyulur [[7]](#kaynakça)[[8]](#kaynakça). Katmanlar, bir oturum yalnız işinin gerektirdiğini yüklesin diye vardır:
- L1 ve L2, bir komut çağrıldığında yüklenir ve oturumda bir kez okunur.
- L3'ten yalnız çağrılan beceri yüklenir. Kodlama ve belgeleme becerileri tek satırlık bir **Şef zili** taşır: kalan iş bölünebiliyorsa ve bölmek token tasarrufu sağlayacaksa Şef'e geçmeyi bir kez önerir. Her beceri yalnız dallarına kadar okunur; yalnız projeye uyan dal (dosyalarından anlaşılır) açılır. Şef oturumu yalnız yönettiği becerilerin kontrol listelerini okur. İşçiler katman dosyası okumaz: ihtiyaç duydukları 2-3 kural brief'lerinde yazılıdır.
- Oturum, proje notlarından yalnız `_P0_` operasyon kapısını (≤ 50 satır) ve `_P1_`'in baş kısmını (`Özet`, `Açık işler`, `Korunacaklar`, ≤ 60 satır) okur. Sürüm Notları (`_P5_`), Teknik (`_P3_`), Veri (`_P4_`) ve DD'nin gerisi yalnız gerektiğinde kimlik ya da başlıkla açılır.
- Tokenomi açısından L1 ve L3'ün tam kaynakçası, prompt dosyalarında değil, README'de durur; yüklenen her yönerge böylece hafif kalmış olur. Örneğin yazarın kurulumunda, bir oyun motoru projesindeki kodlama oturumu yaklaşık 33 bin token yükler. Bütün katman dosyalarını birden yüklemek yaklaşık 68 bin token tutardı (tahmin, Türkçe metinde token başına yaklaşık 2 bayt).

### Mimari ve Token Akışı

```mermaid
flowchart TB
  subgraph VERTICAL["DİKEY YETKİ (İnsan > L1 > L2 > L3 > Proje · Çelişkide içteki kazanır)"]
    direction TB
    H(["<b>İNSAN</b><br/>Merkez · Niyet, karar, istisna ve sorumluluk"])
    L1["<b>L1 · Etik YZ Anayasası</b><br/>Evrensel ve sabit · ByzB döngüsü · Bilişsel borcu önleme"]
    L2["<b>L2 · Master Prompt</b><br/>Kişisel bağlam · Araçlar"]

    subgraph L3_GROUP["<b>L3 · Beceriler</b> (yalnız çağrılan yüklenir)"]
      direction LR
      L3A["<b>/yonet</b><br/>Şef"]
      L3B["<b>/kodla</b><br/>Zarif Kodlama<br/>Planlanan dallar: Unreal · Unity · Web"]
      L3C["<b>/dosyala</b><br/>Titiz Belgeleme"]
      L3D["Kişisel beceriler"]
    end

    H --> L1 --> L2 --> L3_GROUP
  end

  subgraph HORIZONTAL["PROJE NOTLARI (Yatay iş bölümü: her dosyada tek yetki)"]
    direction TB

    subgraph SESSION_START["OTURUM BAŞINDA YÜKLENİR (Sabit token bütçesi)"]
      direction LR
      P0["<b>_P0_&lt;Proje&gt;.md</b><br/><i>Operasyon Kapısı</i><br/>Komutlar, yollar, yayın, okuma kuralı<br/>(Tamamı okunur · ≤ 50 satır)"]
      P1_HEAD["<b>_P1_&lt;Proje&gt;_DD.md (Baş)</b><br/><i>Özet + Açık işler + Korunacaklar</i><br/>(≤ 60 satır)"]
    end

    subgraph ON_DEMAND["GEREKİNCE AÇILIR (Oturum başında 0 token)"]
      direction LR
      P1_BODY["<b>_P1_&lt;Proje&gt;_DD.md (Gövde)</b><br/>Güncel kurallar, arayüz, metin (≤ 25 KB)<br/><i>Kimlikle grep: F-xx, UI-xx, M-xx</i>"]
      P2["<b>_P2_&lt;Proje&gt;_Todo.md</b><br/>Kararsız fikirler ve sorular"]
      P3["<b>_P3_&lt;Proje&gt;_Tech.md</b><br/>Mimari ve yeniden kurma rehberi (isteğe bağlı)"]
      P4["<b>_P4_&lt;Proje&gt;_Data.md</b><br/>Ayar değerleri ve tablolar (isteğe bağlı)"]
      P5["<b>_P5_&lt;Proje&gt;_Release_Notes.md</b><br/>Tarihler, gerekçeler, denemeler, testler"]
    end

    P0 --> P1_HEAD
    P0 -.->|"kimlikle grep"| P1_BODY
    P0 -.->|"iş seç"| P2
    P0 -.->|"kod yapısı"| P3
    P0 -.->|"veri kontrolü"| P4
    P0 -.->|"tarihçe / neden"| P5
    P2 ==>|"karar verilince"| P1_HEAD
    P5 ==>|"güncel sonucu damıt"| P1_BODY
  end

  L3_GROUP --> P0
```

### Zarif Kodlama, Titiz Belgeleme, Planlayıcı Liderlik Becerileri Üzerine
*Zarif Kodlama (Kanso Coding, L3 [[6]](#kaynakça))* yönergesi, koddaki karmaşıklığı azaltıp okunaklı bir yapıyı hedefler. Diğer yönergeler adını doğrudan işleyiş disiplininden alır: *Titiz Belgeleme* (*Meticulous Documenting*, L3) yaşayan tasarım belgelerini veri kaybetmeden kısa ve temiz tutar; *Planlayıcı Liderlik / Şef* (*The Chief*, L3) koda doğrudan dokunmadan alt oturumları yönetir, her diff'i ve testi doğrular. Dışarıdan alınan her fikre metin içinde atıf yapılır ve [kaynakçada](#kaynakça) yer verilir.

## Klasör Temelli Kullanım için Detaylı Kurulum
Bu bölüm klasör bazlı bir YZ aracında bütün katmanları kurmak içindir.

### Elle Kurulum
1. Sürüm sayfasındaki iki tek dilli paketten birini seçin: tam anlaşılırlık için TR, en düşük token maliyeti için EN. Deponun kendisi iki dili de içerir.
2. L2 şablonunu kopyalayın, doldurun ve gizli tutun; herkese açık bir depoya koymayın.
3. Herkese açık dosyaları (L1, L3) yerinde bırakın. Kurallarını notlarınıza kopyalamayın ki bir kural tek yerde değişsin.
4. Aracınızın komut ya da beceri klasöründe her beceri için bir komut oluşturun (örneğin `/yonet`, `/kodla`, `/dosyala`). Her komut, hangi dosyanın hangi bölümlerinin okunacağını söyleyen kısa bir açılış notudur; adımlar her yönergenin §0 bölümündedir.
5. Her proje için bir `_P0_<Proje>.md` operasyon notu yazın (≤ 50 satır). Notlarınız proje klasörlerinin dışındaysa her çalışma klasörünü notuna bağlayan bir Proje Tablosu ekleyin.
6. Bir komutla oturum açın ve YZ'nin tek satırlık yükleme raporuyla yanıt verdiğini kontrol edin.

### Kurulumu YZ'ye Yaptırın
Bunu klasör bazlı YZ aracınıza yapıştırın:
```text
https://github.com/ozthealem/Ethical-AI-Constitution adresindeki Etik YZ Anayasası katmanlarını benim için kur.
1. Hangi araç olduğunu ve komut ya da beceri dosyalarının nerede durduğunu söyle. Henüz hiçbir şeyi değiştirme.
2. Depoyu benim seçeceğim bir klasöre indir. Kural metnini başka hiçbir yere kopyalama.
3. L2_Master_Prompt_Template_tr.md dosyasını benim seçeceğim gizli bir yere kopyala ve bana sorular sorarak doldurmama yardım et. Onu asla herkese açık bir depoya koyma.
4. /yonet, /kodla ve /dosyala için birer kısa komut dosyası oluştur. Her biri depodaki Türkçe dosyayı göstersin ve YZ'ye, zaten yüklediklerini atlayarak o dosyanın §0 yükleme adımlarını izlemesini söylesin.
5. Hangi projeler üzerinde çalıştığımı sor ve her biri için L3_Documenting_tr.md §2'deki tabloya uyan bir _P0_<Proje>.md notu taslağı hazırla.
6. Oluşturduğun her dosyayı bana göster, sonra yeni bir oturum açıp /yonet komutunu denememi söyle.
Dosya yazan her adımdan önce bana sor.
```

## Deponun Yapısı
```text
/
├── L1_Ethical_AI_Constitution_en.md   # Katman 1: Evrensel temel (İngilizce)
├── L1_Ethical_AI_Constitution_tr.md   # Katman 1: Evrensel temel (Türkçe)
├── L2_Master_Prompt_Template_en.md    # Katman 2: Açık şablon (İngilizce)
├── L2_Master_Prompt_Template_tr.md    # Katman 2: Açık şablon (Türkçe)
├── L3_Leading_en.md                   # Katman 3 becerisi: The Chief yönergeleri (İngilizce)
├── L3_Leading_tr.md                   # Katman 3 becerisi: Planlayıcı Liderlik (Şef) yönergeleri (Türkçe)
├── L3_Coding_en.md                    # Katman 3 becerisi: Kanso Coding yönergeleri (İngilizce)
├── L3_Coding_tr.md                    # Katman 3 becerisi: Zarif Kodlama yönergeleri (Türkçe)
├── L3_Documenting_en.md               # Katman 3 becerisi: Meticulous Documenting yönergeleri (İngilizce)
├── L3_Documenting_tr.md               # Katman 3 becerisi: Titiz Belgeleme yönergeleri (Türkçe)
├── CHANGELOG.md                       # Sürüm geçmişi ve gelişim
├── LICENSE                            # Lisans: CC BY 4.0; önceki sürümler kendi lisansını korur
├── LICENSES/CC-BY-4.0.txt             # CC BY 4.0 tam metni
├── LICENSES/CC0-1.0.txt               # CC0 1.0 tam metni, 4.0.1'e kadarki sürümler için
├── CITATION.cff                       # Akademik atıf bilgisi
├── README.md                          # İngilizce README
└── README_tr.md                       # Bu dosya
```

## Köken Notu
Bu çerçeve bir doktora araştırma ortamından ve kişisel stüdyo iş akışından doğdu. Dünyadaki yaratıcılara ve araştırmacılara hizmet etmesi için genelleştirildi.

## Atıf
Bu çerçeveyi araştırmanızda, stüdyonuzda ya da projelerinizde kullanıyorsanız `CITATION.cff` dosyasındaki bilgiyle ya da şu biçimde atıf yapabilirsiniz:
- Altunoglu, O. S. (2026). _Ethical AI Constitution: A Framework for Human Sovereignty (Version 5.0.0)_. [Computer software]. https://doi.org/10.5281/zenodo.18685627

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18685627.svg)](https://doi.org/10.5281/zenodo.18685627)

## Kaynakça

### L1 ve Çerçeve Kaynakları
1-5 numaralı kaynaklar L1 Anayasa'da atıf yapılanlardır; L1 dosyaları yalnız atıf numaralarını taşır ve buraya gönderir.
1. Asimov, I. (1950). *I, Robot*. Gnome Press. (Üç Robot Yasası).
2. Kosmyna, N., et al. (2025). _Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task_ [Ön baskı]. arXiv. https://arxiv.org/abs/2506.08872
3. Giray, L. (2025). _When using AI in scientific research: Start with human, end with human_. **TechTrends**. [https://doi.org/10.1007/s11528-025-01132-7](https://doi.org/10.1007/s11528-025-01132-7)
4. Jiang, H. H., Brown, L., Cheng, J., Anonymous Artist, Khan, M., Gupta, A., Workman, D., Hanna, A., Flowers, J., & Gebru, T. (2023). AI art and its impact on artists. _Proceedings of the 2023 AAAI/ACM Conference on AI, Ethics, and Society_, 363-374. https://doi.org/10.1145/3600211.3604681
5. Şenol, F. (2022, 23 Aralık). _Haram data_ [Ö. S. Altunoğlu ile söyleşi]. Gazete Duvar. https://www.gazeteduvar.com.tr/haram-data-makale-1594912
6. Reynolds, G. (2019). _Presentation Zen: Simple ideas on presentation design and delivery_ (3. baskı). Pearson.
7. Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. _Transactions of the Association for Computational Linguistics, 12_, 157-173. https://aclanthology.org/2024.tacl-1.9/
8. Jaroslawicz, D., Whiting, B., Shah, P., & Maamari, K. (2025). _How many instructions can LLMs follow at once?_ [Ön baskı]. arXiv. https://arxiv.org/abs/2507.11538
9. OpenAI. (2025). _Model Spec_. https://openai.com/spec (komuta zinciri: üst düzeydeki kural alttakinin önüne geçer).
10. Chen, Y., Chen, J., He, C., Li, Y., Ji, Y., Wu, Y., Yang, D., Diao, L., Shou, L., Zhang, H., Li, H., & Chen, G. (2026). _Token economics for LLM agents: A dual-view study from computing and economics_ [Ön baskı]. arXiv. https://arxiv.org/abs/2605.09104
11. Altunoğlu, Ö. S. (2026). Daha etik ve beyin dostu bir yapay zekâ kullanımı mümkün mü? D. Akbulut (Ed.), _IV. Uluslararası İletişim Dijitalleşme ve Toplum Sempozyumu tam metin kitabı_ içinde (s. 380-397). İstanbul Aydın Üniversitesi İletişim Fakültesi. https://doi.org/10.5281/zenodo.25046765

### L3 Yönergelerinin Kaynakları (APA 7)
Bağlam yükü az kalsın diye L3 dosyalarından buraya taşındı. Her kaynağın altında ondan alınan fikir ve onu kullanan yönerge yazılıdır.

Acton, M. (2014, Eylül). *Data-oriented design and C++* [Konferans sunumu]. CppCon 2014, Bellevue, WA, ABD.
- Alınan (Zarif Kodlama): her karede çalışan kodda veriyi önce düşünmek (§8).

Altunoglu, O. S. (2026). *Ethical AI Constitution: A Framework for Human Sovereignty* (Sürüm 5.0.0). Zenodo. https://doi.org/10.5281/zenodo.18685627
- Rolü (Zarif Kodlama, Titiz Belgeleme, Şef): L1 katmanı (§0).

Anthropic. (2025, Haziran). *How we built our multi-agent research system* [Mühendislik blogu]. https://www.anthropic.com/engineering/multi-agent-research-system
- Alınan (Şef): tek ajanın (~4 kat) ve çok ajanlı sistemin (~15 kat) ek token yükü; bölmek yalnız işin değeri ve paralelliği bunu karşılıyorsa kazandırır (§1).

Anthropic. (t.y.). *Best practices for Claude Code* [Claude Code belgeleri]. https://code.claude.com/docs/en/best-practices
- Alınan (Zarif Kodlama): tek cümleyle anlatılamayan değişiklikte önce plan (§2.1); başarıyı söylemek yerine kanıt göstermek (§9).

Brooks, F. P. (1975). *The mythical man-month: Essays on software engineering*. Addison-Wesley.
- Alınan (Şef): eklenen her işçi, eşgüdüm ve birleştirme yükünü kendi payından hızlı artırır; paket sınırı (§1).

ciembor. (t.y.). *agent-rules-books: A philosophy of software design* [GitHub deposu]. MIT lisansı. https://github.com/ciembor/agent-rules-books
- Alınan (Zarif Kodlama): bayrak parametresi eklemek yerine soyutlamayı düzeltmek; kırılgan çağırma sırası ve yarı kurulmuş nesne yasağı (§3). Ayrıca kontrol listesi olarak kullanıldı.

Fabian, R. (2018). *Data-oriented design: Software engineering for limited resources and short schedules*. Richard Fabian.
- Alınan (Zarif Kodlama): aynı türden veriyi bitişik dizilerde tutmak (§8).

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.
- Alınan (Zarif Kodlama): kalıtım yerine nesne bileşimi (s. 20) (§3).

Jaroslawicz, D., Whiting, B., Shah, P., & Maamari, K. (2025). *How many instructions can LLMs follow at once?* [Ön baskı]. arXiv. https://arxiv.org/abs/2507.11538
- Alınan (Zarif Kodlama, Şef): talimat sayısı arttıkça uyma başarısı düşer ve öndeki talimatlar kayırılır; bu yüzden yönerge dosyaları kısa kalmalı (§0).

Karpathy, A. [@karpathy]. (2026, Ocak). *LLM kodlama ajanlarının yanlış varsayımları ve aşırı karmaşıklaştırması üzerine gönderi* [Gönderi]. X. https://x.com/karpathy/status/2015883857489522876
- Alınan (Zarif Kodlama, Şef): varsayımı söylemek, daha basit yolu söylemek, istenmeyeni eklememek, yalnız gerekeni değiştirmek, kendi ölü kodunu temizleyip öncekini yalnız listelemek, olamayacak durum için hata kodu yazmamak, doğrulanabilir bitiş ölçütü (Zarif Kodlama §2, §5, §9; Şef §4). Tarih, gönderi numarasından hesaplandı.

Lacan, O. (t.y.). *Keep a changelog*. https://keepachangelog.com/
- Alınan (Titiz Belgeleme): değişiklik geçmişini, en yenisi üstte olacak biçimde ayrı bir dosyada tutmak (§2).

Librande, S. (2010, Mart). *One-page designs* [Konferans sunumu]. Game Developers Conference, San Francisco, CA, ABD.
- Alınan (Titiz Belgeleme): tasarım belgesini okunsun ve işe yarasın diye kısa tutmak (§3).

Liskov, B. H., & Wing, J. M. (1994). A behavioral notion of subtyping. *ACM Transactions on Programming Languages and Systems, 16*(6), 1811-1841. https://doi.org/10.1145/197320.197383
- Alınan (Zarif Kodlama): alt türün üst türün yerine geçebilmesi (§4, L satırı).

Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. *Transactions of the Association for Computational Linguistics, 12*, 157-173. https://aclanthology.org/2024.tacl-1.9/
- Alınan (Zarif Kodlama, Şef): uzun bağlamda modelin bilgiyi kaçırması; bu yüzden yönerge dosyaları kısa kalmalı (§0).

luoling8192. (t.y.). *software-design-philosophy-skill* [GitHub deposu]. https://github.com/luoling8192/software-design-philosophy-skill
- Alınan (Zarif Kodlama): APOSD'yi yalnız gözden geçirme için çalıştıran ayrı bir mod (§0, `denetle`).

Martin, R. C. (2017). *Clean architecture: A craftsman's guide to software structure and design*. Prentice Hall.
- Alınan (Zarif Kodlama): SOLID ilkelerinin beş maddesi (§4). Yorumları Zarif Kodlama'ya aittir.

Meyer, B. (1988). *Object-oriented software construction*. Prentice Hall.
- Alınan (Zarif Kodlama): açık/kapalı ilkesinin ilk tanımı (§4, O satırı).

multica-ai. (t.y.). *andrej-karpathy-skills* [GitHub deposu]. MIT lisansı. https://github.com/multica-ai/andrej-karpathy-skills
- Alınan (Zarif Kodlama): Karpathy'nin gözlemlerinin dört kurala çevrilmiş hali; doğrulanabilir bitiş ölçütü (§2.1, §9).

North, D. (2022). *CUPID: For joyful coding*. Dan North & Associates. https://dannorth.net/cupid-for-joyful-coding/
- Alınan (Zarif Kodlama): "Domain-based" özelliği, isimlerin işin alanındaki kavramlardan gelmesi (§6); "Idiomatic" özelliği, çevredeki kodun ve kullanılan aracın deyimine uymak (§7).

Nygard, M. (2011, 15 Kasım). *Documenting architecture decisions* [Blog yazısı]. Cognitect. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Alınan (Titiz Belgeleme): kararın gerekçesini ve bağlamını, güncel durum belgesinden ayrı ve değişmeyen bir kayıtta tutmak (§2, §6).

Nystrom, R. (2014). *Game programming patterns*. Genever Benning. https://gameprogrammingpatterns.com
- Alınan (Zarif Kodlama): kalıpları yalnız uyduğunda kullanmak (§3).

Ousterhout, J. (2018). *A philosophy of software design* (1. baskı). Yaknyam Press.
- Zarif Kodlama'nın omurgası. Metin içinde bölüm numarasıyla atıf yapılmıştır. Özet eşleme:
  - Karmaşıklık, belirtileri (Böl. 2): §1.
  - Stratejik programlama (Böl. 3, 16), iki kez tasarla (Böl. 11), önce yorum (Böl. 15), soyutlama artımları ve TDD (Böl. 19.2, 19.4): §2, §9.
  - Derin modül (Böl. 4), bilgi gizleme (Böl. 5), genel amaçlı arayüz (Böl. 6), katmanlar ve tasarım öğelerinin maliyeti (Böl. 7), karmaşıklığı aşağı itme (Böl. 8), birleştir ya da ayır (Böl. 9), açık kod (Böl. 18), yazılım akımları (Böl. 19): §3, §4.
  - Hatalar ve özel durumlar (Böl. 10): §5.
  - Yorumlar (Böl. 12, 13, 15, 16), isimler (Böl. 14): §6.
  - Tutarlılık (Böl. 17): §7.
  - Performans (Böl. 20): §8.
  - Kırmızı bayrak özeti: §10.

Ousterhout, J., & Martin, R. C. (2025). *A philosophy of software design vs Clean Code* [GitHub deposu]. https://github.com/johnousterhout/aposd-vs-clean-code
- Alınan (Zarif Kodlama): iki okulun metot uzunluğu, yorum ve TDD üzerindeki ayrışması (§4).

Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. *Communications of the ACM, 15*(12), 1053-1058. https://doi.org/10.1145/361598.361623
- Alınan (Zarif Kodlama): her modülün bir tasarım kararını saklaması (§3, §4 S satırı).

Procida, D. (t.y.). *Diátaxis: A systematic approach to technical documentation authoring*. https://diataxis.fr/
- Alınan (Titiz Belgeleme): belgeleri okurun amacına göre ayırmak; bir dosya, bir iş (§2).

Reynolds, G. (2019). *Presentation Zen: Simple ideas on presentation design and delivery* (3. baskı). Pearson.
- Alınan (Zarif Kodlama): eleyerek ulaşılan sadelik olarak kanso, "en az araçla en yüksek etki" (başlık notu).

Schluntz, E., & Zhang, B. (2024, Aralık). *Building effective agents* [Mühendislik blogu]. Anthropic. https://www.anthropic.com/engineering/building-effective-agents
- Alınan (Şef): yetiyorsa ajan yerine daha basit iş akışını seçmek; yönetici ve işçi düzenini yalnız temiz ayrılabilen işlerde kullanmak (§2).

Vincent, J. (t.y.). *Superpowers* [GitHub deposu]. MIT lisansı. https://github.com/obra/superpowers
- Alınan (Zarif Kodlama, Şef): düzeltmeden önce kök neden, tek varsayım ve tek değişiklik, üç başarısız düzeltmeden sonra durmak, taze kanıt (Zarif Kodlama §9; Şef §6, §7).

## Lisans
4.1.0 sürümünden itibaren deponun tamamı CC BY 4.0 lisanslıdır (bkz. `LICENSE`). Yazara ve bu depoya atıf yaparak, ticari amaçla da kullanabilir, uyarlayabilir ve paylaşabilirsiniz. Atıf yalnız malzemeyi paylaştığınızda ya da yayımladığınızda gerekir; L2 şablonunu kişisel kullanmak hiçbir yükümlülük doğurmaz.

Hiçbir hak geri alınmaz. 3.1.0'a kadarki sürümler (3.1.0 dahil) tamamen CC0 1.0 olarak kalır. 4.0.0 ve 4.0.1'de L1, L2 şablonları ve depo metinleri CC0 1.0 olarak kalır. O sürümlerden alınan her şey koşulsuz kullanılmaya devam eder.
