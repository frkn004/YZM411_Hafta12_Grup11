# Veri, model ve lisans notu

| Kaynak | Sürüm | Lisans |
|---|---|---|
| COCO 2017 val, cocodataset.org | `instances_val2017.json` | Etiketler CC BY 4.0; görüntüler Flickr koşullarına tabi |
| Qwen/Qwen2-VL-2B-Instruct (Hugging Face) | `1860c46f12` | Apache 2.0 |
| HuggingFaceTB/SmolVLM-500M-Instruct (yalnız D4) | `753c175260` | Apache 2.0 |
| torchvision Faster R-CNN ResNet-50 FPN | 0.29.1, `COCO_V1` ağırlığı | Kod BSD-3-Clause; ağırlık COCO train2017 ile eğitilmiştir |

Yazılım: torch 2.14.1, transformers 5.27.1. Veri, defterin 1. bölümünde indirilir. Kullanılan görüntü kimlikleri `sonuclar/goruntu_kimlikleri.json` dosyasına yazılır.

## Yapay zekâ beyanı
- **Araç:** Claude (Claude Code)
- **Amaç:** ödev metninin incelenmesi, tahmin taslakları, defter kodu, 6 adımın ve D1–D4 deneylerinin Colab'da çalıştırılması, sonradan yapılan süre ölçümleri (15.12.2026 ve 22.12.2026), sunum slaytları, README ile veri ve lisans notunun yazılması, sonuç tablosu, hata incelemesi metni, bireysel notların taslağı ve sunumda söylenecek konuşma metninin taslağı, commit'lerin hazırlanması ve depoya yükleme
- **Etkilediği dosyalar:** `grup11_vlm_sayim.ipynb` (bütün hücreler), `grup11_sure_olcumu.ipynb`, `grup11_sure_olcumu_2.ipynb`, `sonuclar/`, `tahminler.md`, `sonuc_tablosu.md`, `hata_incelemesi.md`, `veri_ve_lisans.md`, `README.md`, `bireysel_notlar.md` (dört notun ilk taslağı), sunum slaytları, sunum konuşma metni (depoda değil; slaytların konuşmacı notlarında)
- **Nasıl doğruladık:** 14.12.2026'da, grup üyeleri bir aradayken defter temiz bir Colab T4 ortamında Claude ile baştan çalıştırıldı ve çıkan sayılar sonuç tablosuyla karşılaştırıldı. Karşılaştırılan isabet, hata ve oran değerleri aynı çıktı; tek fark, rastgele örnekleme yapan D2 sıcaklık 0,7 satırıdır (ilk 0,615, tekrar 0,665). Süreler karşılaştırılmadı. 15.12 ve 22.12.2026 süre ölçümlerinde cevaplar ilk çalıştırmanın ham CSV dosyalarıyla karşılaştırıldı: D1'in 600 cevabı ve ikinci ölçümün 1354 cevabı aynı çıktı.
