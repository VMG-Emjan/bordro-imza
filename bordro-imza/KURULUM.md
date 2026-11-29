# Bordro İmza: Kurulum (yaklaşık 15 dakika)

Sistem 4 dosyadan oluşur (bu portföy kopyasında yalnız 3 HTML dosyası bulunur; sunucu tarafı `Kod.gs` dahil edilmemiştir):

| Dosya | Ne işe yarar |
|---|---|
| `Kod.gs` (dahil değil) | Sistemin beyni: tablo, Drive klasörleri, giriş ve şifre, imza kayıtları |
| `Bol.html` | Toplu bordro PDF'ini kişi kişi bölen pencere |
| `Gonder.html` | WhatsApp gönderim paneli. Her gönderimde 1 gün geçerli yeni bir link üretir |
| `Imza.html` | Çalışanın telefonda açtığı sayfa: giriş, bordro, onay, imza |

> **Test dönemi uyarısı:** Test hesabıyla denerken **yalnızca örnek (uydurma) bir bordro** yükle
> (`Calisan_A_2026-10_Bordro.pdf`). Herkese açarken sistemi şirketin Google hesabına taşırız.

---

## 1. Google E-Tablo aç
1. Google hesabınla giriş yap, sonra https://sheets.new adresini aç.
2. Tablonun adını **"Bordro İmza Paneli"** yap.

## 2. Kodu yapıştır
1. Menüden **Uzantılar → Apps Script**'e gir.
2. `Kod.gs` dosyasının içini sil, kendi **Kod.gs** sunucu kodunu yapıştır.
3. **Dosyalar** yanındaki **+ → HTML** ile **`Bol`**, **`Gonder`** ve **`Imza`** dosyalarını oluştur. Adları birebir aynı olmalı. Her birine aynı adlı .html dosyasının içeriğini yapıştır.
4. 💾 **Kaydet**'e bas.

## 3. Kurulumu çalıştır
1. Fonksiyon listesinden **`kurulum`**'u seç, **▶ Çalıştır**'a bas.
2. Google izin isteyecek. **İzinleri incele**'ye bas ve hesabını seç. "Google bu uygulamayı doğrulamadı" uyarısı çıkarsa **Gelişmiş → … git**'e bas.
3. Tabloda **Ayarlar, Çalışanlar, Hesaplar, Bordrolar, Kayıt** sayfaları açılır. Drive'da da **"Bordro İmza / Personel"** klasörü oluşur.

## 4. Web uygulaması olarak dağıt
1. **Dağıt → Yeni dağıtım → ⚙ → Web uygulaması**
2. Şu ayarları seç:
   - **Şu kullanıcı olarak çalıştır: Ben**
   - **Erişimi olanlar: Herkes**
3. **Dağıt**'a bas ve çıkan `…/exec` adresini kopyala.
4. Tabloda **Ayarlar** sayfasına git. "Web uygulaması adresi" satırının B sütununa bu adresi yapıştır.

> Kodda değişiklik yaparsan şunu yap: **Dağıt → Dağıtımları yönet → ✏ → Sürüm: Yeni sürüm → Dağıt**. Böylece adres değişmez.

## 5. Test
1. Tabloyu yenile (F5). Üstte **Bordro İmza** menüsü görünür.
2. **Bordro İmza → 1 · Yeni ay: bordro PDF yükle ve böl** ile `Calisan_A_2026-10_Bordro.pdf`'i seç, **Sisteme yükle**'ye bas.
3. **Çalışanlar** sayfasında kendi satırının **Telefon** sütununa numaranı yaz (`0000 000 00 00` biçiminde).
4. **Bordro İmza → 2 · Gönderim paneli**'nde **📲 WhatsApp'ta gönder**'e bas. WhatsApp hazır mesajla açılır, mesajı kendine gönder.
5. Telefonundan linke dokun ve şu adımları izle:
   - **İlk giriş:** TC'ni yaz. KVKK aydınlatma metnini ve elektronik onay taahhüdünü sonuna kadar kaydırıp ikisini de onayla. 6 haneli şifreni iki kez yaz, bir güvenlik sorusu seç ve cevabını yaz.
   - Bordroyu incele, **Onaylıyorum**'u işaretle, **E-imza kısmına geç**'e bas.
   - Parmağınla imza at, **Onaylıyorum**'a bas.
6. Sonucu kontrol et:
   - **Bordrolar** sayfasında durum 🟢 **İmzalandı** olmalı. İmzalı PDF, İşlem Kaydı ve Kişi Klasörü linkleri gelmiş olmalı.
   - Drive'daki **Personel / Çalışan A (…0000) / 2026-10** klasöründe orijinal bordro, imzalı bordro, imza görüntüsü ve **İşlem Kaydı PDF'i** olmalı.

**İkinci ay testi:** Bordrolar sayfasında kendi satırının Dönem'ini değiştir (ör. `2026-11`) ya da yeni bir dönem yükle. Panelden yeni link gönder. Bu kez giriş ekranı açılmalı: TC + şifre.

---

## Günlük kullanım
- **Her ay yeni bordro:**
  1. **Bordro İmza → 1 · Yeni ay: bordro PDF yükle ve böl**'e gir ve toplu PDF'i seç.
  2. Ay, PDF'ten okunur. Okunamazsa son yüklenen ayın bir sonrası önerilir.
  3. Pencere şunlardan birini gösterir:
     - 🆕 **Yeni ay**: Bu ay için ilk kez bordro yüklenecek.
     - ⚠ **Bu ay daha önce yüklenmiş**: Kaç bordro yüklü ve kaçı imzalı olduğu yazar. Yüklemeden önce onay sorulur.
     - ⚠ **Ay farklı**: Seçilen ay PDF'tekiyle uyuşmuyor.
  4. Yükleme bitince **📲 Gönderim panelini aç**'a bas. Panel en son ayı açar, eski aylar üstteki listeden seçilir.
- **Ay sayfaları:** Her ay için **"Kasım 2026 Bordroları"** gibi ayrı bir sayfa açılır, en yeni ay Bordrolar'ın hemen sağında durur.
  - İçinde sadece o ayın personeli vardır: ad, TC, telefon, durum (renkli), gönderim, açılma ve imza zamanı, itiraz notu ve klasör, PDF ve işlem kaydı linkleri.
  - Sayfa **kendiliğinden güncellenir**: yüklemede, link gönderiminde, personel linki açınca, imzalayınca ve itiraz edince.
  - **Bordrolar** sayfası tüm ayların asıl kaydıdır. Ay sayfalarında elle değişiklik yapma, çünkü bir sonraki güncellemede silinir. Sayfayı düzenlemeye çalışınca uyarı çıkar.
  - **Bordro İmza → Ay sayfası aç / yenile:** Bir ay yaz (ör. `2026-12`), o ayın sayfası açılır, yoksa oluşturulur. Boş bırakırsan bütün ay sayfaları Bordrolar'dan yeniden oluşturulur.
- **Kayıt sayfası:** Her satırın **İşlemi Yapan** sütununda işlemi kimin yaptığı yazar. İK işlemlerinde `İK: e-posta`, personelin kendi işlemlerinde `Personel (kendisi)` görünür. TC ve Ad Soyad, işlemin ait olduğu kişidir.
- **Şifresini unutan personel:**
  1. Kişi telefonla arayınca Hesaplar (ya da Çalışanlar / Bordrolar) sayfasında satırını seç.
  2. **Bordro İmza → Seçili kişinin güvenlik sorusunu göster**'e bas. Soruyu kişiye sor ve cevabı karşılaştır. Soru ve cevap Hesaplar sayfasındaki **Güvenlik Sorusu / Güvenlik Cevabı** sütunlarında da görünür.
  3. Cevap doğruysa **Bordro İmza → Seçili kişinin şifresini sıfırla**'ya bas. Açılan pencerede **📲 Şifre belirleme linkini WhatsApp'tan gönder**'e bas. Kişi linki açınca yeni şifresini belirler.
- **Hesap linki (bordrodan bağımsız):** Personelin bordro gelmeden önce hesabını kurması için **2 · Gönderim paneli → 👤 Hesap linkleri** sekmesine gir. Hesabı hazır olmayanlar üstte, eksikleri yazılı olarak listelenir (şifre, KVKK, e-onay, güvenlik sorusu). **📲 Hesap linki gönder**'e bas. Link 1 gün geçerlidir. Bu linkle bordro açılmaz, sadece hesap kurulur. Mesaj metni Ayarlar'daki **"Hesap linki şablonu"** satırından değiştirilir.
- **Şifre izi:** Şifrenin kendisi hiçbir yerde saklanmaz. Hesaplar sayfasındaki **Şifre Özeti** sütununda şifreden üretilen iz durur ve ilk 8 karakteri görünür. Şifre değişince ya da sıfırlanınca **Kayıt** sayfasına "Önceki iz: XXXXXXXX" ve yeni iz yazılır. Böylece şifrenin ne zaman değiştiği izlenebilir.
- **5 kez yanlış şifre:** Hesap 30 dakika kilitlenir. Beklemek istemezse yukarıdaki gibi şifresini sıfırla.
- **Linkin süresi doldu (1 gün):** Panelde **Bekleyen** sekmesinden **🔔 Yeni link gönder**'e bas. Eski link geçersiz olur.
- **Bordro düzeltmesi:** Düzeltilmiş PDF'i tekrar yükle. İmzalanmamış bordrolar güncellenir, **imzalanmış olanlara dokunulmaz.**
- **Link süresi** ve **mesaj metinleri** Ayarlar sayfasından değiştirilebilir.
- **Onay metinleri (Ayarlar):** "Aydınlatma metni" (KVKK) ve "Elektronik onay metni" (bordroları elektronik onaylama taahhüdü) şu an **TASLAK**. Avukatın onayladığı metinlerle değiştir. Personel ikisini de şifre belirlerken **bir kez** onaylar ve onay kutusu metin **sonuna kadar kaydırılmadan** açılmaz. Daha önce şifre belirlemiş biri yeni metni bir sonraki girişte bir kez onaylar.
- **Islak imza nüshası:** **Bordro İmza → Islak imza formu: seçili kişi** (kişinin klasörüne) ya da **Islak imza formları: tüm personel** (her kişi ayrı sayfa, tek PDF) ile aynı iki metni içeren, ad ve TC'si dolu formu yazdır ve imzalat. Teslim alınca Hesaplar sayfasındaki **"Islak İmzalı Form"** sütununa tarihi yaz; tarih işlem kaydı PDF'inde de görünür.

## Güvenlik
- **Yönetim işlemleri** (PDF yükleme, gönderim paneli, link üretme, personel ve hesap listesi, şifre sıfırlama, güvenlik sorusu, ıslak imza formu, kurulum) sadece tablonun **sahibi ve düzenleyicileri** tarafından çalıştırılabilir. Diğer herkes "Bu işlem için yetkiniz yok" hatası alır. Bu yüzden tabloyu **sadece İK yetkililerine düzenleyici olarak paylaş**. Düzenleyici eklemek, o kişiye tüm yönetim yetkisini vermek demektir.
- İmza sayfası herkese açıktır ama linkteki tek kullanımlık token olmadan hiçbir şey göstermez. Bordro linki ile hesap linki birbirinin yerine kullanılamaz.
- Link süresi ve hesap kilidi tarihleri okunamazsa sistem güvenli tarafta kalır: link **süresi dolmuş** sayılır.
- Kod değişince **Dağıt → Dağıtımları yönet → ✏ → Yeni sürüm** yapmayı unutma. Yapmazsan web uygulaması eski kodla çalışmaya devam eder.

## Bilinen sınırlar
- Apps Script çalışanın IP adresini göremiyor. İşlem kaydında cihaz bilgisi (telefon modeli, ekran), tarih ve saat var.
- İmza şu an çalışanın telefonunda PDF'e basılıyor. Orijinal bordro ve özeti ayrıca saklandığı için sonradan yapılan bir değişiklik fark edilir. İleride bu basma işi sunucuya taşınabilir.
- Kişisel Gmail'de imza sayfasının üstünde Google'ın "Apps Script kullanıcısı tarafından oluşturuldu" uyarısı görünebilir.
