# Bordro İmza

Google E-Tablo + Apps Script üzerinde çalışan e-bordro onay ve imza akışı.

- Toplu bordro PDF'ini TC numarasına göre kişi kişi böler (`Bol.html`).
- Çalışana WhatsApp üzerinden 1 gün geçerli, tek kullanımlık bağlantı gönderir (`Gonder.html`).
- Çalışan telefonda TC + kendi belirlediği 6 haneli şifreyle giriş yapar, KVKK aydınlatma metnini ve elektronik onay taahhüdünü onaylar, bordroyu inceler ve parmağıyla imzalar (`Imza.html`).
- Her işlem için SHA-256 özetli bir işlem kaydı üretilir (örnek: `Ornek_Islem_Kaydi_TEST.html`, tamamen uydurma veri).

Kurulum adımları: [bordro-imza/KURULUM.md](bordro-imza/KURULUM.md)

> Not: Bu depo portföy amaçlıdır. Sunucu tarafı `Kod.gs` dahil edilmemiştir; içerikteki tüm ad ve değerler örnektir.
