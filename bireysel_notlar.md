# Bireysel notlar

Bütün deneyler 200 kontrol görüntüsünde, Colab Tesla T4 üzerinde, 411 tohumuyla yapıldı. Deneyler Claude yardımıyla hazırlanıp çalıştırıldı, bu notların ilk taslağını da Claude hazırladı; ayrıntısı `veri_ve_lisans.md` içindeki yapay zekâ beyanındadır.

## Furkan Sevinç – D1 – İstem ifadesi

- **Deney ve dosya/hücre:** Aynı "kaç kişi var" sorusu üç farklı cümleyle soruldu. Model (Qwen2-VL-2B), görüntüler ve greedy ayarı aynı kaldı, yalnız cümle değişti. Defterde 4.4 ve 8. bölümün D1 hücresi; ham cevaplar `sonuclar/tutarlilik.csv`.
- **Önceki tahmin:** Üç cümle arasındaki fark 5 puanı geçmez.
- **Ölçülen sonuç:** Tam isabet "How many…" ile %63,0, "Count the…" ile %56,0, "What is the total number…" ile %61,5. Ortalama hata sırasıyla 0,91, 1,08 ve 0,97 kişi. İlk çalıştırmada süre yalnız ilk cümle için kaydedilmişti (0,30 sn). 15.12.2026'da üç cümle aynı oturumda ölçüldü: görüntü başına 0,28, 0,29 ve 0,30 sn. Bu ölçümde 600 cevabın hepsi ilk çalıştırmayla aynı çıktı.
- **Açıklama:** Tahmin tutmadı, fark 7 puan çıktı. "Count the…" diğerlerinden daha çok eksik sayıyor: ortalamada gerçeğin 1,04 kişi altında kalıyor, üçüncü cümlede bu 0,49. Sekiz ve üstü kişi olan 28 görüntünün hiçbirini bilemedi. Tek kişilik görüntülerde bile üç cümle 84 görüntünün 67'sinde aynı cevabı verdi. Bu, modelin kişileri tek tek saymak yerine genel izlenimle sayı söylediğini düşündürüyor; ama bu bir yorum, deney bunu doğrudan ölçmüyor.
- **Sonraki kontrol:** Aynı görüntüde üç cümlenin verdiği sayıların ortancasını almak ve bunun tek cümleden iyi olup olmadığına bakmak.

## Nisa Duru – D2 – Örnekleme

- **Deney ve dosya/hücre:** Aynı soru her görüntü için üçer kez soruldu; önce greedy, sonra sıcaklık 0,7 ile. Yalnız örnekleme ayarı değişti. Defterde 8. bölümün D2 hücresi; ham cevaplar `sonuclar/d2_None.csv` ve `sonuclar/d2_0.7.csv`.
- **Önceki tahmin:** Greedy %100 tutarlı olur; sıcaklık 0,7'de tutarlılık %65 civarına iner ve düşüş kalabalık görüntülerde toplanır.
- **Ölçülen sonuç:** Greedy %98,0 (196/200), sıcaklık 0,7 %61,5 (123/200). Sıcaklık 0,7'de tek kişilik görüntülerin 73/84'ünde, sekiz ve üstü kişi olanların ise yalnız 1/28'inde üç cevap aynı. Süre ilk çalıştırmada kaydedilmemişti; 15.12.2026'da ayrıca ölçüldü: görüntü başına greedy'de 0,30, sıcaklık 0,7'de 0,30 sn. Yani örnekleme süreyi değiştirmiyor.
- **Açıklama:** Tahmin büyük ölçüde tuttu. Greedy'de de üç tekrar hep aynıydı; %2'lik eksik, "many" gibi sayıya çevrilemeyen 4 cevaptan geliyor. Sıcaklık açılınca model emin olmadığı yerde farklı sayılar seçiyor, kalabalıkta da emin değil. İlk çalıştırmada iki ayar da %98 çıkmıştı. Nedeni, modelin varsayılan `top_k=1` ayarının rastgeleliği kapatmasıydı; `top_k=0` ve `top_p=1` ile tekrarlandı ve bu düzeltme sonuç tablosuna yazıldı. Defter 14.12.2026'da baştan çalıştırılınca sıcaklık 0,7 sonucu %66,5 çıktı. Yani bu sayı birkaç puan oynayabiliyor, ama greedy ile arasındaki büyük fark sürüyor.
- **Sonraki kontrol:** Üç cevabın birbirinden farklı çıkmasını "bu sayıya güvenme" uyarısı olarak kullanmak ve uyarı verilmeyen görüntülerde isabetin ne kadar arttığını ölçmek.

## Muhammed Emin Erdağ – D3 – Çözünürlük

- **Deney ve dosya/hücre:** Görüntünün uzun kenarı 448, 896 ve 1344 piksele getirilip aynı soru soruldu. Yalnız görüntü boyutu değişti. Defterde 8. bölümün D3 hücresi; ham cevaplar `sonuclar/d3_448.csv`, `d3_896.csv`, `d3_1344.csv`.
- **Önceki tahmin:** 448'den 896'ya çıkınca kalabalıkta hata azalır, 896'dan 1344'e kazanç çok az olur.
- **Ölçülen sonuç:** Ortalama hata 1,11, 0,76 ve 0,76 kişi. Sekiz ve üstü grupta 5,32, 3,39 ve 3,24. Tam isabet %58,5, %60,0 ve %62,5. Görüntü başına süre 0,17, 0,67 ve 1,95 sn.
- **Açıklama:** Tahmin tuttu. Küçük görüntüde uzaktaki insanlar birkaç piksele iniyor ve model onları kaçırıyor. COCO fotoğrafları en fazla 640 piksel olduğu için 896'dan sonrası yeni ayrıntı eklemiyor, süre ise yaklaşık üç katına çıkıyor. Ortalama hataya dikkatli bakmak gerekiyor: sayıya çevrilemeyen cevaplar hesaba girmiyor ve sayıları eşit değil (7, 12 ve 9). 896'da bunların 10'u kalabalık grupta.
- **Sonraki kontrol:** Çevrilemeyen cevapları azaltmak için isteme "tahminin olsa da tek bir sayı yaz" eklemek ve üç boyutu eşit koşulda yeniden karşılaştırmak.

## Mevlüt Kaya – D4 – Model boyutu

- **Deney ve dosya/hücre:** Aynı soru ve aynı görüntüler SmolVLM-500M ile Qwen2-VL-2B'ye verildi. Yalnız model değişti. Defterde 8. bölümün D4 hücresi; ham cevaplar `sonuclar/d4_SmolVLM-500M.csv` ve `sonuclar/d4_Qwen2-VL-2B.csv`.
- **Önceki tahmin:** Qwen2-VL-2B yaklaşık 10 puan önde olur; süre farkı, parametre farkının düşündürdüğünden az olur.
- **Ölçülen sonuç:** Tam isabet SmolVLM'de %53,5, Qwen'de %63,0. Ortalama hata 1,08 ve 0,91 kişi. Görüntü başına süre 0,54 ve 0,30 sn. Sayıya çevrilemeyen cevap 8 ve 4.
- **Açıklama:** İsabet tahmini tuttu, fark 9,5 puan. Tek kişilik görüntülerde iki model yakın (72/84 ve 77/84); fark en çok 2–3 kişide açılıyor (26/50 ve 34/50). Sekiz ve üstünde ikisi de başarısız: 1/28 ve 2/28. Küçük modelin daha yavaş çıkmasını beklemiyorduk. Olası neden, SmolVLM'in görüntüyü parçalara bölüp her parçayı ayrıca işlemesi. Yani az parametre, bu kurulumda daha hızlı model demek olmadı.
- **Sonraki kontrol:** SmolVLM'de görüntü bölmeyi kapatıp süreyi ve isabeti yeniden ölçmek. Süre düşerse yavaşlığın nedeni doğrulanmış olur.
