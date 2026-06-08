# API Bug Reports — Restful Booker

Bu doküman, Restful Booker API testi sırasında tespit edilen bug'ları içermektedir.

---

## BUG-API-001 — Zorunlu Alanlar Boş Bırakıldığında Rezervasyon Oluşturulabiliyor

| Alan | Bilgi |
|---|---|
| Bug ID | BUG-API-001 |
| Başlık | Zorunlu alanlar boş bırakıldığında rezervasyon oluşturulabiliyor |
| Endpoint | POST /booking |
| Severity | High |
| Priority | High |
| Durum | Open |
| Rapor Eden | Seda Nur Sanlı |
| Tarih | 08.06.2026 |

**Açıklama**
POST /booking endpoint'i firstname ve lastname alanları boş bırakıldığında rezervasyon oluşturulmasına izin vermektedir. API zorunlu alan validasyonu yapmalı ve boş alan girişini reddetmelidir.

**Request**
```json
{
    "firstname": "",
    "lastname": "",
    "totalprice": 150,
    "depositpaid": true,
    "bookingdates": {
        "checkin": "2026-07-01",
        "checkout": "2026-07-05"
    }
}
```

**Beklenen Sonuç**
API boş firstname ve lastname alanlarını reddetmeli ve uygun hata mesajı döndürmelidir.

**Gerçekleşen Sonuç**
API boş alanlarla rezervasyon oluşturdu ve bookingid döndürdü.

**Status Code**
200 OK