# [PROJE ADI - Örn: Endüstriyel Konveyör & Proses Otomasyon Sistemi]

Bu depo, **[Siemens TIA Portal V20]** ortamında geliştirilen PLC kontrol algoritmalarını, HMI arayüz tasarımlarını ve bu sistemin **S7-PLCSIM** ile gerçek donanım olmadan nasıl test edileceğini içeren kapsamlı bir otomasyon projesidir.

---

## 📋 İçindekiler
1. [Proje Hakkında ve Sistem Mimarisi](#-proje-hakkında-ve-sistem-mimarisi)
2. [Gereksinimler ve Yazılım Sürümleri](#-gereksinimler-ve-yazılım-sürümleri)
3. [Kurulum ve Projeyi Açma](#-kurulum-ve-projeyi-açma)
4. [PLCSIM ile Sanal Simülasyon Adımları](#-plcsim-ile-sanal-simülasyon-adımları)
5. [HMI Simülasyonu ve Haberleşme Ayarları](#-hmi-simülasyonu-ve-haberleşme-ayarları)
6. [I/O Listesi ve Bellek (Tag) Haritası](#-io-listesi-ve-bellek-tag-haritası)
7. [Güvenlik, Acil Stop ve Arıza Senaryoları](#-güvenlik-acil-stop-ve-arıza-senaryoları)
8. [Sık Karşılaşılan Hatalar ve Çözümleri](#-sık-karşılaşılan-hatalar-ve-çözümleri)
9. [Gelecek Geliştirmeler ve Katkı](#-gelecek-geliştirmeler-ve-katkı)

---

## 🏗️ Proje Hakkında ve Sistem Mimarisi

Bu proje, endüstriyel sahadaki otomasyon süreçlerini güvenli, modüler ve izlenebilir bir yapıda yönetmek amacıyla tasarlanmıştır.

- **Kontrolcü (PLC):** Siemens SIMATIC S7-1200 Serisi (Örn: `CPU 1215C DC/DC/DC`)
- **Operatör Paneli (HMI):** Siemens SIMATIC TP700 Comfort / KTP Serisi
- **Programlama Dilleri:** Ladder Logic (LAD), Function Block Diagram (FBD) ve Structured Control Language (SCL)
- **Haberleşme Protokolü:** PROFINET / Industrial Ethernet (TCP/IP)

### Temel Fonksiyonlar
- **Otomatik ve Manuel Çalışma Modları:** Sistem hem operatör müdahalesiyle adım adım (Manuel) hem de sensör geri bildirimlerine dayalı tam otomatik (Otomatik) modda çalışabilir.
- **Kenar Tetikleme ve Hafıza Yönetimi:** Sensör geçişleri yükselen/düşen kenar (`P` / `N`) tetiklemeleri ve `SR` / `RS` flip-flop blokları ile kararlı hale getirilmiştir.
- **Zamanlayıcı ve Sayıcı Kontrolleri:** Proses adımları arasındaki gecikmeler (`TON`, `TOF`) ve ürün sayımları (`CTU`) kalıcı (Retentive) veri bloklarında (`DB`) saklanır.

---

## 💻 Gereksinimler ve Yazılım Sürümleri

Projeyi sorunsuz açmak ve simüle etmek için sisteminizde aşağıdaki yazılımların kurulu olması gerekir:

| Yazılım / Bileşen | Önerilen Sürüm | Açıklama |
| :--- | :--- | :--- |
| **TIA Portal (STEP 7 Professional)** | V20 (veya uyumlu üst sürüm) | PLC programını açmak ve derlemek için gereklidir. |
| **WinCC Comfort / Advanced** | V20 | HMI ekranlarını görüntülemek ve simüle etmek için gereklidir. |
| **S7-PLCSIM** | V20 | Fiziksel PLC olmadan sanal işlemci çalıştırmak için gereklidir. |
| **İşletim Sistemi** | Windows 10 / 11 Pro (64-bit) | En az 16 GB RAM ve SSD önerilir. |

---

## 🚀 Kurulum ve Projeyi Açma

1. **Depoyu Bilgisayarınıza İndirin:**
   ```bash
   git clone [https://github.com/](https://github.com/)[KULLANICI_ADINIZ]/[DEPO_ADINIZ].git
   ```
   *(Alternatif olarak sağ üstteki **Code > Download ZIP** seçeneğiyle indirip klasöre çıkartabilirsiniz.)*
2. **TIA Portal'ı Başlatın:**
   * İndirdiğiniz klasör içerisindeki `.ap20` uzantılı proje dosyasını çift tıklayarak açın.
   * Eğer proje arşivlenmiş (`.zap20`) olarak paylaşıldıysa, TIA Portal içinde **Project > Retrieve** menüsünü kullanarak projeyi hedef klasöre açın.
3. **Derleme (Compile) İşlemi:**
   * Proje ağacında (*Project Tree*) PLC cihazının üzerine sağ tıklayın.
   * **Compile > Hardware and software (only changes)** seçeneğini çalıştırarak hata olmadığını doğrulayın.

---

## 🧪 PLCSIM ile Sanal Simülasyon Adımları

Fiziksel bir PLC donanımına bağlı olmadan programın tüm mantığını test etmek için aşağıdaki adımları izleyin:

### 1. Simülasyonu Başlatma
1. TIA Portal proje ağacından **PLC_1** cihazını seçin.
2. Üst araç çubuğundaki **Start simulation** (Monitör/Bilgisayar ikonlu buton) simgesine tıklayın veya **Online > Simulation > Start** yolunu izleyin.
3. Açılan uyarı penceresinde diğer çevrimiçi arayüzlerin devre dışı bırakılacağını onaylayın (**OK**).
4. **S7-PLCSIM** penceresi otomatik olarak açılacak ve sanal bir PLC oluşturacaktır.

### 2. Programı Sanal PLC'ye Yükleme (Download)
1. **Extended download to device** penceresi açıldığında:
   * **Type of the PG/PC interface:** `PN/IE`
   * **PG/PC interface:** `PLCSIM`
2. **Start search** butonuna basın. Listede sanal PLC bulunduğunda cihazı seçip **Load** butonuna tıklayın.
3. Yükleme önizleme (*Load preview*) ekranında gerekli onayları verin, son adımda **Start module** kutucuğunu işaretleyerek **Finish** butonuna basın.
4. S7-PLCSIM üzerindeki **RUN** LED'inin sabit yeşile döndüğünü doğrulayın.

### 3. Sensör ve Girişleri Simüle Etme (SIM Table)
1. S7-PLCSIM arayüzünü genişletin (*Switch to project view* / SIM Table görünümü).
2. **SIM Tables** altından yeni bir tablo açın ve **Load project tags** butonuna basarak TIA Portal'daki tüm giriş/çıkış etiketlerini (`Tag`) otomatik olarak çekin.
3. **Modify value** sütunundaki kutucukları işaretleyerek fiziksel bir sensörün tetiklenmesini veya bir butona basılmasını simüle edebilirsiniz.
4. TIA Portal'da ilgili `OB1` veya `FC/FB` bloklarına girip üst menüdeki **Monitoring on/off** (Gözlük ikonu) butonuna basarak enerji akışını (yeşil hatlar) canlı izleyebilirsiniz.

> **💡 İpucu (3D Fabrika Simülasyonu):** Eğer bu projeyi **Factory I/O** gibi bir 3D simülasyon yazılımıyla test edecekseniz, proje içerisindeki `MHJ-PLC-Lab-Function-S71200` (veya ilgili haberleşme bloğu) aktif olmalıdır ve PG/PC arayüzü harici bağlantıya izin verecek şekilde yapılandırılmalıdır.

---

## 🖥️ HMI Simülasyonu ve Haberleşme Ayarları

PLC simülasyonu çalışırken operatör panelini (HMI) de eşzamanlı olarak test edebilirsiniz:

1. **PG/PC Arayüzünü Kontrol Edin:**
   * Windows Denetim Masası > **Set PG/PC Interface (32-bit)** ayarını açın.
   * Access Point olarak `S7ONLINE (STEP 7)` seçiliyken arayüzü **`PLCSIM.TCPIP.1`** olarak ayarlayın. *(Bu adım yapılmazsa HMI, sanal PLC'ye bağlanamaz ve değerler `###` olarak görünür.)*
2. **HMI Runtime Başlatma:**
   * TIA Portal proje ağacından **HMI_1** cihazını seçin.
   * Üst araç çubuğundaki **Start simulation** butonuna tıklayın.
   * Açılan **WinCC Runtime** penceresi üzerinden butonlara basabilir, alarmları gözlemleyebilir ve proses değerlerini değiştirebilirsiniz.

---

## 🔌 I/O Listesi ve Bellek (Tag) Haritası

Simülasyon sırasında girişleri tetiklerken aşağıdaki standart adresleme tablosunu referans alabilirsiniz:

| Sembolik Ad | Adres | Veri Tipi | Açıklama |
| :--- | :--- | :--- | :--- |
| `I_Start_Button` | `%I0.0` | `Bool` | Sistemi otomatik moda başlatma butonu |
| `I_Stop_Button` | `%I0.1` | `Bool` | Sistemi normal durdurma butonu (NC) |
| `I_Emergency_Stop` | `%I0.2` | `Bool` | Acil durdurma mantar butonu (NC) |
| `I_Sensor_Entry` | `%I0.3` | `Bool` | Giriş bölgesi parça algılama sensörü |
| `I_Sensor_Exit` | `%I0.4` | `Bool` | Çıkış bölgesi parça algılama sensörü |
| `Q_Conveyor_Motor` | `%Q0.0` | `Bool` | Ana taşıma bandı motor kontaktörü |
| `Q_Alarm_Beacon` | `%Q0.1` | `Bool` | Arıza ve uyarı tepe lambası |
| `M_System_Ready` | `%M0.0` | `Bool` | Sistem çalışmaya hazır bayrağı |

*(Not: Kendi projenizdeki adreslere göre bu tabloyu güncelleyebilirsiniz.)*

---

## 🛡️ Güvenlik, Acil Stop ve Arıza Senaryoları

* **Fail-Safe (Hata Güvenli) Mantık:** Acil Stop (`E-Stop`) ve Stop butonları donanımsal kablo kopmasına karşı **Normalde Kapalı (NC)** mantığına göre programlanmıştır. Simülasyonda sistemi başlatmadan önce `%I0.1` ve `%I0.2` girişlerini `TRUE` (1) konumuna getirmeniz gerekir.
* **Zaman Aşımı (Timeout) Koruması:** Bir aktüatör veya motor çalıştırıldıktan sonra belirlenen süre içinde hedef sensörden geri bildirim gelmezse sistem otomatik olarak durur ve HMI ekranında ilgili arıza kodunu üretir.
* **Arıza Sıfırlama (Alarm Reset):** Arıza durumu giderildikten sonra sistemin tekrar çalışabilmesi için operatör panelinden veya ilgili girişten **Reset** sinyali verilmelidir.

---

## 🔧 Sık Karşılaşılan Hatalar ve Çözümleri

* **Sorun:** PLCSIM başlatıldığında *"Failed to start simulation"* hatası alıyorum.
  * **Çözüm:** Arka planda açık kalan eski bir PLCSIM örneği olabilir. Görev Yöneticisi'nden `Siemens.Simatic.PlcSim...` işlemlerini sonlandırıp tekrar deneyin.
* **Sorun:** HMI ekranındaki sayısal göstergelerde `###` işareti görünüyor.
  * **Çözüm:** HMI ile PLCSIM arasında bağlantı kurulamamıştır. Windows üzerinden **Set PG/PC Interface** ayarının `PLCSIM.TCPIP.1` seçili olduğundan ve HMI Bağlantı (*Connections*) sekmesindeki erişim noktasının `S7ONLINE` olduğundan emin olun.
* **Sorun:** `Start` butonuna basmama rağmen çıkış aktif olmuyor.
  * **Çözüm:** Acil Stop (`NC`) girişinin simülasyon tablosunda `TRUE` (1) olarak işaretlendiğini ve aktif bir arıza kilidi olmadığını kontrol edin.

---


Projeye katkıda bulunmak isterseniz **Pull Request** gönderebilir veya karşılaştığınız hataları **Issues** sekmesinden bildirebilirsiniz.
