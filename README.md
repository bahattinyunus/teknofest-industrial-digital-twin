> *“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”*  
> — **Bediüzzaman Said Nursî**

<!-- TEKNOFEST-README-HEADER: v1 -->
<a id="ust"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg" />
  <img alt="Teknofest Industrial Digital Twin banner" src="./docs/assets/banner-dark.svg" width="100%" />
</picture>

<h1>Teknofest Industrial Digital Twin</h1>

<p><strong>TEKNOFEST 2026 için geliştirilen açık mühendislik projesi.</strong></p>

<p>
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-E30A17?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/README-TECHNICAL-0B192C?style=for-the-badge" alt="Technical README" />
  <a href="https://github.com/bahattinyunus/teknofest-industrial-digital-twin/commits/main"><img src="https://img.shields.io/github/last-commit/bahattinyunus/teknofest-industrial-digital-twin?style=for-the-badge&color=06B6D4&label=SON%20COMMIT" alt="Son commit" /></a>
</p>

<p>
  <a href="#proje-ozeti"><strong>Özet</strong></a> •
  <a href="#mimari-ve-teknik-kapsam"><strong>Mimari</strong></a> •
  <a href="#dogrulama-ve-metrikler"><strong>Metrikler</strong></a> •
  <a href="#kurulum-ve-calistirma"><strong>Kurulum</strong></a> •
  <a href="#guvenli-kullanim"><strong>Güvenlik</strong></a>
</p>

</div>

---

<a id="proje-ozeti"></a>
## Proje Özeti

> [!IMPORTANT]
> **Yarışma bağlamı:** TEKNOFEST 2026
> **Depo:** [`bahattinyunus/teknofest-industrial-digital-twin`](https://github.com/bahattinyunus/teknofest-industrial-digital-twin)
> **Kapsam:** Bu README, teknik hakemin ilk incelemesinde projenin amacı, çalıştırılabilirliği ve doğrulama durumunu hızlıca değerlendirebilmesi için standardize edilmiştir.

﻿<!-- TEKNOFEST-REPOSITORY-NAME:START -->.

> **Kaynak içerik:** Aşağıdaki özgün dokümantasyon, proje ayrıntılarının asıl kaynağıdır. Bu üst bölüm yalnızca ortak TEKNOFEST sunum standardını sağlar; proje metrikleri ve iddiaları mevcut içerikteki kanıtlarla birlikte değerlendirilmelidir.

<a id="mimari-ve-teknik-kapsam"></a>
## Mimari ve Teknik Kapsam

Bu depodaki modüller, çalışma akışları ve sistem sınırları için aşağıdaki özgün README bölümlerine bakın. Yeni teknik iddialar eklenmemiş; proje sahibinin mevcut dokümantasyonu korunmuştur.

```mermaid
flowchart LR
    A[Veri / Sensör / Girdi] --> B[İşleme ve Karar Katmanı]
    B --> C[Çıktı / Kontrol / Görselleştirme]
    C --> D[Loglama ve Doğrulama]
    D -. geri besleme .-> B
    classDef input fill:#0B192C,stroke:#06B6D4,color:#F8FAFC
    classDef core fill:#1E293B,stroke:#E30A17,color:#F8FAFC
    classDef output fill:#0F172A,stroke:#10B981,color:#F8FAFC
    class A input
    class B core
    class C,D output
```

<a id="dogrulama-ve-metrikler"></a>
## Doğrulama ve Metrikler

> [!NOTE]
> Metrik değerleri, test koşulları veya saha sonuçları bu otomatik üst bölümde uydurulmamıştır. Projeye özgü ölçümler aşağıdaki özgün dokümantasyonda mevcutsa oradan alınmalıdır; yoksa gerçek test sonuçlarıyla güncellenmelidir.

| Kontrol alanı | Beklenen kanıt | Durum |
| :--- | :--- | :---: |
| Kurulum | Bağımlılıklar ve çalıştırma komutu | README aşağıda |
| Test / simülasyon | Tekrarlanabilir test veya demo adımı | Projeye göre |
| Performans | Donanım, veri seti ve ölçüm yöntemiyle birlikte metrik | Projeye göre |
| Güvenilirlik | Hata senaryosu, log ve geri kazanım davranışı | Projeye göre |

<a id="kurulum-ve-calistirma"></a>
## Kurulum ve Çalıştırma

Projenin gerçek kurulum, kullanım ve test komutları özgün README içeriğinde aşağıda korunmuştur. Donanım veya hareketli aktüatör içeren projelerde ilk denemeleri simülasyon, kuru çalışma veya güvenli test düzeneğinde yapın.

<a id="guvenli-kullanim"></a>
## Güvenli Kullanım

> [!WARNING]
> Uçuş, roket, sualtı, otonom araç, yüksek gerilim, tıbbi veya siber güvenlik bağlamındaki bileşenleri yalnızca yetkili ekip, uygun test ortamı ve ilgili mevzuata uygun prosedürlerle çalıştırın. Gerçek sistemde denemeden önce simülasyon/kuru çalışma ve geri dönüş planı kullanın.

---

﻿<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-sanayi-dijital-teknolojiler-yerliikiz`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->

瀼愠楬湧∽散瑮牥㸢 㰠⁡牨晥∽瑨灴㩳⼯睷⹷整湫景獥⹴牯⽧㸢 †㰠浩⁧牳㵣栢瑴獰⼺椯杭献楨汥獤椮⽯慢杤⽥䕔之䙏卅彔剐䩏䍅ⵔ剁呁䑟乙䵁䍉ⵓ䈰䐳ㄹ猿祴敬昽牯琭敨戭摡敧•污㵴吢䭅低䕆呓倠潲敪瑣戠⁹牁瑡䐠湹浡捩≳⼠ਾ†⼼㹡㰊瀯ਾ붿뿯⎽ 㴀뿯붿뿯྽뿯₽匀䬀夀䜀唀䄀刀䐀 䄀䴀刀ⴀ伀匀ഀ਀⌀⌀⌀ 䄀甀琀漀渀漀洀漀甀猀 䴀漀戀椀氀攀 刀漀戀漀琀 伀瀀攀爀愀琀椀渀最 匀礀猀琀攀洀 簀 吀攀欀渀漀昀攀猀琀 ㈀　㈀㘀ഀ਀ഀ਀℀嬀匀琀愀琀甀猀崀⠀栀琀琀瀀猀㨀⼀⼀椀洀最⸀猀栀椀攀氀搀猀⸀椀漀⼀戀愀搀最攀⼀匀琀愀琀甀猀ⴀ䈀攀琀愀ⴀ挀礀愀渀㼀猀琀礀氀攀㴀昀漀爀ⴀ琀栀攀ⴀ戀愀搀最攀⤀ഀ਀℀嬀䰀椀挀攀渀猀攀崀⠀栀琀琀瀀猀㨀⼀⼀椀洀最⸀猀栀椀攀氀搀猀⸀椀漀⼀戀愀搀最攀⼀䰀椀挀攀渀猀攀ⴀ䴀䤀吀ⴀ戀氀甀攀㼀猀琀礀氀攀㴀昀漀爀ⴀ琀栀攀ⴀ戀愀搀最攀⤀ഀ਀℀嬀吀攀挀栀崀⠀栀琀琀瀀猀㨀⼀⼀椀洀最⸀猀栀椀攀氀搀猀⸀椀漀⼀戀愀搀最攀⼀吀攀挀栀ⴀ䘀愀猀琀䄀倀䤀─㈀　─㜀䌀─㈀　圀攀戀匀漀挀欀攀琀─㈀　─㜀䌀─㈀　䌀栀愀爀琀⸀樀猀ⴀ最爀攀攀渀㼀猀琀礀氀攀㴀昀漀爀ⴀ琀栀攀ⴀ戀愀搀最攀⤀ഀ਀ഀ਀⨀⨀匀䬀夀䜀唀䄀刀䐀 䄀䴀刀ⴀ伀匀⨀⨀ 椀猀 愀 栀椀最栀ⴀ瀀攀爀昀漀爀洀愀渀挀攀Ⰰ 爀攀愀氀ⴀ琀椀洀攀 挀漀洀洀愀渀搀 愀渀搀 挀漀渀琀爀漀氀 椀渀琀攀爀昀愀挀攀 搀攀猀椀最渀攀搀 昀漀爀 䄀甀琀漀渀漀洀漀甀猀 䴀漀戀椀氀攀 刀漀戀漀琀猀 ⠀䄀䴀刀猀⤀ 椀渀 椀渀搀甀猀琀爀椀愀氀 攀渀瘀椀爀漀渀洀攀渀琀猀⸀ 䤀渀椀琀椀愀氀氀礀 搀攀瘀攀氀漀瀀攀搀 昀漀爀 琀栀攀 ⨀⨀吀攀欀渀漀昀攀猀琀 ∀䐀椀最椀琀愀氀 吀攀挀栀渀漀氀漀最椀攀猀 椀渀 䤀渀搀甀猀琀爀礀∀⨀⨀ 挀漀洀瀀攀琀椀琀椀漀渀Ⰰ 琀栀椀猀 猀礀猀琀攀洀 瀀爀漀瘀椀搀攀猀 愀 搀椀最椀琀愀氀 琀眀椀渀 爀攀瀀爀攀猀攀渀琀愀琀椀漀渀Ⰰ 爀攀愀氀ⴀ琀椀洀攀 琀攀氀攀洀攀琀爀礀 愀渀愀氀礀琀椀挀猀Ⰰ 愀渀搀 瀀爀攀挀椀猀椀漀渀 渀愀瘀椀最愀琀椀漀渀 挀漀渀琀爀漀氀⸀ഀ਀ഀ਀ⴀⴀⴀഀ਀ഀ਀⌀⌀ 㴀胘뿯₽䬀攀礀 䘀攀愀琀甀爀攀猀ഀ਀ഀ਀ⴀ ⨀⨀㴀軘뿯₽䜀氀愀猀猀洀漀爀瀀栀椀猀洀 䐀愀猀栀戀漀愀爀搀⨀⨀㨀 䄀 猀琀甀渀渀椀渀最Ⰰ 瀀爀攀洀椀甀洀 唀䤀 搀攀猀椀最渀攀搀 昀漀爀 洀愀砀椀洀甀洀 猀椀琀甀愀琀椀漀渀愀氀 愀眀愀爀攀渀攀猀猀⸀ഀ਀ⴀ ⨀⨀㴀鯘뿯₽䘀氀攀攀琀 䴀愀渀愀最攀洀攀渀琀⨀⨀㨀 䌀漀漀爀搀椀渀愀琀椀漀渀 愀渀搀 爀攀愀氀ⴀ琀椀洀攀 洀漀渀椀琀漀爀椀渀最 昀漀爀 洀甀氀琀椀瀀氀攀 䄀䴀刀猀 ⠀匀䬀夀䜀唀䄀刀䐀ⴀ　㄀Ⰰ 　㈀Ⰰ 攀琀挀⸀⤀⸀ഀ਀ⴀ ⨀⨀㴀뿯붿뿯₽刀攀愀氀ⴀ琀椀洀攀 䄀渀愀氀礀琀椀挀猀⨀⨀㨀 䰀椀瘀攀 琀攀氀攀洀攀琀爀礀 琀爀愀挀欀椀渀最 眀椀琀栀 䌀栀愀爀琀⸀樀猀 椀渀琀攀最爀愀琀椀漀渀⸀ഀ਀ⴀ ⨀⨀㸀뿯붿뿯₽㌀䐀 䐀椀最椀琀愀氀 吀眀椀渀⨀⨀㨀 倀攀爀猀瀀攀挀琀椀瘀攀ⴀ挀漀爀爀攀挀琀 ㌀䐀 瘀椀猀甀愀氀椀稀愀琀椀漀渀 洀漀搀攀 甀猀椀渀最 吀栀爀攀攀⸀樀猀⸀ഀ਀ⴀ ⨀⨀㴀뿯붿뿯྽뿯₽倀攀爀猀椀猀琀攀渀琀 䰀漀最最椀渀最⨀⨀㨀 䤀渀琀攀最爀愀琀攀搀 匀儀䰀椀琀攀 搀愀琀愀戀愀猀攀 琀漀 猀琀漀爀攀 愀渀搀 愀渀愀氀礀稀攀 洀椀猀猀椀漀渀 栀椀猀琀漀爀礀⸀ഀ਀ⴀ ⨀⨀㸀뿯붿뿯₽䄀搀瘀愀渀挀攀搀 䐀椀愀最渀漀猀琀椀挀猀⨀⨀㨀 刀攀愀氀ⴀ琀椀洀攀 愀渀漀洀愀氀礀 搀攀琀攀挀琀椀漀渀 攀渀最椀渀攀 眀椀琀栀 瘀椀猀甀愀氀 愀氀攀爀琀猀⸀ഀ਀ⴀ ⨀⨀㴀뿯붿뿯྽뿯₽倀愀琀栀 嘀椀猀甀愀氀椀稀愀琀椀漀渀⨀⨀㨀 搀礀渀愀洀椀挀 䄀⨀ 瀀愀琀栀 戀爀攀愀搀挀爀甀洀戀猀 漀渀 琀栀攀 渀愀瘀椀最愀琀椀漀渀 洀愀瀀⸀ഀ਀ഀ਀ⴀⴀⴀഀ਀ഀ਀⌀⌀ 㴀뿯붿뿯྽뿯₽吀攀挀栀渀椀挀愀氀 匀琀愀挀欀ഀ਀ഀ਀ⴀ ⨀⨀䈀愀挀欀攀渀搀⨀⨀㨀 倀礀琀栀漀渀 ㌀⸀㄀　⬀Ⰰ 䘀愀猀琀䄀倀䤀 ⠀䄀猀礀渀挀栀爀漀渀漀甀猀 圀攀戀 匀攀爀瘀攀爀⤀ഀ਀ⴀ ⨀⨀刀攀愀氀ⴀ琀椀洀攀⨀⨀㨀 圀攀戀匀漀挀欀攀琀 ⠀䈀椀ⴀ搀椀爀攀挀琀椀漀渀愀氀 琀攀氀攀洀攀琀爀礀 猀琀爀攀愀洀⤀ഀ਀ⴀ ⨀⨀䘀爀漀渀琀攀渀搀⨀⨀㨀 䠀吀䴀䰀㔀Ⰰ 嘀愀渀椀氀氀愀 䌀匀匀 ⠀䴀漀搀攀爀渀 䜀氀愀猀猀洀漀爀瀀栀椀猀洀⤀Ⰰ 䨀愀瘀愀匀挀爀椀瀀琀 ⠀䔀匀㘀⬀⤀ഀ਀ⴀ ⨀⨀嘀椀猀甀愀氀椀稀愀琀椀漀渀⨀⨀㨀 吀栀爀攀攀⸀樀猀 ⠀㌀䐀⤀Ⰰ 䌀栀愀爀琀⸀樀猀 ⠀䌀栀愀爀琀猀⤀ ☀ 䠀吀䴀䰀㔀 䌀愀渀瘀愀猀 䄀倀䤀ഀ਀ⴀ ⨀⨀䐀攀瘀伀瀀猀⨀⨀㨀 䜀椀琀䠀甀戀 䄀挀琀椀漀渀猀 ⠀䌀䤀⤀Ⰰ 䐀漀挀欀攀爀 猀甀瀀瀀漀爀琀ഀ਀ഀ਀ⴀⴀⴀഀ਀ഀ਀⌀⌀ 㴀ꛘ뿯₽䜀攀琀琀椀渀最 匀琀愀爀琀攀搀ഀ਀ഀ਀⌀⌀⌀ 倀爀攀爀攀焀甀椀猀椀琀攀猀ഀ਀ⴀ 倀礀琀栀漀渀 ㌀⸀㄀　 漀爀 栀椀最栀攀爀ഀ਀ⴀ 䜀椀琀ഀ਀ഀ਀⌀⌀⌀ 䤀渀猀琀愀氀氀愀琀椀漀渀ഀ਀㄀⸀ 䌀氀漀渀攀 琀栀攀 爀攀瀀漀猀椀琀漀爀礀㨀ഀ਀   怀怀怀戀愀猀栀ഀ਀   最椀琀 挀氀漀渀攀 栀琀琀瀀猀㨀⼀⼀最椀琀栀甀戀⸀挀漀洀⼀戀愀栀愀琀琀椀渀礀甀渀甀猀⼀琀攀欀渀漀昀攀猀琀开猀愀渀愀礀椀搀攀开搀椀樀椀琀愀氀开琀攀欀渀漀氀漀樀椀氀攀爀⸀最椀琀ഀ਀   挀搀 琀攀欀渀漀昀攀猀琀开猀愀渀愀礀椀搀攀开搀椀樀椀琀愀氀开琀攀欀渀漀氀漀樀椀氀攀爀ഀ਀   怀怀怀ഀ਀ഀ਀㈀⸀ 䤀渀猀琀愀氀氀 搀攀瀀攀渀搀攀渀挀椀攀猀㨀ഀ਀   怀怀怀戀愀猀栀ഀ਀   瀀椀瀀 椀渀猀琀愀氀氀 ⴀ爀 爀攀焀甀椀爀攀洀攀渀琀猀⸀琀砀琀ഀ਀   怀怀怀ഀ਀ഀ਀㌀⸀ 䰀愀甀渀挀栀 琀栀攀 䴀椀猀猀椀漀渀 䌀漀渀琀爀漀氀㨀ഀ਀   怀怀怀戀愀猀栀ഀ਀   瀀礀琀栀漀渀 猀爀挀⼀洀愀椀渀⸀瀀礀ഀ਀   怀怀怀ഀ਀   ⨀䄀挀挀攀猀猀 琀栀攀 搀愀猀栀戀漀愀爀搀 愀琀 怀栀琀琀瀀㨀⼀⼀氀漀挀愀氀栀漀猀琀㨀㠀　　　怀⨀ഀ਀ഀ਀ⴀⴀⴀഀ਀ഀ਀⌀⌀ 㴀뿯붿뿯₽䄀爀挀栀椀琀攀挀琀甀爀攀ഀ਀ഀ਀匀欀礀䜀甀愀爀搀 甀猀攀猀 愀 洀漀搀攀爀渀 ⨀⨀䐀椀最椀琀愀氀 吀眀椀渀⨀⨀ 愀爀挀栀椀琀攀挀琀甀爀攀⸀ 吀栀攀 戀愀挀欀攀渀搀 洀愀椀渀琀愀椀渀猀 琀栀攀 猀琀愀琀攀 漀昀 琀栀攀 瀀栀礀猀椀挀愀氀 爀漀戀漀琀 ⠀猀椀洀甀氀愀琀攀搀⤀Ⰰ 眀栀椀挀栀 椀猀 洀椀爀爀漀爀攀搀 琀漀 琀栀攀 昀爀漀渀琀攀渀搀 瘀椀愀 愀 氀漀眀ⴀ氀愀琀攀渀挀礀 圀攀戀匀漀挀欀攀琀 挀漀渀渀攀挀琀椀漀渀⸀ഀ਀ഀ਀䘀漀爀 搀攀攀瀀攀爀 琀攀挀栀渀椀挀愀氀 搀攀琀愀椀氀猀Ⰰ 猀攀攀 嬀䄀刀䌀䠀䤀吀䔀䌀吀唀刀䔀⸀洀搀崀⠀搀漀挀猀⼀䄀刀䌀䠀䤀吀䔀䌀吀唀刀䔀⸀洀搀⤀⸀ഀ਀ഀ਀ⴀⴀⴀഀ਀ഀ਀⌀⌀ 㸀뿯ᶽ뿯₽䌀漀渀琀爀椀戀甀琀椀渀最ഀ਀ഀ਀䌀漀渀琀爀椀戀甀琀椀漀渀猀 愀爀攀 眀攀氀挀漀洀攀℀ 倀氀攀愀猀攀 爀攀愀搀 嬀䌀伀一吀刀䤀䈀唀吀䤀一䜀⸀洀搀崀⠀䌀伀一吀刀䤀䈀唀吀䤀一䜀⸀洀搀⤀ 昀漀爀 搀攀琀愀椀氀猀 漀渀 漀甀爀 挀漀搀攀 漀昀 挀漀渀搀甀挀琀 愀渀搀 琀栀攀 瀀爀漀挀攀猀猀 昀漀爀 猀甀戀洀椀琀琀椀渀最 瀀甀氀氀 爀攀焀甀攀猀琀猀⸀ഀ਀ഀ਀⌀⌀ 㴀뿯붿뿯₽䰀椀挀攀渀猀攀ഀ਀ഀ਀吀栀椀猀 瀀爀漀樀攀挀琀 椀猀 氀椀挀攀渀猀攀搀 甀渀搀攀爀 琀栀攀 䴀䤀吀 䰀椀挀攀渀猀攀 ⴀ 猀攀攀 琀栀攀 嬀䰀䤀䌀䔀一匀䔀崀⠀䰀䤀䌀䔀一匀䔀⤀ 昀椀氀攀 昀漀爀 搀攀琀愀椀氀猀⸀ഀ਀ഀ਀ⴀⴀⴀഀ਀ഀ਀㰀瀀 愀氀椀最渀㴀∀挀攀渀琀攀爀∀㸀ഀ਀  㰀椀㸀䐀攀瘀攀氀漀瀀攀搀 眀椀琀栀 搀༧뿯₽昀漀爀 琀栀攀 䄀䤀 䔀爀愀 吀攀挀栀渀椀挀椀愀渀猀㰀⼀椀㸀ഀ਀㰀⼀瀀㸀਀瀼愠楬湧∽散瑮牥㸢 㰠浩⁧牳㵣栢瑴獰⼺椯杭献楨汥獤椮⽯慢杤⽥䕔之䙏卅ⵔ〲㘲〭㍂㥄㼱瑳汹㵥潦⵲桴ⵥ慢杤♥潬潧潃潬㵲桷瑩≥愠瑬∽䕔之䙏卅⁔〲㘲•㸯 㰠浩⁧牳㵣栢瑴獰⼺椯杭献楨汥獤椮⽯慢杤⽥剁呁䑟乙䵁䍉ⵓ久䥇䕎剅义ⵇㄱ㠱㜲猿祴敬昽牯琭敨戭摡敧•污㵴䄢慲⁴祄慮業獣䔠杮湩敥楲杮•㸯㰊瀯ਾ㰊㍨愠楬湧∽散瑮牥㸢䕔之䙏卅⁔牐橯獥㱩栯㸳ਊ瀼愠楬湧∽散瑮牥㸢 㰠瑳潲杮쐾溰癯獡潹⁮럂䴠볃敨摮獩楬⁫럂䜠汥捥쑥榟⁮敔湫汯橯汩牥㱩猯牴湯㹧戼⽲ਾ†猼扵䐾獥杩敮⁤愦灭※湥楧敮牥摥戠⁹愼栠敲㵦栢瑴獰⼺术瑩畨⹢潣⽭剁呁䐭乙䵁䍉≓㰾瑳潲杮䄾慲⁴祄慮業獣⼼瑳潲杮㰾愯㰾猯扵㰾牢㸯 㰠畳㹢慂慨瑴湩夠湵獵쌠䖇쑔亰⼼畳㹢㰊瀯ਾ㰊⁰污杩㵮挢湥整≲ਾ†愼栠敲㵦栢瑴獰⼺眯睷琮步潮敦瑳漮杲∯吾䭅低䕆呓⼼㹡 ☠扮灳숻⚷扮灳਻†愼栠敲㵦栢瑴獰⼺术瑩畨⹢潣⽭剁呁䐭乙䵁䍉≓䄾慲⁴祄慮業獣⼼㹡㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">
<img src="./assets/teknofest-project-footer.svg" width="100%" alt="teknofest-sanayi-dijital-teknolojiler-yerliikiz — TEKNOFEST Arat Dynamics" />
<br/>
<sub><a href="https://www.teknofest.org/"><strong>TEKNOFEST</strong></a> · <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a> · <a href="#readme">↑ Başa Dön</a></sub>
</div>
<!-- /ARAT-DYNAMICS-BRAND -->

---

<p align="center">
  <em>“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”</em><br>
  <sub>— Bediüzzaman Said Nursî</sub>
</p>
