# Postman API Test Project — Restful Booker

Bu proje, `https://restful-booker.herokuapp.com` API'si üzerinde gerçekleştirilen
API test çalışmalarını içermektedir.
Amaç; Postman kullanarak API endpoint'lerini test etmek, pozitif ve negatif
senaryoları dokümante etmek ve API bug raporlama sürecini göstermektedir.

Manuel test çalışmaları için [hotel-booking-qa](https://github.com/sedanursanli/hotel-booking-qa)
reposuna bakabilirsiniz.

Agile/Scrum çalışmaları için [agile-scrum-qa](https://github.com/sedanursanli/agile-scrum-qa)
reposuna bakabilirsiniz.

---

# Project Scope

Test çalışmaları aşağıdaki endpoint'ler üzerinde gerçekleştirilmiştir:

- POST /auth — Token oluşturma
- GET /booking — Tüm rezervasyonları listeleme
- GET /booking/:id — Rezervasyon detayı görüntüleme
- POST /booking — Yeni rezervasyon oluşturma
- PUT /booking/:id — Rezervasyonu tamamen güncelleme
- PATCH /booking/:id — Rezervasyonu kısmen güncelleme
- DELETE /booking/:id — Rezervasyon silme

---

# Project Structure

```text
postman-api-test-project/
│
├── README.md
├── collection.json
├── environment.json
├── api-test-scenarios.md
└── api-bug-reports.md
```

---

# Test Artifacts

| Document | Açıklama |
|---|---|
| collection.json | Tüm API requestleri ve test scriptlerini içeren Postman collection |
| environment.json | Base URL, token ve booking ID değişkenlerini içeren environment dosyası |
| api-test-scenarios.md | Pozitif ve negatif test senaryoları |
| api-bug-reports.md | Test sırasında tespit edilen API bug raporları |

---

# Test Summary

| Toplam Request | Toplam Test | Passed | Failed |
|---|---|---|---|
| 12 | 44 | 44 | 0 |

---

# Techniques Used

- REST API testing
- Positive testing
- Negative testing
- Token bazlı authentication testi
- Response body doğrulama
- Status code doğrulama
- Response time doğrulama

---

# Tools Used

- Postman
- Visual Studio Code
- GitHub

---

# Key QA Skills Demonstrated

- REST API testing
- Postman collection oluşturma
- Environment variable kullanımı
- Test script yazımı
- Positive ve negative test senaryoları
- API bug raporlama

---

# Tester Information

**Tester:** Seda Nur Sanlı

Bu repository, QA portfolio ve öğrenim amaçlı hazırlanmıştır.