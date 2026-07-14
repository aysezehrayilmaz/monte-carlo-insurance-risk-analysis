# Monte Carlo Insurance Risk Analysis

Bu projede sigorta hasarlarının belirsizliği, Monte Carlo simülasyonu ve kolektif risk modeli yaklaşımı kullanılarak incelenmiştir.

Çalışmanın amacı; hasar sayısını ve hasar tutarını olasılık dağılımlarıyla modellemek, çok sayıda olası toplam hasar senaryosu üretmek ve sigorta riskini VaR ile CVaR ölçüleri üzerinden değerlendirmektir.

## Veri Seti

- Kaynak: Kaggle
- Gözlem sayısı: 1.000 sigorta talebi
- Değişken sayısı: 5
- Temel değişken: `claim_amount`

Veri setinde bulunan değişkenler:

- `claim_id`: Sigorta talebinin benzersiz numarası
- `age`: Sigorta talebinde bulunan kişinin yaşı
- `claim_amount`: Talep edilen hasar tutarı
- `accident_type`: Kaza türü
- `approved`: Talebin onaylanma durumu

Her gözlem bir sigorta talebini temsil etmektedir. Analizde özellikle talep edilen hasar tutarları üzerinde durulmuştur.

## Kullanılan Yöntemler

- Monte Carlo simülasyonu
- Kolektif risk modeli
- Maksimum olabilirlik tahmini
- Kolmogorov-Smirnov uygunluk testi
- Poisson hasar frekansı modeli
- Uniform hasar tutarı modeli
- Riske Maruz Değer (VaR)
- Koşullu Riske Maruz Değer (CVaR)
- Kuyruk riski analizi

## Model Yapısı

Hasar sayısı Poisson dağılımı ile modellenmiştir:

`N ~ Poisson(λ = 30)`

Hasar tutarı için yapılan uygunluk testleri sonucunda uniform dağılım seçilmiştir:

`X ~ Uniform(548.14, 49837.83)`

Her simülasyonda önce Poisson dağılımından hasar sayısı üretilmiştir. Ardından bu sayı kadar hasar tutarı uniform dağılımdan oluşturulmuş ve değerler toplanarak toplam hasar hesaplanmıştır.

## Simülasyon Ayarları

- Simülasyon sayısı: 500.000
- Poisson parametresi: `λ = 30`
- Hasar tutarı alt sınırı: `548.14`
- Hasar tutarı üst sınırı: `49837.83`
- Rastgele sayı tohumu: `set.seed(123)`
- Programlama dili: R
- Kullanılan kütüphane: MASS

## Dağılım Uygunluk Sonuçları

Hasar tutarı değişkeni için lognormal ve uniform dağılımlar değerlendirilmiştir.

- Lognormal dağılım: `D = 0.142`, `p < 0.001`
- Uniform dağılım: `D = 0.029`, `p = 0.364`

Kolmogorov-Smirnov testi sonucunda lognormal dağılım reddedilmiş, uniform dağılım ise reddedilememiştir. Bu nedenle simülasyonda hasar tutarı için uniform dağılım kullanılmıştır.

## Temel Bulgular

| Risk ölçüsü | Sonuç |
|---|---:|
| Ortalama toplam hasar | 755.467 |
| Standart sapma | 158.288 |
| Medyan | 749.312 |
| %90 VaR | 962.063 |
| %95 VaR | 1.025.773 |
| %99 VaR | 1.150.083 |
| %99 CVaR | 1.213.499 |

## Sonuçların Yorumu

- Toplam hasar dağılımı hafif sağa çarpık bir yapı göstermektedir.
- Düşük ve orta düzey toplam hasar senaryoları daha sık görülmektedir.
- Yüksek tutarlı hasarlar daha seyrek görülmekle birlikte gerçekleşme olasılıkları devam etmektedir.
- %99 VaR sonucuna göre simülasyon senaryolarının yaklaşık %99'unda toplam hasar 1.150.083 değerinin altında kalmaktadır.
- %99 CVaR değeri, VaR sınırının aşıldığı en yüksek kayıp senaryolarındaki ortalama toplam hasarı göstermektedir.
- CVaR değerinin VaR değerinden yüksek olması, kuyruk riskinin sigorta risk yönetiminde ayrıca değerlendirilmesi gerektiğini göstermektedir.

## Kullanılan Teknolojiler

- R
- RStudio
- MASS
- Monte Carlo Simulation
- Statistical Risk Modeling

## Proje Raporu

Analizin teorik açıklamalarını, R çıktılarını, simülasyon grafiğini ve ayrıntılı yorumlarını aşağıdaki raporda inceleyebilirsiniz:

[Proje raporunu görüntüle](monte-carlo-insurance-risk-analysis-report(1).pdf)

## Proje Hakkında

Bu çalışma, Aktüeryal Modelleme dersi kapsamında hazırlanmıştır. Projede Monte Carlo simülasyonunun toplam hasar tahmini, kuyruk riski analizi, rezerv belirleme ve risk yönetimi gibi aktüeryal uygulamalardaki kullanımına odaklanılmıştır.

## Hazırlayan

**Ayşe Zehra Yılmaz**  
İstatistik Bölümü Mezunu
