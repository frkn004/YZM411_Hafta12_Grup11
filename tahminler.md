# Grup 11 – Tahminler

Bu dosya hiçbir deney çalıştırılmadan önce yazılmıştır (12.12.2026).
Taslak, üretici yapay zekâ (Claude) yardımıyla hazırlanmıştır. D1–D5 tahminlerini, deneyi yapacak üye çalıştırmadan önce okuyup kendi tahminiyle günceller ve ayrı commit atar.

Ana model: Qwen2-VL-2B-Instruct (greedy). Karşılaştırma: torchvision Faster R-CNN ResNet-50 FPN.

## Adımlar

**Adım 2 – Cevabı sayıya çevirme.** İstemde "Answer with a number" geçtiği için cevapların en az %98'inin sayıya çevrilebileceğini bekliyoruz. Çevrilemeyenlerin çoğunlukla kalabalık sahnelerde "many" gibi cevaplar olacağını düşünüyoruz.

**Adım 3 – Sayım.** Modelin person tam isabet oranını yaklaşık %50, ortalama mutlak hatasını yaklaşık 2 bekliyoruz; isabet 1 kişide %85 civarındayken 8 ve üstünde %10'un altına düşer. Faster R-CNN'in tam isabeti benzer, ortalama mutlak hatası ise daha düşük olur, çünkü her nesneyi ayrı kutuyla sayar.

**Adım 4 – Var/yok.** Nesne varken "yes" oranını person için %95'in üstünde, bicycle ve car için %80–90 bekliyoruz; kaçanlar küçük nesneler olur. Nesne yokken "yes" (uydurma) oranının %10'un altında kalacağını, en yüksek oranın sokak sahneleri yüzünden car sınıfında çıkacağını düşünüyoruz.

**Adım 5 – Mekânsal ilişki.** Doğruluğu yaklaşık %65 bekliyoruz; yani şanstan iyi ama var/yok sorusundan belirgin biçimde kötü. Modelin "yes" demeye eğilimli olacağını, hataların çoğunun yanlış "yes" olacağını düşünüyoruz.

**Adım 6 – Tutarlılık.** Üç ifadede de aynı sayının verildiği görüntü oranını yaklaşık %70 bekliyoruz. Tutarsızlıklar 4 ve üstü kişi içeren görüntülerde toplanır.

## Hata incelemesinden sonraki kontroller

**K1 – Görüntüyü ikiye bölerek sayma (8+ grubu).** Sol ve sağ yarıyı ayrı sayıp toplamanın ortalama mutlak hatayı azaltacağını bekliyoruz, çünkü model kalabalıkta eksik sayar. Ortadan kesilen kişiler iki kez sayılabileceği için tam isabet oranı pek değişmez.

**K2 – "Emin değilsen no de" istemi (bicycle, car).** Uydurma "yes" oranının düşeceğini bekliyoruz. Bunun bedeli olarak doğru "yes" oranı da birkaç puan azalır.

## Tek değişkenli deneyler

**D1 – İstem ifadesi.** Üç ifade arasında tam isabet farkının 5 puanı geçmeyeceğini bekliyoruz. İfade tek tek cevapları değiştirir ama ortalama başarıyı az etkiler.

**D2 – Örnekleme.** Greedy üç tekrarda %100 tutarlı olur, çünkü rastgelelik yoktur. Sıcaklık 0,7'de tutarlılığın %65 civarına ineceğini, düşüşün kalabalık görüntülerde yoğunlaşacağını bekliyoruz.

**D3 – Çözünürlük.** 448'den 896'ya çıkınca 8+ grubunda hata azalır. 896'dan 1344'e kazanç çok az olur, çünkü COCO görüntüleri en fazla 640 pikseldir ve büyütme yeni ayrıntı eklemez.

**D4 – Model boyutu.** Qwen2-VL-2B'nin tam isabetinin SmolVLM-500M'den yaklaşık 10 puan yüksek olacağını bekliyoruz. SmolVLM-500M görüntüyü parçalara böldüğü için süre farkı, parametre farkının düşündürdüğünden az olur.

**D5 – Örnekli istem.** 1 ve 3 örnek eklemenin tam isabeti artırmayacağını, hatta birkaç puan düşürebileceğini bekliyoruz. Küçük model örnek görüntülerdeki sayıyı kopyalamaya eğilimli olabilir.
