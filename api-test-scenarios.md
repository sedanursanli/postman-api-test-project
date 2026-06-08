# API Test Scenarios — Restful Booker

Bu doküman, Restful Booker API'si için hazırlanmış test senaryolarını içermektedir.

---

## Authentication

| Scenario ID | Senaryo | Test Türü | Beklenen Sonuç |
|---|---|---|---|
| ATS-001 | Geçerli credentials ile token oluşturulabilmelidir. | Positive | Token döndürülmelidir. |
| ATS-002 | Geçersiz credentials ile token oluşturulamamalıdır. | Negative | "Bad credentials" mesajı döndürülmelidir. |

---

## Booking — GET

| Scenario ID | Senaryo | Test Türü | Beklenen Sonuç |
|---|---|---|---|
| ATS-003 | Tüm rezervasyonlar listelenebilmelidir. | Positive | Rezervasyon ID listesi döndürülmelidir. |
| ATS-004 | Geçerli ID ile rezervasyon detayı görüntülenebilmelidir. | Positive | Rezervasyon detayları döndürülmelidir. |
| ATS-005 | Geçersiz ID ile rezervasyon sorgulandığında hata döndürülmelidir. | Negative | 404 Not Found döndürülmelidir. |

---

## Booking — POST

| Scenario ID | Senaryo | Test Türü | Beklenen Sonuç |
|---|---|---|---|
| ATS-006 | Geçerli bilgilerle yeni rezervasyon oluşturulabilmelidir. | Positive | Rezervasyon oluşturulmalı ve bookingid döndürülmelidir. |
| ATS-007 | Zorunlu alanlar boş bırakıldığında sistem validasyon hatası döndürmelidir. | Negative | Sistem boş alan girişini reddetmelidir. |

> **Not:** ATS-007 testinde sistem boş alan girişini reddetmedi ve rezervasyon oluşturuldu. Detaylar için bkz. BUG-API-001.

## Booking — PUT

| Scenario ID | Senaryo | Test Türü | Beklenen Sonuç |
|---|---|---|---|
| ATS-008 | Geçerli token ile rezervasyon tamamen güncellenebilmelidir. | Positive | Tüm alanlar güncellenmelidir. |
| ATS-009 | Token olmadan rezervasyon güncellenememeli ve hata döndürülmelidir. | Negative | 403 Forbidden döndürülmelidir. |

---

## Booking — PATCH

| Scenario ID | Senaryo | Test Türü | Beklenen Sonuç |
|---|---|---|---|
| ATS-010 | Geçerli token ile rezervasyon kısmen güncellenebilmelidir. | Positive | Yalnızca belirtilen alanlar güncellenmelidir. |

---

## Booking — DELETE

| Scenario ID | Senaryo | Test Türü | Beklenen Sonuç |
|---|---|---|---|
| ATS-011 | Geçerli token ile rezervasyon silinebilmelidir. | Positive | Rezervasyon silinmeli ve 201 döndürülmelidir. |
| ATS-012 | Token olmadan rezervasyon silinememeli ve hata döndürülmelidir. | Negative | 403 Forbidden döndürülmelidir. |