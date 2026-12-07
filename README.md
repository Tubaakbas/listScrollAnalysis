# listScrollAnalysis — Liste Kaydırma Performans Analizi (MVVM vs. VIPER)

Bu depo, yüksek lisans tezi kapsamında geliştirilen **MVVM (`GYMAPP_MVVM`)** ve **VIPER (`GYMAPP_VIPER`)** iOS uygulamalarının kullanıcı arayüzü (UI) güncelleme performansını inceleyen **Liste Kaydırma Testi** veri setlerini, analiz not defterini ve görselleştirme çıktılarını içermektedir.

## Test Senaryosu ve Ölçüm Protokolü

* **Senaryo:** Yönetici (*Admin*) rolü altında kayıtlı öğrenci listesinin baştan sona otomatik olarak kaydırılması.
* **Ölçüm Ortamı:** Fiziksel iPhone cihazı, `%90` başlangıç bataryası, düşük güç modu kapalı, maksimum ekran parlaklığı.
* **Telemetri Modu:** `PerformanceManager` (`.macro` modu) ile **1 saniyelik** örnekleme aralığı (1 Hz).
* **Süre ve Örnek Sayısı:** Süre sınırı uygulanmaksızın listenin tamamı taranmıştır. Aynı listenin taranması kare hızı farkına bağlı olarak MVVM'de **119 saniyede (119 örnek)**, VIPER'da **116 saniyede (117 örnek)** tamamlanmıştır.
* **Termal Durum:** Her iki test boyunca cihaz **%100 `Nominal`** düzeyinde kalmıştır.

## Depo Yapısı

```text
listScrollAnalysis/
├── listScrollAnalysis.ipynb                  # Veri temizleme, özet tablo ve grafik üretim defteri (Google Colab)
├── data/
│   ├── Admin_MVVM_ScrollTest_1778680780.csv  # MVVM ham telemetri verisi (119 örnek)
│   └── Admin_VIPER_ScrollTest_1778680952.csv # VIPER ham telemetri verisi (117 örnek)
├── figures/                                  # 300 DPI çözünürlüklü tez grafikleri
│   ├── scroll_tekli_cpu.png
│   ├── scroll_tekli_raw_ram.png
│   ├── scroll_tekli_net_ram.png
│   ├── scroll_tekli_fps.png
│   └── scroll_tekli_std_karsilastirma.png
└── README.md
```

> **Veri Temizleme Notu:** Ham `.csv` dosyalarının en altındaki 5 satırda uygulama tarafından otomatik oluşturulan `Metric` özet bloğu yer almaktadır. `listScrollAnalysis.ipynb` içindeki `yukle_ve_temizle` fonksiyonu bu bloğu otomatik olarak ayırır ve tüm hesaplamaları yalnızca ham 1 saniyelik ölçümler üzerinden gerçekleştirir.

## Özet Bulgular

| Metrik | Mimari | Avg (Ort.) | Std | Min | Max |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **CPU (%)** | MVVM | 28,19 | 8,41 | 14,80 | 57,60 |
| | VIPER | 28,15 | 7,51 | 14,70 | 49,30 |
| **Raw RAM (MB)** | MVVM | 34,22 | 0,43 | 32,40 | 34,70 |
| | VIPER | 33,31 | 0,49 | 31,00 | 33,80 |
| **Net RAM (MB)** | MVVM | 7,32 | 0,43 | 5,50 | 7,80 |
| | VIPER | 6,61 | 0,49 | 4,30 | 7,10 |
| **FPS** | MVVM | 52,61 | 2,22 | 49,00 | 59,00 |
| | VIPER | 54,21 | 1,86 | 51,00 | 59,00 |

### Öne Çıkan Sonuçlar

* **CPU:** Ortalama işlemci kullanımı iki mimaride neredeyse özdeştir (`%28,19` vs. `%28,15`); ancak VIPER daha düşük standart sapma (`7,51` vs. `8,41`) ve daha düşük tepe değer (`%49,30` vs. `%57,60`) ile daha kararlı bir profil sergilemiştir.
* **Bellek (Raw & Net RAM):** Eşit taban bellekle başlayan testlerde (MVVM: `26,9 MB`, VIPER: `26,7 MB`) VIPER, toplam bellekte `0,91 MB` (`-%2,66`), net bellek artışında ise `0,71 MB` (`-%9,72`) daha düşük tüketim sağlamıştır.
* **Kare Hızı (FPS):** VIPER ortalama `54,21 FPS` ile MVVM'e (`52,61 FPS`) kıyasla `+1,60 FPS` (`+%3,04`) daha akıcı bir kaydırma performansı sunmuştur.

## Kullanılan Araçlar ve Çalıştırma

Analiz **Python 3** ve **Google Colab** üzerinde `pandas`, `numpy`, `matplotlib` ve `seaborn` kütüphaneleri kullanılarak hazırlanmıştır.

1. `listScrollAnalysis.ipynb` dosyasını Google Colab veya Jupyter Notebook ile açın.
2. İlk hücredeki `klasor_yolu` değişkenini `.csv` dosyalarının bulunduğu dizine göre güncelleyin.
3. Tüm hücreleri sırasıyla çalıştırarak özet tabloyu ve 300 DPI çözünürlüklü grafikleri yeniden üretebilirsiniz.

## İlgili Depolar

* **MVVM Uygulaması:** [GYMAPP_MVVM](https://github.com/Tubaakbas/GYMAPP_MVVM)
* **VIPER Uygulaması:** [GYMAPP_VIPER](https://github.com/Tubaakbas/GYMAPP_VIPER)
* **Poz Kestirimi Analizi:** [poseEstimationAnalysis](https://github.com/Tubaakbas/poseEstimationAnalysis)
