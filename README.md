# TechPoint – İş Zekâsı (Power BI) Dashboard Projesi

<p align="center">
  <img src="assets/cover.png" alt="TechPoint Dashboard Cover" width="800"/>
</p>

---

## Proje Özeti

Bu repository, **TechPoint Teknoloji A.Ş.** için oluşturulmuş, uçtan uca bir **Power BI İş Zekâsı (BI) portföy çalışmasıdır**. Projenin temel amacı; satış, müşteri, lojistik ve kanal verilerini tek bir analitik çatı altında toplayarak **yönetici seviyesinde karar alınabilir içgörüler** üretmektir.

Çalışma; yalnızca KPI raporlaması yapmak yerine, **neden–sonuç ilişkilerini** görünür kılan, darboğazları işaret eden ve aksiyon önceliği sunan bir dashboard mimarisi üzerine kurulmuştur. Özellikle teslimat süresi, müşteri memnuniyeti ve kârlılık arasındaki ilişki proje boyunca ana odak noktasıdır.

Bu yönüyle proje; iş analistliği, iş zekâsı ve veri odaklı karar destek sistemleri rollerine yönelik **portföy amaçlı** hazırlanmıştır.

---

## Kullanılan Araçlar

* Power BI Desktop
* CSV tabanlı veri setleri
* DAX ölçüleri
* Temel iş zekâsı ve KPI modelleme yaklaşımları

---

## Dashboard Yapısı

### Aksiyon Paneli

<p align="center">
  <img src="assets/aksiyon_paneli.png" width="700"/>
</p>

* Teslimat süresinin satış ve kâr üzerindeki etkisi
* Kategori bazlı hacim – kârlılık konumlandırması
* Bölgesel performans görünümü

> En kritik bulgu: Teslimat süresi 4 günü aştığında müşteri memnuniyeti ciddi şekilde düşmektedir.

---

### Finansal Derinlik

<p align="center">
  <img src="assets/finansal_derinlik.png" width="700"/>
</p>

* Aylık net ciro ve kâr trendleri
* Kategori bazlı indirim – kârlılık ilişkisi
* Kanal bazlı indirim dağılımları

---

### Operasyonel Verimlilik & Lojistik

<p align="center">
  <img src="assets/lojistik.png" width="700"/>
</p>

* Ortalama teslimat süresi
* Geç teslimat oranları
* Bölgesel lojistik yoğunluk haritası

---

### Müşteri Davranışı

<p align="center">
  <img src="assets/musteri.png" width="700"/>
</p>

* Bireysel ve kurumsal müşteri segmentleri
* Sipariş sayısı – net ciro ilişkisi
* Yüksek değerli müşteri analizi

---

### Kanal Stratejisi

<p align="center">
  <img src="assets/kanal.png" width="700"/>
</p>

* Mağaza, online ve mobil kanal karşılaştırması
* Aylık kanal bazlı ciro eğilimleri
* Coğrafi kanal dağılımı

---

## Öne Çıkan İçgörüler

* Teslimat süresi **4 günü aştığında**, müşteri memnuniyetinde sert bir kırılma gözlemlenmektedir.
* Lojistik maliyetlerin toplam ciro içindeki payı oldukça düşüktür; bu durum hız odaklı iyileştirmeler için finansal alan yaratmaktadır.
* Telefon ve Ev Elektroniği kategorileri, hem ciro hem operasyonel kâr açısından ana taşıyıcı rolündedir.
* Aksesuar kategorisi tek başına kârlı değildir; **cross-sell / bundle** stratejileri ile desteklenmelidir.
* Sipariş sıklığı ile net ciro arasında güçlü ve pozitif bir ilişki bulunmaktadır; yüksek değerli müşteri segmentleri kritik önemdedir.

---

## Dosya Yapısı

```
├── dashboard.pbix
├── Musteriler.csv
├── rapor.pdf
├── Satışlar.cvs
```

---

## Çalıştırma

1. `dashboard.pbix` dosyasını Power BI Desktop ile açın
2. Veri yollarını gerekirse güncelleyin
3. Filtreler ile bölge, kanal ve müşteri segmenti bazında analiz yapın

---

## Proje Sahibi

**Semanur Özçal**
Yönetim Bilişim Sistemleri | İş Zekâsı & Veri Analitiği

Bu proje; Power BI, KPI tasarımı, veri modelleme ve yönetsel analiz yetkinliklerini göstermek amacıyla hazırlanmış bir **profesyonel portföy çalışmasıdır**. Gerçek hayattaki karar alma senaryoları referans alınarak kurgulanmıştır.
