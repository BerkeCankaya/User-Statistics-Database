# Mobil Uygulama İstatistikleri Veritabanı

Mobil uygulamaların indirme istatistiklerini, kullanıcı bilgilerini ve geri bildirimlerini takip eden ilişkisel bir MySQL veritabanı.

## Özellikler

- Kullanıcıları ülke, cinsiyet ve yaşa göre analiz etme
- İndirmeleri cihaza ve tamamlanma durumuna göre listeleme
- Uygulamalara verilen yorum ve puanları görüntüleme
- Uygulamaları kategorilere göre listeleme
- Ekleme, silme ve güncelleme işlemlerini trigger'larla kayıt altına alma

## Veritabanı Yapısı

| Tablo | Açıklama |
|---|---|
| `kullanıcılar` | Kullanıcı bilgileri |
| `uygulamalar` | Uygulama adı ve geliştiricisi |
| `kategori_bilgileri` | Uygulama kategorileri |
| `indirme_istatiskleri` | İndirme tarihi, cihazı ve durumu |
| `geri_bildirim` | Yorum ve puanlar |
| `kul_uyg` | Kullanıcı ve uygulama ilişkisi |
| `uyg_kategori` | Uygulama ve kategori ilişkisi |
| `uyg_geri_bild` | Uygulama ve geri bildirim ilişkisi |
| `eklenen_uygulamalar` | Eklenen uygulamaların kaydı |
| `silinen_kullanıcılar` | Silinen kullanıcıların kaydı |
| `degistirilen_tarih` | Güncellenen indirmelerin eski tarihi |

## Trigger'lar

| Trigger | Ne zaman çalışır? |
|---|---|
| `Eklenen_Uygulamalar` | Yeni uygulama eklendiğinde |
| `Silinen_Kullanicilar` | Kullanıcı silindiğinde |
| `Degistirilen_Tarih` | İndirme kaydı güncellendiğinde |

## Stored Procedure'ler

Projede 10 stored procedure bulunur. Örnek kullanım:

```sql
CALL `Kullanici ulkelerine gore kullanici sayisi`();
CALL `Kullanici Ulkelerine göre ortalama yaslar`();
CALL `indirme cihazını girerek cihaza gore indirmesi tamamlanmiş kul.`('Android');
```

## Kurulum

1. phpMyAdmin'de `mobil_uygulama_istatiskleri` adında bir veritabanı oluşturun.
2. Veritabanını seçip **İçe Aktar (Import)** sekmesinden SQL dosyasını yükleyin.

## Kullanılan Teknolojiler

MySQL 5.7, phpMyAdmin
