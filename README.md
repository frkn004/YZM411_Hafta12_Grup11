# Görsel Dil Modeliyle Sayım ve Ayrıntı: Cevap Ne Kadar Güvenilir?

**YZM 411 Bilgisayarlı Görü · 2026–2027 Güz · 12. hafta grup sunumu · Grup 11**

Furkan Sevinç, Nisa Duru, Muhammed Emin Erdağ, Mevlüt Kaya

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/frkn004/YZM411_Hafta12_Grup11/blob/main/grup11_vlm_sayim.ipynb)

Bir görsel dil modeline (Qwen2-VL-2B) COCO fotoğraflarını gösterip üç tür soru sorduk: Kaç kişi var? Bu nesne var mı? Kişi sandalyenin solunda mı? Cevapları COCO etiketleriyle, kişi sayımını ayrıca Faster R-CNN ile karşılaştırdık. Model eğitmedik; hazır modellerin cevabına ne zaman güvenilebileceğini ölçtük.

**İçindekiler:** [Kısa sonuç](#kısa-sonuç) · [Veri seti](#veri-seti) · [Modeller](#modeller) · [Adım adım ne yaptık?](#adım-adım-ne-yaptık) · [Sonuçlar](#sonuçlar) · [Kişisel deneyler](#kişisel-deneyler-d1d4) · [Süreler](#süreler) · [Hatalar](#hatalar-ve-düzeltme-denemeleri) · [Slaytlardaki fotoğraflar](#slaytlardaki-fotoğraflar) · [Çalıştırma](#çalıştırma) · [Dosyalar](#ödevde-istenenler-nerede) · [Eksikler](#bilinen-eksikler)

## Kısa sonuç

| Soru | Sonuç (kontrol kümesi) | Güvenilir mi? |
|---|---|---|
| Nesne var mı? | İnsan 193/200, araba 21/22 doğru; araba yokken 3/178 yanlış "yes" | Çoğunlukla. Bisiklet için örnek az (6) |
| Kaç kişi var? | Tam isabet %63,0; tek kişide %92, 8 ve üstünde %7 | Yalnız tek kişide iyi |
| Solunda mı? | %73 doğru; 52 fotoğrafın 18'inde "sol" ve "sağ" sorularına aynı cevap | Tek soruyla hayır |

## Veri seti

**COCO 2017 val** kullandık: 5.000 günlük hayat fotoğrafı ve içlerindeki nesnelerin insan eliyle işaretlenmiş etiketleri. "Doğru cevap" dediğimiz her şey bu etiketlerden gelir.

| Ne | İndirme linki | Boyut |
|---|---|---|
| Veri setinin sitesi | <https://cocodataset.org> | |
| Fotoğraflar | [val2017.zip](http://images.cocodataset.org/zips/val2017.zip) | yaklaşık 816 MB |
| Etiketler | [annotations_trainval2017.zip](http://images.cocodataset.org/annotations/annotations_trainval2017.zip) içindeki `instances_val2017.json` | yaklaşık 253 MB |
| Tek bir fotoğraf | `http://images.cocodataset.org/val2017/<12 haneli kimlik>.jpg`, örnek: [000000458325.jpg](http://images.cocodataset.org/val2017/000000458325.jpg) | |

**Elle indirmeniz gerekmez:** Defter etiketleri ve yalnız kullandığı fotoğrafları kendisi indirir. Fotoğraflar ödev kuralı gereği bu depoda yoktur; hangi fotoğrafları kullandığımız [`sonuclar/goruntu_kimlikleri.json`](sonuclar/goruntu_kimlikleri.json) dosyasındadır.

| Küme | Fotoğraf | Ne için? |
|---|---|---|
| Geliştirme | 50 | Soru cümlesini ve dedektör eşiğini seçmek |
| Kontrol | 200 | Sonuçları ölçmek. Ayar seçerken kullanılmadı |
| İnsansız | 50 | İnsan yokken modelin "var" deyip demediğine bakmak |
| Kişi–sandalye | 52 | "Solunda mı?" sorusu |

Geliştirme fotoğraflarının hiçbiri öteki kümelerde yoktur. Seçim rastgeledir ve tohum (seed) 411 ile sabitlenmiştir, yani defter her seferinde aynı fotoğrafları seçer.

## Modeller

| Model | Ne yapar? | Nerede kullandık? |
|---|---|---|
| [Qwen2-VL-2B-Instruct](https://huggingface.co/Qwen/Qwen2-VL-2B-Instruct) | Görsel dil modeli: fotoğrafı ve soruyu birlikte alır, yazıyla cevap verir | Ana model |
| [Faster R-CNN ResNet-50 FPN](https://docs.pytorch.org/vision/stable/models/faster_rcnn.html) | Dedektör: soru anlamaz, bulduğu her nesneyi kutu içine alır | Sayımda kıyas. Puanı 0,8 ve üstü kutular sayıldı |
| [SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | Daha küçük bir görsel dil modeli | Yalnız D4 |

Hiçbir modeli eğitmedik. Sürüm ve lisanslar: [`veri_ve_lisans.md`](veri_ve_lisans.md).

## Adım adım ne yaptık?

1. **Tahmin yazdık.** Deneylerden önce ne beklediğimizi [`tahminler.md`](tahminler.md) dosyasına yazıp ayrı commit olarak kaydettik.
2. **Fotoğrafları seçtik.** Her fotoğraftaki insan, bisiklet ve araba sayısını COCO etiketlerinden aldık. Tek tek işaretlenmemiş kalabalık etiketlerini (`iscrowd`) saymadık.
3. **Ayarları seçip dondurduk.** 50 geliştirme fotoğrafında üç soru cümlesini ve yedi dedektör eşiğini denedik. En iyileri: `How many people are in the image? Answer with a number.` ve 0,8.
4. **Cevabı sayıya çevirdik.** Cevapta tek bir sayı varsa onu aldık ("There are 3 people" → 3). "Many" gibi cevaplar çevrilemedi: tam isabette yanlış saydık, ortalama hataya katmadık.
5. **Kişi saydırdık.** 200 kontrol fotoğrafında Qwen2-VL ile Faster R-CNN'i karşılaştırdık.
6. **"Var mı?" diye sorduk.** İnsan, bisiklet ve araba için `Is there a … in the image? Answer yes or no.`
7. **"Solunda mı?" diye sorduk.** Ödevdeki kişi–araba çiftinde 26 uygun fotoğraf vardı, en az 30 gerekiyordu. Bu yüzden kişi–sandalye çiftini (52) kullandık. Aynı soruyu "sağında mı?" diye de sorduk.
8. **Tutarlılığa baktık.** Sayım sorusunu üç farklı cümleyle sorup aynı sayının çıkıp çıkmadığını ölçtük.
9. **Hataları inceledik** ve iki düzeltme denedik (K1, K2).
10. **Her üye tek bir ayarı değiştirdi** (D1–D4).

## Sonuçlar

**Kişi sayma, kontrol kümesi**

| Gerçek kişi sayısı | Fotoğraf | Qwen2-VL-2B tam isabet | Faster R-CNN tam isabet | Qwen2-VL-2B ortalama hata | Faster R-CNN ortalama hata |
|---|---|---|---|---|---|
| 1 | 84 | %92 | %88 | 0,08 | 0,12 |
| 2–3 | 50 | %68 | %66 | 0,43 | 0,44 |
| 4–7 | 38 | %34 | %47 | 1,27 | 0,79 |
| 8 ve üstü | 28 | %7 | %0 | 3,96 | 3,29 |
| **Tümü** | **200** | **%63,0** | **%62,5** | **0,91** | **0,77** |

*Tam isabet:* sayının birebir doğru olduğu fotoğrafların oranı. *Ortalama hata:* modelin ortalama kaç kişi yanıldığı. Kalabalık arttıkça model eksik sayıyor: 62 fotoğrafta eksik, yalnız 8 fotoğrafta fazla saydı. Tam isabetteki yarım puanlık fark, iki modelden birinin daha iyi olduğunu göstermez.

**Var mı, yok mu?**

| Nesne | Varken "yes" (doğru) | Yokken "yes" (uydurma) |
|---|---|---|
| İnsan | 193/200 = %96,5 | 2/50 = %4,0 |
| Araba | 21/22 = %95,5 | 3/178 = %1,7 |
| Bisiklet | 4/6 = %66,7 | 1/194 = %0,5 |

**Kişi sandalyenin solunda mı?** 52 fotoğrafın 38'inde (%73) doğru. "Sağında mı?" sorusunda 40'ında (%77) doğru. Ama 18 fotoğrafta iki soruya da aynı cevabı verdi; ikisi birden doğru olamaz.

**Aynı soru, üç farklı cümle:** 200 fotoğrafın 127'sinde (%63,5) üç cümle de aynı sayıyı verdi. Bu oran tek kişide %80, 8 ve üstünde %14.

Bütün satırlar, tahminler ve güven aralıkları: [`sonuc_tablosu.md`](sonuc_tablosu.md)

## Kişisel deneyler (D1–D4)

Her deneyde yalnız bir ayar değişti; fotoğraflar ve diğer ayarlar aynı kaldı.

### D1 – Soru cümlesi (Furkan Sevinç)

| Cümle | Tam isabet | Ortalama hata |
|---|---|---|
| How many people are in the image? Answer with a number. | %63,0 | 0,91 |
| Count the people in this image. Reply with only a number. | %56,0 | 1,08 |
| What is the total number of people visible in the image? Give a single integer. | %61,5 | 0,97 |

En çok 5 puan fark bekliyorduk, 7 puan çıktı: **tahmin tutmadı.** Soruyu nasıl sorduğumuz sonucu değiştiriyor.

### D2 – Rastgelelik (Nisa Duru)

| Ayar | Üç tekrarda da aynı sayı |
|---|---|
| Rastgelelik kapalı (greedy) | 196/200 = %98,0 |
| Sıcaklık 0,7 | 123/200 = %61,5 |

**Tahmin büyük ölçüde tuttu.** Kapalıyken üç tekrar hep aynıydı; eksik %2, sayıya çevrilemeyen 4 cevaptan geliyor. Sıcaklık açılınca kalabalık fotoğraflarda cevaplar dağılıyor: 8 ve üstü kişide 28 fotoğrafın yalnız 1'inde üç cevap aynı. Sıcaklık satırı rastgele olduğu için tekrar çalıştırınca %66,5 çıktı.

### D3 – Fotoğraf boyutu (Muhammed Emin Erdağ)

| Uzun kenar | Ortalama hata | 8 ve üstünde hata | Fotoğraf başına süre |
|---|---|---|---|
| 448 piksel | 1,11 | 5,32 | 0,17 sn |
| 896 piksel | 0,76 | 3,39 | 0,67 sn |
| 1344 piksel | 0,76 | 3,24 | 1,95 sn |

**Tahmin tuttu.** COCO fotoğrafları en fazla 640 piksel olduğu için 896'dan sonra büyütmek yeni ayrıntı eklemiyor, yalnız süreyi yaklaşık üç katına çıkarıyor.

### D4 – Model boyutu (Mevlüt Kaya)

| Model | Tam isabet | Ortalama hata | Fotoğraf başına süre |
|---|---|---|---|
| SmolVLM-500M | %53,5 | 1,08 | 0,54 sn |
| Qwen2-VL-2B | %63,0 | 0,91 | 0,30 sn |

**Tahmin tuttu:** fark 9,5 puan. Küçük model beklediğimizin aksine daha yavaş çıktı. Fotoğrafı parçalara bölüp işlemesi bunun nedeni olabilir; bunu ayrıca ölçmedik.

Üyelerin kendi açıklamaları: [`bireysel_notlar.md`](bireysel_notlar.md)

## Süreler

"Süre", modelin **bir fotoğrafa cevap vermesinin kaç saniye sürdüğüdür**. Her deneyde fotoğrafların ortanca değerini yazdık. Hepsi Google Colab'da, aynı tür ekran kartında (Tesla T4) ölçüldü.

| Ne ölçüldü? | Ayar | Süre |
|---|---|---|
| Sayım | Qwen2-VL-2B / Faster R-CNN | 0,30 / 0,12 sn |
| Var mı, yok mu? | İnsan / bisiklet / araba | 0,30 / 0,29 / 0,30 sn |
| Sol / sağ | "Solunda mı?" / "Sağında mı?" | 0,31 / 0,32 sn |
| K1 | Fotoğrafın iki yarısı, toplam | 0,36 sn |
| K2 | "Emin değilsen no de", bisiklet / araba | 0,31 / 0,32 sn |
| D1 | Birinci / ikinci / üçüncü cümle | 0,28 / 0,29 / 0,30 sn |
| D2 | Rastgelelik kapalı / sıcaklık 0,7 | 0,30 / 0,30 sn |
| D3 | 448 / 896 / 1344 piksel | 0,17 / 0,67 / 1,95 sn |
| D4 | SmolVLM-500M / Qwen2-VL-2B | 0,54 / 0,30 sn |

**Süreler neden çoğu deneyde neredeyse aynı?** Çünkü model de fotoğraf boyutu da aynı. Yalnız kısa soru cümlesi ya da cevabın nasıl seçildiği değişiyor; modelin yaptığı iş neredeyse değişmiyor. İşi artıran bir şey değişince süre de değişiyor: D3'te fotoğraf büyüyor, D4'te model değişiyor.

İlk çalıştırmada kaydedilmeyen süreler sonradan ayrı defterlerle ölçüldü: D1 ve D2 15.12.2026'da ([`grup11_sure_olcumu.ipynb`](grup11_sure_olcumu.ipynb)), var/yok, sol/sağ, K1 ve K2 22.12.2026'da ([`grup11_sure_olcumu_2.ipynb`](grup11_sure_olcumu_2.ipynb)). İkinci ölçümde karşılaştırılan 1354 cevabın hepsi ilk çalıştırmayla aynı çıktı. Aynı ayarın iki ölçümde 0,30 ve 0,28 sn çıkması normaldir.

## Hatalar ve düzeltme denemeleri

| Fotoğraf | Etiket | Modelin cevabı | Olası neden |
|---|---|---|---|
| [000000458325.jpg](http://images.cocodataset.org/val2017/000000458325.jpg) | 12 kişi | 1 | Öndeki kaykaycıyı saymış, uzaktaki kalabalığı atlamış görünüyor |
| [000000170116.jpg](http://images.cocodataset.org/val2017/000000170116.jpg) | 8 kişi | 0 | Kişiler buzdolabındaki fotoğraflarda; COCO onları da saymış |
| [000000416451.jpg](http://images.cocodataset.org/val2017/000000416451.jpg) | Bisiklet yok | "Yes" | Egzersiz bisikletini bisiklet sanmış görünüyor |
| [000000387387.jpg](http://images.cocodataset.org/val2017/000000387387.jpg) | İnsan etiketi yok | "Yes" | Otobüs camlarında insana benzeyen şekiller var; etiket eksik olabilir |

- **K1, fotoğrafı ikiye bölüp saydırmak:** 8 ve üstü kişi olan 28 fotoğrafta doğru sayısı 2'den 6'ya çıktı, ortalama hata yalnız 3,96'dan 3,74'e indi.
- **K2, "emin değilsen no de" eklemek:** Uydurma hiç azalmadı (araba 3/178, bisiklet 1/194), üstüne bir arabayı da kaçırdı.

Ayrıntı: [`hata_incelemesi.md`](hata_incelemesi.md)

## Slaytlardaki fotoğraflar

Sınıfta gösterdiğimiz slaytlarda COCO fotoğrafları var. Ödevde "veri görüntülerini herkese açık depoya yüklemeyin" dendiği için buradaki [slayt kopyasında](Grup11_Sunum_fotografsiz.pdf) fotoğrafların yerinde dosya adları duruyor. Fotoğrafları COCO'nun kendi sitesinden açabilirsiniz:

| Slayt | Fotoğraf |
|---|---|
| 1. Bu fotoğrafta kaç kişi var? | [000000458325.jpg](http://images.cocodataset.org/val2017/000000458325.jpg) |
| 4. Araba var mı? | [000000162732.jpg](http://images.cocodataset.org/val2017/000000162732.jpg), [000000365655.jpg](http://images.cocodataset.org/val2017/000000365655.jpg) |
| 5. Solunda mı? | [000000345252.jpg](http://images.cocodataset.org/val2017/000000345252.jpg) |
| 6. Üç yanlış | [000000458325.jpg](http://images.cocodataset.org/val2017/000000458325.jpg), [000000170116.jpg](http://images.cocodataset.org/val2017/000000170116.jpg), [000000416451.jpg](http://images.cocodataset.org/val2017/000000416451.jpg) |
| 7. Düzeltme denemeleri | [000000306139.jpg](http://images.cocodataset.org/val2017/000000306139.jpg) |
| 8. D1 | [000000007281.jpg](http://images.cocodataset.org/val2017/000000007281.jpg) |
| 9. D2 | [000000222458.jpg](http://images.cocodataset.org/val2017/000000222458.jpg) |
| 10. D3 | [000000187734.jpg](http://images.cocodataset.org/val2017/000000187734.jpg) |
| 11. D4 | [000000163640.jpg](http://images.cocodataset.org/val2017/000000163640.jpg) |

## Çalıştırma

1. Defteri en üstteki düğmeyle Google Colab'da açın.
2. **Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU** seçin.
3. **Tümünü çalıştır** deyin. Veri ve modeller kendiliğinden iner.
4. Sonuçlar `sonuclar/` klasörüne yazılır. Son hücre bu klasörü zip olarak indirir.

D1–D4 anahtarları 8. bölümde açıktır; birini atlamak için `False` yapın. Dört üye D1–D4'ü seçtiği için D5 çalıştırılmadı.

Kullanılan sürümler: torch 2.14.1, torchvision 0.29.1, transformers 5.27.1.

## Ödevde istenenler nerede?

| İstenen | Dosya |
|---|---|
| Slaytlar (12 slayt) | [`Grup11_Sunum_fotografsiz.pdf`](Grup11_Sunum_fotografsiz.pdf) |
| Çalışan defter | [`grup11_vlm_sayim.ipynb`](grup11_vlm_sayim.ipynb) |
| Deneylerden önce yazılan tahminler (ayrı, ilk commit) | [`tahminler.md`](tahminler.md) |
| Sonuç tablosu | [`sonuc_tablosu.md`](sonuc_tablosu.md) |
| Veri, sürüm ve lisans notu | [`veri_ve_lisans.md`](veri_ve_lisans.md) |
| Yapay zekâ beyanı | [`veri_ve_lisans.md`](veri_ve_lisans.md#yapay-zekâ-beyanı) |
| Hata incelemesi ve sınırlar | [`hata_incelemesi.md`](hata_incelemesi.md) |
| Her üyenin notu | [`bireysel_notlar.md`](bireysel_notlar.md) |
| Hazır model kontrolü (beş soru) | [Defter](grup11_vlm_sayim.ipynb), 7. bölüm |
| Kullanılan görüntülerin kimlik listesi | [`sonuclar/goruntu_kimlikleri.json`](sonuclar/goruntu_kimlikleri.json) |
| Ham cevaplar ve dondurulan ayarlar | [`sonuclar/`](sonuclar) |
| D1 ve D2 için sonradan yapılan süre ölçümü (15.12.2026) | [`grup11_sure_olcumu.ipynb`](grup11_sure_olcumu.ipynb) |
| Var/yok, sol/sağ, K1 ve K2 için süre ölçümü (22.12.2026) | [`grup11_sure_olcumu_2.ipynb`](grup11_sure_olcumu_2.ipynb) |

## Bilinen eksikler

- `tahminler.md` taslağında üyelerin tahminleri güncelleyebileceği yazıyor. Güncelleyen olmadı; dosya ilk commit'ten beri değişmedi ve bütün deneyler oradaki tahminlerle karşılaştırıldı.
- Yalnız 200 kontrol fotoğrafı ve tek ana model var. Bisiklet yalnız 6 fotoğrafta bulunuyor.
- 15 kontrol fotoğrafında COCO'nun tek tek saymadığı kalabalıklar da var; bunlarda gerçek sayı olduğundan düşüktür.
- Sayıya çevrilemeyen cevaplar ortalama hataya girmiyor. K1'de bunların sayısı 2'den 5'e çıktığı için önceki ve sonraki ortalama hata tam olarak aynı fotoğraflardan gelmiyor.
- Bazı ek ölçümler için önceden tahmin yazılmadı; bunlar sonuç tablosunda "yazılmadı" diye işaretli.

## Lisans ve yapay zekâ

Qwen2-VL-2B ve SmolVLM-500M Apache 2.0, COCO etiketleri CC BY 4.0 lisanslıdır. COCO fotoğrafları Flickr koşullarına tabidir. Bu çalışmada Claude kullanıldı; hangi işlerde ve dosyalarda kullanıldığı ile nasıl doğrulandığı [yapay zekâ beyanında](veri_ve_lisans.md#yapay-zekâ-beyanı) yazılıdır.
