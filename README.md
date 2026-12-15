# Grup 11 – Görsel Dil Modeliyle Sayım ve Ayrıntı: Cevap Ne Kadar Güvenilir?

YZM 411 Bilgisayarlı Görü, 2026–2027 Güz, 12. hafta grup sunumu.

Qwen2-VL-2B modeline COCO görüntüleri hakkında sayım, var/yok ve konum soruları sorduk; cevapları COCO etiketleriyle, sayımı ayrıca Faster R-CNN ile karşılaştırdık.

| Dosya | İçerik |
|---|---|
| `tahminler.md` | Deneylerden önce yazılan tahminler (ayrı commit) |
| `grup11_vlm_sayim.ipynb` | Çıktılı, çalışan defter |
| `sonuc_tablosu.md` | Tahmin, geliştirme ve kontrol sonuçları |
| `hata_incelemesi.md` | Hata örnekleri, nedenleri ve sınırlar |
| `veri_ve_lisans.md` | Veri, model sürümleri, lisanslar, yapay zekâ beyanı |
| `bireysel_notlar.md` | Her üyenin kendi deneyi |
| `grup11_sure_olcumu.ipynb` | D1 ve D2 için sonradan yapılan süre ölçümü (15.12.2026) |
| `sonuclar/` | Ham cevaplar, dondurulan ayarlar, görüntü kimlik listesi |

## Çalıştırma
1. Defteri Google Colab'da açın, çalışma zamanını T4 GPU seçin.
2. Tümünü çalıştırın. Veri ve modeller kendiliğinden iner.
3. D1–D4 anahtarları 8. bölümde açıktır. Birini atlamak için anahtarını `False` yapın. D5 çalıştırılmadı.

COCO görüntüleri bu depoda yer almaz.
