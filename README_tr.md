# Etik YZ Anayasası
[English](README.md) | **Türkçe**

Bu depo (repo/sitory), **Etik YZ Anayasası**'nı içerir: bilişsel borç biriktirmeden ve yaratıcı özerklikten vazgeçmeden yapay zekâ sistemleriyle çalışmak için insanı öne alan bir çerçeve ve işleyiş protokolü sunar. **Asimov'un Robot Yasaları** [[1]](#kaynakça) fiziksel güvenliğe yani "insan ve robot gerilimine" odaklanmıştı; bu Anayasa ise bilişsel özgürlüğe yani "bireysel egemenlik ve YZ firmalarının çıkarları arasındaki gerilime" odaklanır. Metin, YZ modellerinin çapraz sorgulanmasıyla geliştirilmiş, [ICDS 2026](https://icds.aydin.edu.tr/) [[11]](#kaynakça) sempozyumunda sunulmuş ve yinelenen testlerle geliştirilmeye devam etmektedir. İnsanı merkeze alan bu soğan yapılı sistemde L1 temel ilkeleri, L2 kişisel verileri, L3 sonrası ise skill'ler arası hiyerarşiyi yönetir.

- **L1 (Etik YZ Anayasası):** [Türkçe](L1_Ethical_AI_Constitution_tr.md) | [English](L1_Ethical_AI_Constitution_en.md)
- **L2 (Master Prompt Şablonu):** [Türkçe](L2_Master_Prompt_Template_tr.md) | [English](L2_Master_Prompt_Template_en.md)
- **L3 (Şef Modları: Liderlik):** [Türkçe: Planlayıcı Liderlik (Şef)](L3_Leading_tr.md) | [English: The Chief](L3_Leading_en.md)
- **L4 (Disiplin: Kodlama):** [Türkçe: Zarif Kodlama](L4_Coding_tr.md) | [English: Kanso Coding](L4_Coding_en.md)
- **L4 (Disiplin: Belgeleme):** [Türkçe: Titiz Belgeleme](L4_Documenting_tr.md) | [English: Meticulous Documenting](L4_Documenting_en.md)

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
Sistem en yüksek token verimi ve veri mahremiyeti için katmanlı bir yapıyla kurulmuştur. Merkeze insan iradesini koyarsak her katman genelden detaya doğru uzanan kollar gibidir. Kurallar **sert** ve **varsayılan** olarak ikiye ayrılır, çelişkiler bu iki eksende çözülür:
- **Sert Kurallar:** Çelişkide en içteki katman (L1 Anayasa) kazanır (L1 > L2 > L3 > L4 > L5). Dış (büyük numaralı) katmanlar bir ilkenin nasıl uygulanacağını belirleyebilir, ilkenin kendisini değiştiremez.
- **Varsayılanlar:** En dıştaki, yani en özel katman kazanır. Yani bir proje (L5), bir disiplinin (L4) varsayılanını sert kurallarına dokunmadan değiştirebilir.

Bu ayrım "komuta zinciri" fikrini izler: geçersiz kılınamayan az sayıda kural içte, değiştirilebilen daha geniş bir varsayılanlar kümesi dışta durur [[9]](#kaynakça).
1. **Katman 1: Anayasa (evrensel, sabit):** Kullanıcıya ya da işe göre değişmeyen tek katman. Pazarlığa kapalı etik değerleri, egemenlik protokollerini (ByzB) ve bilişsel borcu önleyen kuralları içerir. YZ'nin ilkelerini ve sınırlarını tanımlar. Herkese açıktır, evrenseldir, kişisel veri içermez.
2. **Katman 2: Master Prompt (kişisel):** Kişisel çalışma bağlamınız: kim olduğunuz, araçlarınız, sınırlarınız. Depodaki açık şablonla kendi özel sürümünüzü oluşturun ve yerelde tutun.

*L1 ve L2, düz bir sohbet penceresi dahil her YZ arayüzünde çalışır. L3 ve sonraki katmanlar klasör bazlı YZ düzenekleri için yazılmıştır: proje klasöründe çalışan, dosya okuyup düzenleyen, komut çalıştıran ve kendi işini kontrol eden araçlar (çoğu zaman kodlama ajanı denir). Sohbet penceresinde L3 yalnız yapıştırdığınız kod üzerinde danışmanlık yapabilir; projeyi göremez, doğru L4'ü seçemez, derleyip doğrulayamaz.*

3. **Katman 3: Modlar (oturum nasıl yürür):** Bir oturum en çok bir modda çalışır. İş gerektirmiyorsa L3 atlanır (küçük iş doğrudan L4 disiplinine gider):
   - *Şef* (`/yonet` / `/lead`): bölmenin değip değmeyeceğine karar verir, işi birbiriyle çakışmayan en çok 4 pakete ayırır, alt oturumları yönetir ve sonucu bağımsız olarak doğrular. Şef, yönettiği her disiplinin yalnız kontrol listesini okur; işçiler ihtiyaç duydukları kuralları brief'lerinde alır.
   - Kişisel modlar da olabilir (örneğin günlük planlama modu); bunlar kullanıcının kendi notlarında durur ve yayımlanmaz.
4. **Katman 4: Disiplinler (ne tür iş):** Tek bir iş türünün çalışma kuralları. Bir oturumda birden fazla disiplin kullanılabilir. Disiplinin dalları (bir oyun motoru, bir dil, bir tasarım alanı) yalnız gerektiğinde açılır: küçük ve herkese açık dal bir alt başlıktır, daha büyük ya da kişisel olan dal disiplinin adını taşıyan ayrı bir dosyadır.
   - *Zarif Kodlama* (`/kodla` / `/code`): yazılım tasarımı, modülerlik ve test disiplini. Unreal, Unity, Web gibi alt dallar henüz yayımlanmadı.
   - *Titiz Belgeleme* (`/dosyala` / `/docs`): yaşayan Tasarım Belgeleri, tek sorumluluklu proje dosyaları (`_L5.0`–`_L5.5`) ve damıtma.
5. **Katman 5: Proje Notları (yalnız yerel, `_L5.0`–`_L5.5`):** Dikey yetki L5'te biter. L5'in içinde tek bir projenin notları, her biri tek işe yarayan ayrı dosyalar arasında yatay bir iş bölümü kurar (hiçbiri yayımlanmaz):
   - `_L5.0_<Proje>.md` (**Operasyon Kapısı**): komutlar, yollar, yayın ve okuma kuralları. Oturum başında tamamı okunur (≤ 50 satır).
   - `_L5.1_<Proje>_DD.md` (**Tasarım Belgesi**): yalnız şu an geçerli olan; tarihçe ve gerekçe yok. Oturum başında yalnız baş kısmı (`Özet`, `Açık işler`, `Korunacaklar`, ≤ 60 satır) okunur, gerisi kimlik numarasıyla (`grep`) bulunur.
   - `_L5.2_<Proje>_Todo.md` (**Yapılacaklar**): karara bağlanmamış fikirler ve açık sorular.
   - `_L5.3_<Proje>_Tech.md` (**Teknik**, isteğe bağlı): kodu sıfırdan yeniden kurmak için mimari rehberi.
   - `_L5.4_<Proje>_Data.md` (**Veri**, isteğe bağlı): ayar sayıları ve tablolar, her değer için tek kaynak.
   - `_L5.5_<Proje>_Release_Notes.md` (**Sürüm Notları**): tarihler, gerekçeler, vazgeçilen denemeler ve test kayıtları, en yenisi üstte.

   Bu notları proje klasörünün dışında tutuyorsanız (örneğin depo YZ dosyalarından arınmış kalsın diye bir not kasasında), YZ klasöre bakarak onları bulamaz. Bunu küçük bir **Proje Tablosu** çözer: her proje için bir satır, çalışma klasörünü `_L5.0` notuna ve okuma kuralına bağlar. Diğer bütün dosyalar bu tabloyu gösterir, böylece yeni proje tek yere eklenir.

Bu katmanları birleştirerek genel amaçlı bir YZ'yi, teknik ortamına hâkim olurken bilişsel sınırlarına saygı duyan, yüksek performanslı ve uzmanlaşmış bir araca dönüştürürsünüz.

### Katmanların Sebebi: Tokenomi
**Tokenomi** (Tokenomy), bir YZ sisteminin en küçük işlem birimi olan token'ların en verimli şekilde yönetimini karşılar. Tokenomi bir tasarım disiplinidir. Yüklenen ya da üretilen her token, yerini hak etmek zorundadır. Tokenomi kavramı burada yeni bir anlamda kullanılır. Kripto token'larının tasarımına verilen ad olan *tokenomics* ya da LLM token'larının fiyatını, bütçesini ve pazarını inceleyen *token economics* [[10]](#kaynakça) değildir. Tokenominin sorusu şudur: "Bu yönergelerdeki hangi token'ları çıkarırsak sistem aynı şekilde çalışır?" **Tokenomi Testi**'nde oturumda yüklenen her satır için "silinse YZ'nin davranışı değişir mi?" diye bakılır.

Katmanlı yapı ise görev odaklı bir sistemdir. Sık kullanılan temel token'ları iç katmanlara koymak ve daha nadir kullanılan özelleştirilmiş token'ları gerektiğinde çağırmak için böyle bir yapı kurulmuştur. YZ'nin okuduğu her kural token harcar ve uzun yönerge dosyalarına kısa olanlardan daha az uyulur [[7]](#kaynakça)[[8]](#kaynakça). Katmanlar, bir oturum yalnız işinin gerektirdiğini yüklesin diye vardır:
- L1 ve L2 oturumda bir kez yüklenir.
- Büyük işlerde en başta L3 modu (Şef) yüklenir, küçük işte hiç yüklenmez. Her L4 disiplini tek satırlık bir **Şef zili** taşır: iş sayılabilir sınırları (4'ten çok dosya, 30 araç çağrısı ya da 3.000 satır okuma) aşınca Şef'e geçmeyi önerir, böylece L3 yüklenmeden bekler. Her L4 disiplini yalnız dallarına kadar okunur; yalnız projeye uyan dal (dosyalarından anlaşılır) açılır. Şef oturumu yalnız yönettiği disiplinlerin kontrol listelerini okur. Dar paketlerde işçiler hiçbir katman dosyası okumaz: ihtiyaç duydukları 2-3 kural brief'lerinde yazılıdır.
- Oturum, L5'ten yalnız `_L5.0` operasyon kapısını (≤ 50 satır) ve `_L5.1`'in baş kısmını (`Özet`, `Açık işler`, `Korunacaklar`, ≤ 60 satır) okur. Sürüm Notları (`_L5.5`), Teknik (`_L5.3`), Veri (`_L5.4`) ve DD'nin gerisi yalnız gerektiğinde kimlik ya da başlıkla açılır.
- Tokenomi açısından L1, L3 ve L4'ün tam kaynakçası, prompt dosyalarında değil, README'de durur; yüklenen her yönerge böylece hafif kalmış olur. Örneğin yazarın kurulumunda, bir oyun motoru projesindeki kodlama oturumu yaklaşık 20 bin token yükler. Bütün katman dosyalarını birden yüklemek yaklaşık 47 bin token tutardı (tahmin, token başına yaklaşık 3 bayt).

### Mimari ve Token Akışı

```mermaid
flowchart TB
  subgraph VERTICAL["DİKEY YETKİ HİYERARŞİSİ (Sert kurallar: L1 > L2 > L3 > L4 > L5 · Varsayılanlar: en özel kazanır)"]
    direction TB
    L1["<b>L1 · Etik YZ Anayasası</b><br/>Evrensel ve sabit · ByzB döngüsü · Bilişsel borcu önleme"]
    L2["<b>L2 · Master Prompt</b><br/>Kişisel bağlam · Araçlar"]
    L3["<b>L3 · Mod</b> (en çok bir, isteğe bağlı)<br/>/yonet Şef · kişisel modlar"]

    subgraph L4_GROUP["<b>L4 · Disiplinler</b> (dallar gerekince açılır)"]
      direction LR
      L4A["<b>/kodla</b><br/>Zarif Kodlama<br/>Planlanan dallar: Unreal · Unity · Web"]
      L4B["<b>/dosyala</b><br/>Titiz Belgeleme"]
    end

    L1 --> L2 --> L3 --> L4_GROUP
    L2 -.->|"küçük iş, mod yok"| L4_GROUP
  end

  subgraph HORIZONTAL["L5 · PROJE TAKIMI (Yatay iş bölümü: her dosyada tek yetki)"]
    direction TB

    subgraph SESSION_START["OTURUM BAŞINDA YÜKLENİR (Sabit token bütçesi)"]
      direction LR
      L50["<b>_L5.0_&lt;Proje&gt;.md</b><br/><i>Operasyon Kapısı</i><br/>Komutlar, yollar, yayın, okuma kuralı<br/>(Tamamı okunur · ≤ 50 satır)"]
      L51_HEAD["<b>_L5.1_&lt;Proje&gt;_DD.md (Baş)</b><br/><i>Özet + Açık işler + Korunacaklar</i><br/>(≤ 60 satır)"]
    end

    subgraph ON_DEMAND["GEREKİNCE AÇILIR (Oturum başında 0 token)"]
      direction LR
      L51_BODY["<b>_L5.1_&lt;Proje&gt;_DD.md (Gövde)</b><br/>Güncel kurallar, arayüz, metin (≤ 25 KB)<br/><i>Kimlikle grep: F-xx, UI-xx, M-xx</i>"]
      L52["<b>_L5.2_&lt;Proje&gt;_Todo.md</b><br/>Kararsız fikirler ve sorular"]
      L53["<b>_L5.3_&lt;Proje&gt;_Tech.md</b><br/>Mimari ve yeniden kurma rehberi (isteğe bağlı)"]
      L54["<b>_L5.4_&lt;Proje&gt;_Data.md</b><br/>Ayar değerleri ve tablolar (isteğe bağlı)"]
      L55["<b>_L5.5_&lt;Proje&gt;_Release_Notes.md</b><br/>Tarihler, gerekçeler, denemeler, testler"]
    end

    L50 --> L51_HEAD
    L50 -.->|"kimlikle grep"| L51_BODY
    L50 -.->|"iş seç"| L52
    L50 -.->|"kod yapısı"| L53
    L50 -.->|"veri kontrolü"| L54
    L50 -.->|"tarihçe / neden"| L55
    L52 ==>|"karar verilince"| L51_HEAD
    L55 ==>|"güncel sonucu damıt"| L51_BODY
  end

  L4_GROUP --> L50
```

### Zarif Kodlama, Titiz Belgeleme, Planlayıcı Liderlik Becerileri Üzerine
*Zarif Kodlama (Kanso Coding, L4 [[6]](#kaynakça))* yönergesi, koddaki karmaşıklığı azaltıp okunaklı bir yapıyı hedefler. Diğer yönergeler adını doğrudan işleyiş disiplininden alır: *Titiz Belgeleme* (*Meticulous Documenting*, L4) yaşayan tasarım belgelerini veri kaybetmeden kısa ve temiz tutar; *Planlayıcı Liderlik / Şef* (*The Chief*, L3) koda doğrudan dokunmadan alt oturumları yönetir, her diff'i ve testi doğrular. Dışarıdan alınan her fikre metin içinde atıf yapılır ve [kaynakçada](#kaynakça) yer verilir.

## Klasör Temelli Kullanım için Detaylı Kurulum
Bu bölüm klasör bazlı bir YZ aracında bütün katmanları kurmak içindir.

### Elle Kurulum
1. Bu depoyu indirin ya da sürüm sayfasından tek dilli paketi seçin: yalnız Türkçe dosyalar için TR, en düşük token maliyeti için yalnız İngilizce dosyaları içeren EN paketi.
2. L2 şablonunu kopyalayın, doldurun ve gizli tutun; herkese açık bir depoya koymayın.
3. Herkese açık dosyaları (L1, L3, L4) yerinde bırakın. Kurallarını notlarınıza kopyalamayın ki bir kural tek yerde değişsin.
4. Aracınızın komut ya da beceri klasöründe her mod ve disiplin için bir komut oluşturun (örneğin `/yonet`, `/kodla`, `/dosyala`). Her komut, hangi dosyanın hangi bölümlerinin okunacağını söyleyen kısa bir açılış notudur; adımlar her yönergenin §0 bölümündedir.
5. Her proje için bir `_L5.0_<Proje>.md` operasyon notu yazın (≤ 50 satır). Notlarınız proje klasörlerinin dışındaysa her çalışma klasörünü notuna bağlayan bir Proje Tablosu ekleyin.
6. Bir komutla oturum açın ve YZ'nin tek satırlık yükleme raporuyla yanıt verdiğini kontrol edin.

### Kurulumu YZ'ye Yaptırın
Bunu klasör bazlı YZ aracınıza yapıştırın:
```text
https://github.com/ozthealem/Ethical-AI-Constitution adresindeki Etik YZ Anayasası katmanlarını benim için kur.
1. Hangi araç olduğunu ve komut ya da beceri dosyalarının nerede durduğunu söyle. Henüz hiçbir şeyi değiştirme.
2. Depoyu benim seçeceğim bir klasöre indir. Kural metnini başka hiçbir yere kopyalama.
3. L2_Master_Prompt_Template_tr.md dosyasını benim seçeceğim gizli bir yere kopyala ve bana sorular sorarak doldurmama yardım et. Onu asla herkese açık bir depoya koyma.
4. /yonet, /kodla ve /dosyala için birer kısa komut dosyası oluştur. Her biri depodaki Türkçe dosyayı göstersin ve YZ'ye, zaten yüklediklerini atlayarak o dosyanın §0 yükleme adımlarını izlemesini söylesin.
5. Hangi projeler üzerinde çalıştığımı sor ve L4_Documenting_tr.md dosyasının ekindeki kural bloğunu kullanarak her biri için bir _L5.0_<Proje>.md notu taslağı hazırla.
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
├── L3_Leading_en.md                   # Katman 3 modu: The Chief yönergeleri (İngilizce)
├── L3_Leading_tr.md                   # Katman 3 modu: Planlayıcı Liderlik (Şef) yönergeleri (Türkçe)
├── L4_Coding_en.md                    # Katman 4 disiplini: Kanso Coding yönergeleri (İngilizce)
├── L4_Coding_tr.md                    # Katman 4 disiplini: Zarif Kodlama yönergeleri (Türkçe)
├── L4_Documenting_en.md               # Katman 4 disiplini: Meticulous Documenting yönergeleri (İngilizce)
├── L4_Documenting_tr.md               # Katman 4 disiplini: Titiz Belgeleme yönergeleri (Türkçe)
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
- Altunoglu, O. S. (2026). _Ethical AI Constitution: A Framework for Human Sovereignty (Version 4.1.0)_. [Computer software]. https://doi.org/10.5281/zenodo.18685627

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
9. OpenAI. (2025). _Model Spec_. https://openai.com/spec (komuta zinciri: değiştirilebilen varsayılanların üstünde az sayıda sert kural).
10. Chen, Y., Chen, J., He, C., Li, Y., Ji, Y., Wu, Y., Yang, D., Diao, L., Shou, L., Zhang, H., Li, H., & Chen, G. (2026). _Token economics for LLM agents: A dual-view study from computing and economics_ [Ön baskı]. arXiv. https://arxiv.org/abs/2605.09104
11. Altunoğlu, Ö. S. (2026). Daha etik ve beyin dostu bir yapay zekâ kullanımı mümkün mü? D. Akbulut (Ed.), _IV. Uluslararası İletişim Dijitalleşme ve Toplum Sempozyumu tam metin kitabı_ içinde (s. 380-397). İstanbul Aydın Üniversitesi İletişim Fakültesi. https://doi.org/10.5281/zenodo.25046765

### L3 ve L4 Yönergelerinin Kaynakları (APA 7)
Bağlam yükü az kalsın diye L3 ve L4 dosyalarından buraya taşındı. Her kaynağın altında ondan alınan fikir ve onu kullanan yönerge yazılıdır.

Acton, M. (2014, Eylül). *Data-oriented design and C++* [Konferans sunumu]. CppCon 2014, Bellevue, WA, ABD.
- Alınan (Zarif Kodlama): her karede çalışan kodda veriyi önce düşünmek (§8).

Altunoglu, O. S. (2026). *Ethical AI Constitution: A Framework for Human Sovereignty* (Sürüm 4.1.0). Zenodo. https://doi.org/10.5281/zenodo.18685627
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
