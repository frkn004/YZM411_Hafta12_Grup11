# Görsel Dil Modeliyle Sayım ve Ayrıntı: Cevap Ne Kadar Güvenilir?

**YZM 411 Bilgisayarlı Görü · 2026–2027 Güz · 12. hafta grup sunumu · Grup 11**

Furkan Sevinç, Nisa Duru, Muhammet Erdağ, Mevlüt Kaya

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/frkn004/YZM411_Hafta12_Grup11/blob/main/grup11_vlm_sayim.ipynb)

Bir görsel dil modeline (Qwen2-VL-2B) COCO fotoğraflarını gösterip üç tür soru sorduk: Kaç kişi var? Bu nesne var mı? Kişi sandalyenin solunda mı? Cevapları COCO etiketleriyle, kişi sayımını ayrıca Faster R-CNN ile karşılaştırdık. Model eğitmedik; hazır modellerin cevabına ne zaman güvenilebileceğini ölçtük.

## Kısa sonuç

| Soru | Sonuç (kontrol kümesi) | Güvenilir mi? |
|---|---|---|
| Nesne var mı? | İnsan 193/200, araba 21/22 doğru; araba yokken 3/178 yanlış "yes" | Çoğunlukla. Bisiklet için örnek az (6) |
| Kaç kişi var? | Tam isabet %63,0; tek kişide %92, 8 ve üstünde %7 | Yalnız tek kişide iyi |
| Solunda mı? | %73 doğru; 52 fotoğrafın 18'inde "sol" ve "sağ" sorularına aynı cevap | Tek soruyla hayır |

Kişi sayımında dedektörle karşılaştırma (200 fotoğraf):

| Gerçek kişi sayısı | Fotoğraf | Qwen2-VL-2B tam isabet | Faster R-CNN tam isabet |
|---|---|---|---|
| 1 | 84 | %92 | %88 |
| 2–3 | 50 | %68 | %66 |
| 4–7 | 38 | %34 | %47 |
| 8 ve üstü | 28 | %7 | %0 |
| **Tümü** | **200** | **%63,0** | **%62,5** |
| Ortalama mutlak hata | | 0,91 kişi | 0,77 kişi |

## Tek değişkenli deneyler

| Deney | Üye | Değişen ayar | Sonuç | Tahmin |
|---|---|---|---|---|
| D1 | Furkan Sevinç | Soru cümlesi (üç ifade) | Tam isabet %63,0 / %56,0 / %61,5 | Tutmadı |
| D2 | Nisa Duru | Greedy / sıcaklık 0,7 | Üç tekrarda aynı sayı: %98,0 / %61,5 | Büyük ölçüde tuttu |
| D3 | Muhammet Erdağ | Uzun kenar 448 / 896 / 1344 | Ortalama hata 1,11 / 0,76 / 0,76 kişi | Tuttu |
| D4 | Mevlüt Kaya | SmolVLM-500M / Qwen2-VL-2B | Tam isabet %53,5 / %63,0 | Tuttu |

Ayrıntılı tablo: [`sonuc_tablosu.md`](sonuc_tablosu.md)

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

## Yöntem

- **Veri:** COCO 2017 val. Tohum 411 ile 50 geliştirme ve 200 kontrol görüntüsü seçildi. İnsan uydurması için 50 insansız, konum sorusu için 52 kişi–sandalye görüntüsü eklendi.
- **Ayar seçimi:** Soru cümlesi ve dedektör eşiği (0,8) yalnız geliştirme kümesinde seçilip donduruldu.
- **Sayıya çevirme:** Cevapta tek bir sayı varsa o alındı. Çevrilemeyen cevap (4/200) tam isabette yanlış sayıldı, ortalama hataya katılmadı.
- **Donanım:** Google Colab, Tesla T4.

## Çalıştırma

1. Defteri yukarıdaki düğmeyle Google Colab'da açın.
2. Çalışma zamanı türünü **T4 GPU** seçin.
3. Tüm hücreleri çalıştırın. Veri ve modeller kendiliğinden iner.

D1–D4 anahtarları 8. bölümde açıktır; birini atlamak için `False` yapın. D5 çalıştırılmadı, çünkü dört üye D1–D4'ü seçti. Sıcaklık 0,7 satırı rastgele örnekleme kullandığı için her çalıştırmada birkaç puan değişebilir.

## Görüntüler

COCO fotoğrafları bu depoda yer almaz. Slaytların bu kopyasında da fotoğrafların yerinde yalnız dosya adları vardır; sınıfta fotoğraflı sürüm sunulur. Hata incelemesindeki örnekler COCO'nun kendi sitesinden açılabilir:

- [000000458325.jpg](http://images.cocodataset.org/val2017/000000458325.jpg): etiket 12 kişi, cevap 1
- [000000170116.jpg](http://images.cocodataset.org/val2017/000000170116.jpg): etiket 8 kişi, cevap 0
- [000000416451.jpg](http://images.cocodataset.org/val2017/000000416451.jpg): bisiklet yok, cevap "Yes"
- [000000387387.jpg](http://images.cocodataset.org/val2017/000000387387.jpg): insan etiketi yok, cevap "Yes"

## Bilinen eksikler

- Var/yok (adım 4), konum (adım 5) ile K1 ve K2 kontrollerinde görüntü başına süre kaydedilmedi.
- K1'in (görüntüyü ikiye bölme) tek tek cevapları saklanmadı, yalnız özet sonucu var.
- Bazı ek ölçümler için önceden tahmin yazılmadı; bunlar sonuç tablosunda "yazılmadı" diye işaretli.
- Diğer sınırlar: [`hata_incelemesi.md`](hata_incelemesi.md#sınırlar)

## Lisans ve yapay zekâ

Qwen2-VL-2B ve SmolVLM-500M Apache 2.0, COCO etiketleri CC BY 4.0 lisanslıdır. Bu çalışmada Claude kullanıldı; hangi işlerde ve hangi dosyalarda kullanıldığı ile nasıl doğrulandığı [yapay zekâ beyanında](veri_ve_lisans.md#yapay-zekâ-beyanı) yazılıdır.
