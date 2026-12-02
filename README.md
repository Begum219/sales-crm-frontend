# Sales CRM Frontend

Küçük satış ekipleri için geliştirilmiş CRM uygulamasının React arayüzü. Müşteri adaylarını, müşteri şirketlerini, satış fırsatlarını ve teklifleri tek yerden takip etmeyi sağlar.

> Backend, Morphosium'daki yaz stajım sırasında 3 kişilik ekiple geliştirildi (deals ve offers modülleri bana aittir). Bu frontend'in tamamını tek başıma yazdım.

## Özellikler

- **Kimlik doğrulama:** JWT ile giriş / kayıt, çok kiracılı yapı (her şirketin verisi izole), `AuthContext` ile oturum yönetimi, korumalı sayfalar
- **Müşteri adayları:** listeleme, arama, sayfalama, ekleme, düzenleme, silme, satış fırsatına dönüştürme
- **Müşteri şirketleri:** listeleme, arama, sayfalama, ekleme, düzenleme, silme
- **Müşteri detay sayfası:** şirket bilgileri, ilgili kişiler (ekle / düzenle / sil) ve aktivite kayıtları (toplantı, telefon görüşmesi, e-posta, not)
- **Satış fırsatları:** aşama aşama ilerletme, kaybedildi olarak işaretleme, düzenleme, detay sayfası ve bağlı teklifler
- **Teklifler:** oluşturma, kabul / red (kabul edilince fırsat otomatik "Kazanıldı" olur)
- **Dashboard:** özet istatistik kartları
- Türkçe arayüz, tarih (`11.09.2026`) ve para (`50.000,00 ₺`) biçimlendirme

## Teknolojiler

React, Vite, Material UI (MUI), React Router, Axios

## Kurulum

Önce backend'in çalışıyor olması gerekir (Node.js, Express, PostgreSQL), varsayılan adres `http://localhost:3000`.

```bash
git clone https://github.com/Begum219/sales-crm-frontend.git
cd sales-crm-frontend
npm install
cp .env.example .env
npm run dev
```

Windows PowerShell'de `cp` yerine `Copy-Item .env.example .env` kullanılabilir.

Uygulama `http://localhost:5173` adresinde açılır.

### Ortam değişkenleri

| Değişken | Açıklama | Varsayılan |
|---|---|---|
| `VITE_API_URL` | Backend API adresi | `http://localhost:3000/api` |

## Ekran Görüntüleri

Görüntülerdeki tüm veriler uydurmadır.

### Giriş
![Giriş](docs/screenshots/login.png)

### Dashboard
![Dashboard](docs/screenshots/dashboard.png)

### Müşteri Adayları
![Müşteri Adayları](docs/screenshots/leads.png)

### Müşteri Şirketleri
![Müşteri Şirketleri](docs/screenshots/customers.png)

### Müşteri Detayı (kişiler ve aktiviteler)
![Müşteri Detayı](docs/screenshots/customer-detail.png)

### Satış Fırsatları
![Satış Fırsatları](docs/screenshots/deals.png)

### Teklifler
![Teklifler](docs/screenshots/offers.png)

## Yapılacaklar

- Mobil uyumlu menü
- Alert / confirm yerine bildirim (Snackbar) ve onay penceresi bileşenleri
- Birim ve bileşen testleri