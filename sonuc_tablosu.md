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
| D1 | İfade 1: "How many people are in the image? Answer with a number." | Tam isabet | fark en çok 5 puan | 0,76 | 0,630 | MAE 0,91 |
| D1 | İfade 2: "Count the people in this image. Reply with only a number." | Tam isabet | fark en çok 5 puan | 0,70 | 0,560 | MAE 1,08; ifade 1'den 7 puan düşük |
| D1 | İfade 3: "What is the total number of people visible in the image? Give a single integer." | Tam isabet | fark en çok 5 puan | 0,70 | 0,615 | MAE 0,97 |
| D2 | Greedy, üç tekrar | Tutarlılık | %100 | – | 196/200 = 0,980 | Üç tekrar 200 görüntüde de aynı; 4 cevap sayıya çevrilemediği için tutarlı sayılmadı |
| D2 | Sıcaklık 0,7, üç tekrar | Tutarlılık | %65 | – | 123/200 = 0,615 | top_k=0, top_p=1; tekrarların tam isabeti 0,600 / 0,615 / 0,610 |
| D3 | Uzun kenar 448 | MAE tümü / 8+ | en kötü | – | 1,11 / 5,32 | 0,17 sn; 7 çevrilemeyen |
| D3 | Uzun kenar 896 | MAE tümü / 8+ | 448'den iyi | – | 0,76 / 3,39 | 0,67 sn; 12 çevrilemeyen |
| D3 | Uzun kenar 1344 | MAE tümü / 8+ | 896'ya çok yakın | – | 0,76 / 3,24 | 1,95 sn; 9 çevrilemeyen |
| D4 | SmolVLM-500M | Tam isabet / süre | Qwen'den 10 puan düşük | – | 0,535 / 0,54 sn | MAE 1,08; 8 çevrilemeyen |
| D4 | Qwen2-VL-2B | Tam isabet / süre | – | – | 0,630 / 0,30 sn | MAE 0,91; 4 çevrilemeyen |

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
- **Tutmadı:** Nesne varken "yes" oranını bicycle ve car için %80–90 bekliyorduk; car daha yüksek (%95,5), bicycle daha düşük (%66,7) çıktı. En yüksek uydurmayı car'da bekliyorduk, person'da çıktı.
- **Beklenenden iyi:** Sayımda tam isabeti yaklaşık %50, ortalama hatayı yaklaşık 2 bekliyorduk; %63,0 ve 0,91 çıktı.
- **Kısmen:** K1'de MAE çok az düştü; değişmez dediğimiz tam isabet 2'den 6'ya çıktı. 28 görüntü kesin sonuç için azdır.

## Süre ölçümü (15.12.2026)

İlk çalıştırmada D1'in 2. ve 3. ifadesi ile D2 için süre kaydedilmemişti. Bu süreler `grup11_sure_olcumu.ipynb` defteriyle, aynı ayarlarla ve aynı 200 kontrol görüntüsünde ayrıca ölçüldü (Colab Tesla T4). Karşılaştırma için 1. ifade de aynı oturumda yeniden ölçüldü. Süre, görüntü başına soru hazırlama ve cevap üretme süresidir (görüntü yükleme hariç). Ham veri: `sonuclar/sure_*.csv`.

| Deney | Ayar | Görüntü başına süre (medyan) | Aynı oturumdaki sonuç |
|---|---|---|---|
| D1 | İfade 1 | 0,28 sn | Tam isabet 0,630 |
| D1 | İfade 2 | 0,29 sn | Tam isabet 0,560 |
| D1 | İfade 3 | 0,30 sn | Tam isabet 0,615 |
| D2 | Greedy, üç tekrar | 0,30 sn | Tutarlılık 0,980 |
| D2 | Sıcaklık 0,7, üç tekrar | 0,30 sn | Tutarlılık 0,665 |

D1'in 600 cevabının hepsi ilk çalıştırmayla aynı çıktı. Sıcaklık 0,7 tutarlılığı 14.12.2026 tekrarındaki gibi 0,665 oldu; tablodaki 0,615 ilk geçerli çalıştırmadır ve değiştirilmedi. Ne ifade ne de örnekleme ayarı süreyi belirgin biçimde değiştiriyor.

## Süre ölçümü, kalan deneyler (22.12.2026)

4. ve 5. adım ile K1 ve K2'nin süresi ilk çalıştırmada kaydedilmemişti. `grup11_sure_olcumu_2.ipynb` defteri aynı soruları, aynı ayarlarla, aynı görüntülerde yeniden sorup süreyi kaydetti (Colab Tesla T4). Karşılaştırma için sayım sorusu da aynı oturumda ölçüldü. Ham veri: `sonuclar/sure2_*.csv`.

| Deney | Ayar | Görüntü başına süre (medyan) | Aynı oturumdaki sonuç |
|---|---|---|---|
| Adım 3 | Sayım, person (karşılaştırma) | 0,28 sn | 0,630 / 0,91 |
| Adım 4 | Var/yok, person | 0,30 sn | 193/200 ve 2/50 |
| Adım 4 | Var/yok, bicycle | 0,29 sn | 4/6 ve 1/194 |
| Adım 4 | Var/yok, car | 0,30 sn | 21/22 ve 3/178 |
| Adım 5 | person–chair, "left" | 0,31 sn | 38/52 |
| Adım 5 | person–chair, "right" | 0,32 sn | 40/52 |
| K1 | İki yarı, toplam süre | 0,36 sn | 6/28 / 3,74 |
| K2 | "Emin değilsen no", bicycle | 0,31 sn | 4/6 ve 1/194 |
| K2 | "Emin değilsen no", car | 0,32 sn | 20/22 ve 3/178 |

Sayım, var/yok, konum ve K2'deki 1354 cevabın hepsi ilk çalıştırmayla aynı çıktı. K1'in tek tek cevapları ilk çalıştırmada saklanmamıştı, bu kez saklandı; özet sonucu ilk çalıştırmayla aynı.

**K1 için not:** Yarılar sorulunca 28 görüntünün 5'inde, tam görüntüde ise 2'sinde cevap sayıya çevrilemedi. Yani yukarıdaki 3,96 ve 3,74 aynı görüntüler üzerinden hesaplanmadı. İkisinde de çevrilebilen 22 görüntüde MAE 3,86'dan 3,41'e iniyor.

## D deneyleri

- **D1, tutmadı:** En iyi ve en kötü ifade arasında 7 puan fark var. İki ifadeden yalnız birinin doğru bildiği 24 görüntünün 19'unda doğru bilen ifade 1.
- **D2, büyük ölçüde tuttu:** Sıcaklık 0,7'de tutarlılık %61,5. 8+ grubunda yalnız 1/28 görüntüde üç tekrar aynı sayıyı verdi.
- **D2 tekrarı:** Defter 14.12.2026'da baştan çalıştırıldığında sıcaklık 0,7 tutarlılığı 0,665 çıktı. Örnekleme rastgele olduğu için sayı çalıştırmadan çalıştırmaya değişiyor; tablodaki 0,615 ilk geçerli çalıştırmadır ve değiştirilmedi. O değer, `top_k` düzeltmesinden sonra D2 hücresi aynı oturumda yeniden çalıştırılınca çıktı; temiz oturumda iki kez (14.12 ve 15.12) 0,665 çıktı. Öteki kontrol sonuçları aynı çıktı.
- **D2 düzeltmesi:** İlk çalıştırmada sıcaklık 0,7 de 0,980 çıktı. Modelin varsayılan `top_k=1` ayarı örneklemeyi etkisiz bırakıyordu; `top_k=0, top_p=1` ile yeniden çalıştırıldı. Geçerli sonuç yukarıdakidir. Bu bir hata düzeltmesidir, kontrol kümesine bakılarak ayar seçilmemiştir.
- **D3, tuttu:** Kazanç 448'den 896'ya büyük, 896'dan 1344'e çok küçük; süre ise yaklaşık 3 katına çıkıyor. 8+ MAE'leri farklı sayıda çevrilemeyen cevap içerir (6, 10, 7). Özgün boyut dahil dört koşulda da çevrilebilen 16 görüntüde MAE 4,31 / 3,38 / 2,81'dir.
- **D4, tuttu:** Fark 9,5 puan. Küçük model daha hızlı da değil: görüntü başına 0,54 sn'ye karşı 0,30 sn.
