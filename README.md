# GorselFizik.com

![GorselFizik](main.png)

🔗 **Canlı Site:** https://gorselfizik.com


## 🚀 Proje Tanımı
GorselFizik.com, fizik eğitimini modern web teknolojileri ve yapay zeka destekli analiz sistemleri ile birleştiren bir dijital eğitim platformudur. Sistem; performans analizi, içerik öneri mekanizması ve kullanıcı etkileşimine göre adaptif öğrenme akışı sunar.

Platform; yüksek performanslı backend mimarisi, ölçeklenebilir API yapısı ve modern frontend teknolojileri ile geliştirilmiştir.

---

# 🧠 Yapay Zeka Katmanı

Platform içerisinde Golang ile geliştirilmiş özel bir yapay zeka modülü bulunmaktadır.

### Özellikler:

- Öğrenci performans analiz sistemi
- Soru çözüm davranış modeli çıkarımı
- Adaptif içerik öneri algoritması
- Zayıf konu tespiti
- Dinamik zorluk seviyesi ayarlama
- Gerçek zamanlı veri işleme

Yapay zeka modülü mikroservis mantığında çalışabilir şekilde tasarlanmıştır ve gerektiğinde ayrı bir servis olarak ölçeklenebilir.

---

# 🖥️ Backend Mimarisi

Backend tamamen Golang ile geliştirilmiştir.

## Kullanılan Teknolojiler

- **Golang**
- **Fiber Framework**
- RESTful API mimarisi
- JSON tabanlı veri iletişimi
- Middleware tabanlı güvenlik katmanı

## Backend Özellikleri

- Yüksek performanslı HTTP sunucu
- Düşük gecikme süresi
- Modüler controller yapısı
- Service + Repository mimarisi
- JWT tabanlı kimlik doğrulama
- Rate limiting
- Logging & request tracking
- Merkezi hata yönetimi

Fiber kullanımı sayesinde düşük bellek tüketimi ve yüksek eşzamanlılık sağlanmıştır.

---

# 🎨 Frontend Mimarisi

Frontend tarafı modern React mimarisi ile geliştirilmiştir.

## Kullanılan Teknolojiler

- ReactJS
- Redux Toolkit
- RTK Slice yapısı
- Functional Components
- Hooks mimarisi

## Frontend Özellikleri

- Global state yönetimi (RTK Slice)
- API entegrasyonu için async thunk yapısı
- Modüler component mimarisi
- Performans optimizasyonları
- Responsive tasarım

State yönetimi tamamen Redux Toolkit üzerinden yürütülmektedir. Uygulama ölçeklenebilir klasör yapısına sahiptir.

---

# 🔐 Güvenlik

- JWT Authentication
- Middleware tabanlı token doğrulama
- Role-based erişim kontrolü
- Input validation
- XSS & SQL injection önlemleri
- Rate limit mekanizması

---

# ⚙️ Sistem Mimarisi

```
Client (ReactJS)
        ↓
Fiber API (Golang)
        ↓
Business Logic Layer
        ↓
AI Engine (Golang)
        ↓
Database
```

Sistem; yatay ölçeklenebilir, modüler ve mikroservis uyumlu olacak şekilde tasarlanmıştır.

---

# 📦 Kurulum

## Backend

```bash
go mod tidy
go run main.go
```

## Frontend

```bash
npm install
npm start
```

---

# 🎯 Hedef

- Dijital fizik eğitiminde adaptif öğrenme modeli oluşturmak
- Yapay zeka destekli analiz ile öğrenci başarısını artırmak
- Ölçeklenebilir ve sürdürülebilir bir eğitim platformu kurmak

---

# 📈 Gelecek Planları

- Gerçek zamanlı soru üretim modeli
- Öğrenci başarı tahmin algoritması
- Kurumsal panel
- Öğretmen analitik dashboard
- Mobil uygulama entegrasyonu

---

# 🧩 Lisans

Bu proje özel kullanım amaçlı geliştirilmiştir.

---

**GorselFizik.com — Yapay Zeka Destekli Yeni Nesil Fizik Eğitimi**
