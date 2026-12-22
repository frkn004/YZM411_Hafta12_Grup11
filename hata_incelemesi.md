# Hata incelemesi (kontrol kümesi)

Görüntüler depoya konmaz; dosya adlarıyla COCO 2017 val içinden açılabilir.

**1. `000000458325.jpg` – gerçek 12 kişi, cevap 1.** Önde kaykay süren bir kişi, yolun sonunda uzakta küçük bir kalabalık var. Model yalnız öne çıkan kişiyi saymış görünüyor. Görüntüyü bölerek saymak küçük kişileri büyüteceği için K1 ile denendi: 8+ grubunda MAE 3,96'dan 3,74'e indi, yani sorun büyük ölçüde sürüyor. Bu görüntüde de düzelmedi: sol yarıda model sayı vermedi ("several people"), sağ yarıda 1 dedi.

**2. `000000170116.jpg` – gerçek 8 kişi, cevap 0.** Görüntü bir buzdolabı kapağı; etiketlenen "kişiler" üzerindeki fotoğraflarda. Hata kısmen tanım farkıdır: COCO resimdeki insanı da sayar, model saymamış. Sonraki kontrol, isteme "fotoğraf ve posterdekiler dahil" ifadesini eklemek olabilir (denenmedi).

**3. `000000416451.jpg` – bisiklet yok, cevap "Yes".** Görüntüde bir egzersiz bisikleti var; biçim benzerliği uydurmaya yol açmış görünüyor. "Emin değilsen no de" istemi (K2) bicycle uydurmasını 1/194'te bıraktı, yani istem bu hatayı düzeltmedi.

**4. `000000387387.jpg` – person etiketi yok, cevap "Yes".** Okul otobüsünün pencerelerinde insan başına benzeyen şekiller var. Bu örnek model hatası değil, eksik etiket olabilir.

## Sınırlar
- Kontrolde bisiklet yalnız 6, araba 22 görüntüde var; bu sınıfların doğru "yes" oranları belirsizdir.
- Ana kümede her görüntüde insan olduğundan person uydurması 50 ek görüntüyle ölçüldü.
- Tam bir kişi ve bir araba içeren uygun görüntü 26 çıktı (30'dan az); mekânsal soruda person–chair (52) kullanıldı.
- Gerçek sol/sağ bilgisi yalnız kutu merkezinden gelir; merkezler yakınken soru insan için de belirsizdir.
- 15 kontrol görüntüsünde person için `iscrowd` etiketi de var; bunlarda gerçek sayı olduğundan düşüktür.
- Çevrilemeyen cevaplar MAE'ye girmediği için VLM'nin MAE'si biraz iyimserdir.
