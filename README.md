# Bordro İmza

> 🇹🇷 **Türkçe sürüm:** Bu projenin Türkçe belgeli hâli [Releases → Türkçe sürüm](https://github.com/VMG-Emjan/erp-bordro-imza/releases/tag/turkce) altında. *(A Turkish-language edition is available under Releases.)*

An e-payslip (e-bordro) approval and signature flow that runs on Google Sheets + Apps Script.

- Splits a bulk payslip PDF into one file per person by Turkish national ID (TC) number (`Bol.html`).
- Sends the employee a single-use link, valid for 1 day, via WhatsApp (`Gonder.html`).
- The employee logs in on their phone with their TC number and a 6-digit password they set themselves, accepts the KVKK (Turkish personal data protection law) privacy notice and the electronic approval undertaking, reviews the payslip and signs it with a finger (`Imza.html`).
- A transaction record with a SHA-256 digest is generated for every operation (example: `Ornek_Islem_Kaydi_TEST.html`, entirely made-up data).

Setup steps: [bordro-imza/KURULUM.md](bordro-imza/KURULUM.md)

> Note: This repository is for portfolio purposes. The server-side `Kod.gs` is not included; all names and values in the content are examples.
