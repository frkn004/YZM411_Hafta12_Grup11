# Veri, model ve lisans notu

| Kaynak | Sürüm | Lisans |
|---|---|---|
| COCO 2017 val, cocodataset.org | `instances_val2017.json` | Etiketler CC BY 4.0; görüntüler Flickr koşullarına tabi |
| Qwen/Qwen2-VL-2B-Instruct (Hugging Face) | `1860c46f12` | Apache 2.0 |
| HuggingFaceTB/SmolVLM-500M-Instruct (yalnız D4) | `753c175260` | Apache 2.0 |
| torchvision Faster R-CNN ResNet-50 FPN | 0.29.1, `COCO_V1` ağırlığı | Kod BSD-3-Clause; ağırlık COCO train2017 ile eğitilmiştir |

Yazılım: torch 2.14.1, transformers 5.27.1. Veri, defterin 1. bölümünde indirilir. Kullanılan görüntü kimlikleri `sonuclar/goruntu_kimlikleri.json` dosyasına yazılır.

## Yapay zekâ beyanı (taslak – grup kontrol edip tamamlamalı)
- **Araç:** Claude (Claude Code)
- **Amaç:** ödev metninin incelenmesi, tahmin taslakları, defter kodu, 6 adımın ve D1–D4 deneylerinin Colab'da çalıştırılması, sunum slaytları, sonuç tablosu ve hata incelemesi metni
- **Etkilediği dosyalar:** `grup11_vlm_sayim.ipynb` (bütün hücreler), `sonuclar/`, `tahminler.md`, `sonuc_tablosu.md`, `hata_incelemesi.md`, `veri_ve_lisans.md`, `README.md`, `bireysel_notlar.md` (yalnız boş şablon), sunum slaytları
- **Nasıl doğruladık:** _grup dolduracak (ör. defteri baştan çalıştırıp sayıları tabloyla karşılaştırmak)_
