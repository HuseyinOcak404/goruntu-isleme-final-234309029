# Hücre Çekirdeklerinden Görüntü Sekansını Belirleme: Klasik Segmentasyon (A) vs. U-Net (B)

Bu repository, **Görüntü İşleme Yüksek Lisans Final Projesi (2026–2027)** kapsamında geliştirilmiştir. Çalışmada Cell Tracking Challenge `Fluo-N2DH-GOWT1` eğitim arşivindeki `01` (Sınıf 0) ve `02` (Sınıf 1) mikroskopi sekansları üzerinde ara sınavda geliştirilen klasik segmentasyon hattı (**Yöntem A**) ile sıfırdan eğitilen 2B U-Net (**Yöntem B**) karşılaştırılmakta; her iki yöntemin maskelerinden çıkarılan 24 çekirdek özniteliğiyle çekirdek ve kare düzeyinde sekans tahmini gerçekleştirilmektedir.

## Proje ve Tekrarlanabilirlik Bilgileri
- **Öğrenci:** Hüseyin Ocak (`234309029`)
- **Random Seed:** `11055` (`09029 + 2026`)
- **Veri Seti:** Cell Tracking Challenge — `Fluo-N2DH-GOWT1` (`01` ve `02` eğitim sekansları)
- **Resmî İndirme Bağlantısı:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- **Veri Seti Sayfası:** https://celltrackingchallenge.net/2d-datasets/
- **Ortak Zaman Blokları (`split.csv`):** Her iki sekansta `000–016` Test (34 kare), `022–037` Doğrulama (32 kare), `043–091` Geliştirme (98 kare); `017–021` ve `038–042` tampon kareleri (20 kare) hariç tutulmuştur.
- **Donanım ve Yazılım:** Google Colab NVIDIA Tesla T4 GPU (`torch 2.14.1+cu130`), Python 3.10+.

> **Veri Paylaşım Politikası:** `Fluo-N2DH-GOWT1` ham görüntüleri, referans maskeleri, ikili maske çıktıları ve gömülü görsel içeren notebook çıktıları bu depoda yer almamaktadır. Kodlar çalıştırıldığında veri seti resmî bağlantısından otomatik indirilir. Eğitilmiş U-Net ağırlıkları (`best_model.pth`) ve ham görüntü içeren örnek şekiller özel teslim paketinde paylaşılmıştır.

## Kurulum
```bash
pip install -r requirements.txt
```

## Çalıştırma Sırası
1. **U-Net Eğitimi (`UNet_Starter.ipynb` — Google Colab T4 GPU):**
   - `SON_BES = '09029'` (`SEED = 11055`) ayarlıdır.
   - Önce `PILOT = True` ile tüm hücreler çalıştırılarak veri eşleşmeleri doğrulanır.
   - Ardından `PILOT = False` yapılıp çalışma zamanı yeniden başlatılır ve model sıfırdan eğitilir (En iyi epoch: **15**, Doğrulama ST Dice: **0,9643**, Toplam eğitim süresi: **450,92 sn**).
   - Oluşan `UNet_final_11055.zip` paketi indirilir.
2. **Aşama 1 — Kör Görsel Tahmin, Segmentasyon, Öznitelik Çıkarımı ve Tahmin Kilidi (`main.ipynb`, Bölüm 0–8 → Commit 1):**
   - `UNet_final_11055.zip` çalışma dizinine yüklenir.
   - Bölüm 1'de `split.csv`, anotasyon kapsamı, `TRA` iz kesişimleri ve vize örtüşmesi üretilir.
   - Bölüm 2'de sayısal sonuçlar görülmeden 10 anonim doğrulama karesi için kör görsel tahmin kaydedilir.
   - Bölüm 3–7'de Yöntem A doğrulama iyileştirme karşılaştırması (`A5_Global_Gauss_Li`: Global Train Min–Maks → Gaussian 5×5 → Li Eşikleme; Ortak son işlem: Closing 5×5 → Fill Holes → Opening 5×5 → MinArea≥300 → Distance Transform + Watershed `σ=2.0, min_dist=20` → MinArea≥150), GLCM parametre deneyi (`L∈{16,32} × d∈{1,2}`), 24 öznitelik + D15 (`cells.csv`, `frames.csv`) ve Fisher/Cohen *d*/Spearman ≥ 0,90 öznitelik seçimi (`selection.csv`) tamamlanır.
   - Bölüm 8'de A ve B için 32 ana deneyin (`D01–D16`) test tahminleri `predictions.csv` ve `config.json` ile kilitlenir (**Commit 1**).
3. **Aşama 2 — Bağımsız Test Ölçütleri, Kontroller ve Bonuslar (`main.ipynb`, Bölüm 9–13 → Commit 2):**
   - Kilitli `predictions.csv` diskten okunarak `metrics.csv`, `segmentation.csv`, 12 test karışıklık matrisi, 3 zorunlu kontrol (Görsel Tahmin, D07 Ön İşleme, GT Sınır Hatası) ve 4 bonus deney (`B1–B4`) hesaplanır (**Commit 2**).

## Özet Test Sonuçları
| Ölçüt / Deney | Yöntem A (Klasik: Li + WS) | Yöntem B (2B U-Net + WS) |
|---|---|---|
| Test ST/SEG Dice / IoU (n = 34) | 0,8551 / 0,7484 | **0,9595 / 0,9226** |
| Test TRA Sayım MAE / RMSE / Tam Eşleşme | 5,029 / 5,227 / 0,0000 | **0,824 / 1,163 / 0,3824** |
| İşlem Süresi (ms/kare, son işlem dahil) | **367,95** | 403,81 |
| **D15 (Birincil — Çekirdek Dengeli Doğruluk / F1)** | **0,6445 / 0,5954** | 0,5777 / 0,5729 |
| **D16 (D15 Oyları — Kare Dengeli Doğruluk / F1)** | 0,8235 / 0,7857 | **1,0000 / 1,0000** |
| D07 (24 Öznitelik — Çekirdek Dengeli Doğruluk) | **0,6620** | 0,6132 |
| D12 (Seçilmiş 3 Özellik Oylama — Kare Dengeli Doğruluk) | 0,9706 | **1,0000** |
| D14 (Seçilmiş 10 Kare Özeti — Kare Dengeli Doğruluk) | **1,0000** | **1,0000** |

## Repository Dosyaları
| Dosya / Klasör | Açıklama |
|---|---|
| `README.md` | Proje açıklaması, kurulum, çalıştırma sırası, seed ve özet sonuçlar |
| `requirements.txt` | Kullanılan Python kütüphaneleri ve sürümleri |
| `UNet_Starter.ipynb` | Seed `11055` için uyarlanmış U-Net eğitim ve tahmin defteri (çıktıları temizlenmiş) |
| `main.ipynb` | Uçtan uca segmentasyon, öznitelik, 32 ana deney, 3 kontrol ve B1–B4 bonus defteri (çıktıları temizlenmiş) |
| `config.json` | Tüm yöntem, ölçüm, normalizasyon, öznitelik seçimi ve U-Net eğitim parametreleri |
| `split.csv` | 184 karenin ortak zaman bloğu, tampon, anotasyon kapsamı ve vize örtüşme bilgisi |
| `training.csv` | U-Net epoch bazlı eğitim ve doğrulama kayıp/Dice geçmişi |
| `segmentation.csv` | 164 aktif kare × 2 yöntem için ST/SEG, GT/SEG, TRA sayım ve süre ölçümleri |
| `cells.csv` | Çekirdek düzeyinde 24 öznitelik + D15 normalize doku öznitelikleri |
| `frames.csv` | Kare düzeyinde 72 özet öznitelik (`mean`, `std`, `median`) ve çekirdek sayıları |
| `selection.csv` | A ve B için çekirdek (24) ve kare (72) sınıf istatistikleri, Fisher, Cohen *d* ve Spearman eleme sonuçları |
| `predictions.csv` | 32 ana deneyin doğrulama ve test tahminleri, merkez uzaklıkları (`d0`, `d1`) ve D12/D16 oy dökümü |
| `metrics.csv` | 32 ana deneyin doğrulama ve test doğruluk, dengeli doğruluk, kesinlik, duyarlılık, F1 ve karar kapsamı |
| `figures/` | Ham görüntü veya maske içermeyen eğitim, dağılım, korelasyon, sayım ve karışıklık matrisi grafikleri |
