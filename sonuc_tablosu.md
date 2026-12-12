# Grup 11 – Sonuç tablosu

Kontrol kümesi: 200 görüntü. Geliştirme: 50 görüntü. Tohum: 411. Donanım: Colab Tesla T4. Ayarlar yalnız geliştirmede seçildi.
Çevrilemeyen cevap tam isabette yanlış sayılır, ortalama mutlak hataya (MAE) girmez.
"yazılmadı": bu satır için deneyden önce ayrı tahmin yazılmamıştır; satır ek ölçümdür, sonradan tahmin eklenmemiştir.

| Adım | Yöntem ve ayar | Ölçüt | Tahmin | Geliştirme | Kontrol | Not |
|---|---|---|---|---|---|---|
| 2 | Sayıya çevirme kuralı | Çevrilen cevap, person | en az %98 | 1 cevap çevrilemedi ("Many") | 196/200 = %98 | Üç sınıfta toplam 5/600 çevrilemedi: 2 "many", 3 "there are several…" |
| 3 | Qwen2-VL-2B, person | Tam isabet / MAE | %50 / 2 | 0,76 / 0,71 (istem seçimi) | 0,630 / 0,91 | %95 GA 0,56–0,695; 4 çevrilemeyen |
| 3 | Faster R-CNN, person, eşik 0,8 | Tam isabet / MAE | benzer / daha düşük | MAE 0,72 (eşik seçimi) | 0,625 / 0,77 | %95 GA 0,56–0,69 |
| 3 | Qwen2-VL-2B, bicycle | Tam isabet / MAE | yazılmadı | – | 0,960 / 0,04 | 194 görüntüde gerçek sayı 0 |
| 3 | Faster R-CNN, bicycle | Tam isabet / MAE | yazılmadı | MAE 0,02 | 0,985 / 0,01 | |
| 3 | Qwen2-VL-2B, car | Tam isabet / MAE | yazılmadı | – | 0,885 / 0,17 | 178 görüntüde gerçek sayı 0; 1 çevrilemeyen |
| 3 | Faster R-CNN, car | Tam isabet / MAE | yazılmadı | MAE 0,14 | 0,915 / 0,12 | |
| 3 | Her görüntüye "2" demek, person | Tam isabet / MAE | yazılmadı | medyan = 2 | 0,130 / 2,50 | Karşılaştırma tabanı |
| 4 | Qwen2-VL-2B, person | Doğru yes | > %95 | – | 193/200 = 0,965 | |
| 4 | Qwen2-VL-2B, person | Uydurma yes | < %10 | – | 2/50 = 0,040 | İnsansız 50 ek görüntü |
| 4 | Qwen2-VL-2B, bicycle | Doğru yes | %80–90 | – | 4/6 = 0,667 | Yalnız 6 örnek |
| 4 | Qwen2-VL-2B, bicycle | Uydurma yes | < %10 | – | 1/194 = 0,005 | |
| 4 | Qwen2-VL-2B, car | Doğru yes | %80–90 | – | 21/22 = 0,955 | |
| 4 | Qwen2-VL-2B, car | Uydurma yes | < %10, en yüksek | – | 3/178 = 0,017 | En yüksek oran person'da çıktı |
| 5 | Qwen2-VL-2B, person–chair, "left" | Doğruluk | %65 | – | 38/52 = 0,731 | %95 GA 0,615–0,846; gerçek yes payı 0,50, model yes payı 0,35 |
| 5 | Ek: aynı soru, "right" | Doğruluk | yazılmadı | – | 0,769 | |
| 5 | Ek: left ve right'a aynı cevap | Çelişki | yazılmadı | – | 18/52 = 0,346 | |
| 6 | Üç ifade, person | Aynı sayı oranı | %70 | – | 0,635 | %95 GA 0,57–0,70 |
| K1 | 8+ grubu, tam görüntü | Tam isabet / MAE | yazılmadı | – | 2/28 / 3,96 | 2 çevrilemeyen |
| K1 | 8+ grubu, iki yarının toplamı | Tam isabet / MAE | MAE düşer, isabet değişmez | – | 6/28 / 3,74 | Hata sonrası kontrol |
| K2 | "Emin değilsen no", bicycle | Doğru yes / uydurma | ikisi de düşer | – | 4/6 / 1/194 | Hata sonrası kontrol; değişmedi |
| K2 | "Emin değilsen no", car | Doğru yes / uydurma | ikisi de düşer | – | 20/22 / 3/178 | Hata sonrası kontrol; uydurma değişmedi |

## Person sayımı, gerçek sayıya göre

| Gerçek sayı | n | VLM tam isabet | VLM MAE | Faster R-CNN tam isabet | Faster R-CNN MAE | Üç ifade tutarlı |
|---|---|---|---|---|---|---|
| 1 | 84 | 0,917 | 0,08 | 0,881 | 0,12 | 0,798 |
| 2–3 | 50 | 0,680 | 0,43 | 0,660 | 0,44 | 0,780 |
| 4–7 | 38 | 0,342 | 1,27 | 0,474 | 0,79 | 0,447 |
| 8+ | 28 | 0,071 | 3,96 | 0,000 | 3,29 | 0,143 |

VLM'nin ortalama işaretli hatası −0,81'dir, yani model eksik sayar. Medyan süre görüntü başına VLM'de 0,30 sn, Faster R-CNN'de 0,12 sn.

## Tahminlerle karşılaştırma

- **Tuttu:** çevrilebilme oranı, 8+ grubunda çöküş, dedektörün daha düşük MAE'si, tutarsızlığın 4 ve üstü kişide toplanması.
- **Tutmadı:** Mekânsal soruda "yes" eğilimi bekliyorduk, model "no" demeye eğilimli çıktı (11 yanlış "no", 3 yanlış "yes").
- **Tutmadı:** K2 istemi uydurmayı hiç azaltmadı.
- **Kısmen:** K1'de MAE çok az düştü; değişmez dediğimiz tam isabet 2'den 6'ya çıktı. 28 görüntü kesin sonuç için azdır.
