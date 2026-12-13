
# cansuyu-kobi 🚀

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-sharp)](http://makeapullrequest.com)

**cansuyu-kobi**, Türkiye'deki Küçük ve Orta Büyüklükteki İşletmelerin (KOBİ) ve girişimcilerin; devlet destekleri, hibeler, teşvikler ve fonlar arasında kaybolmasını engellemek amacıyla geliştirilen **açık kaynaklı bir merkezi rehber ve ekosistem haritasıdır.**

Türkiye'deki bürokratik destek süreçlerini (KOSGEB, Ticaret Bakanlığı, TÜBİTAK vb.) tek bir çatı altında, güncel ve geliştirici dostu bir formatta konsolide etmeyi amaçlar.

---

## 📌 Neden Cansuyu?

KOBİ'ler ve erken aşama girişimler için can suyu (ilk cansuyu sermayesi), hayatta kalma ile yok olma arasındaki ince çizgidir. Ancak günümüzde hangi işletmenin hangi desteğe, ne zaman ve nasıl başvurabileceği bilgisi düzinelerce farklı resmi web sitesine, karmaşık mevzuatlara ve PDF'lere dağılmış durumdadır. 

Bu repo; karmaşıklığı sadeleştirerek, işletmelerin ihtiyaç duyduğu finansal ve operasyonel destek mekanizmalarını **"Mühendislik Yaklaşımıyla"** modüler bir yapıda sunar.

---

## 🗺️ Destek Ekosistemi Haritası

Proje, destekleri doğasına ve sağlayıcı kuruma göre kategorize eder:

### 📑 1. KOSGEB Destekleri
* **KOBİ Proje Destek Programı:** Üretim, maliyet düşürme ve makine-teçhizat yatırımları.
* **Ar-Ge, İnovasyon ve Endüstriyel Uygulama:** Yenilikçi ürün geliştirme ve seri üretim fazı (Geri ödemeli/ödemesiz hibeler).
* **Gelişen İşletmeler Piyasası:** KOBİ'lerin sermaye piyasalarından ve borsadan fon temin etmesi süreci.

### 🌐 2. Ticaret Bakanlığı (İhracat & Pazara Giriş)
* **UR-GE (Uluslararası Rekabetçiliğin Geliştirilmesi):** İhracata kümelenme odağıyla hazırlık modeli.
* **Pazara Giriş Belgeleri Desteği:** ISO 50001, CE, kalite ve test/akreditasyon belgeleri harcamaları.
* **Yurt Dışı Birim, Marka ve Tanıtım:** Küresel pazarda ofis, depo açma ve Ticaret Müşavirlikleri onaylı kira destekleri.
* **Fuar Katılım Destekleri:** Hedef ülkelerde bireysel (%50) veya milli katılım (%70) teşvikleri.

### 🏗️ 3. Sanayi ve Teknoloji Bakanlığı & Yatırım Teşvikleri
* **Bölgesel Yatırım Teşvik Mevzuatı:** Türkiye'nin 6 teşvik bölgesine göre asgari yatırım (1 Milyon TL+) ve KDV/Gümrük muafiyetleri.
* **Teknogirişim Sermayesi Desteği:** Teknoloji odaklı start-up'lar için kuluçka ve erken aşama Ar-Ge fonları.
* **Teknoloji Geliştirme Bölgeleri (Teknoparklar):** Gelir ve kurumlar vergisi muafiyet süreçleri.

---

## 🛠️ Repo Yapısı (Roadmap)

Repo zamanla sadece metin tabanlı bir rehber olmaktan çıkıp, sorgulanabilir veri modellerine dönüşecek şekilde tasarlanmıştır:

```text
cansuyu-kobi/
├── docs/                      # Kurumlara göre detaylı başvuru kılavuzları (.md)
│   ├── kosgeb/
│   ├── ticaret-bakanligi/
│   └── sanayi-tesvik/
├── schemas/                   # (Planlanan) Desteklerin JSON/YAML veri modelleri
│   └── destek-sabloni.json
├── data/                      # (Planlanan) Güncel destek veritabanı (JSON)
│   └── aktif-destekler.json
├── LICENSE
└── README.md

```

---

## 🤝 Katkıda Bulunun (Contribute)

Bu proje **Build in Public** (Açıkta Geliştirme) felsefesiyle yürütülmektedir. Mevzuatlar, limitler ve başvuru süreleri sürekli güncellendiği için topluluğun katkısı hayati önem taşır.

1. Bu depoyu çatallayın (Fork).
2. Yeni bir özellik veya güncel mevzuat için dal (Branch) açın (`git checkout -b mevzuat-guncelleme`).
3. Değişikliklerinizi yapın ve taahhüt edin (`git commit -m 'KOSGEB 2026 limitleri güncellendi'`).
4. Dalınızı gönderin (`git push origin mevzuat-guncelleme`).
5. Bir Çekme İsteği (Pull Request) oluşturun.

---

## 📄 Lisans

Bu proje **MIT Lisansı** altında lisanslanmıştır. Detaylar için [LICENSE](https://www.google.com/search?q=LICENSE) dosyasına göz atabilirsiniz.

---

> 💡 *Yasal Uyarı: Bu repo bağımsız bir açık kaynak girişimidir. Resmi kurumların (KOSGEB, Ticaret Bakanlığı vb.) güncel web sitelerindeki mevzuat değişiklikleri her zaman esas alınmalıdır.*

```

---

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>cansuyu-kobi 🚀 — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/cansuyu-kobi#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/cansuyu-kobi#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
