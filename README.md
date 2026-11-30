# Depo Operasyon Merkezi | Workcube ERP WMS

Kurumumuzda kullandığımız **Workcube ERP’ye entegre olarak geliştirilen** depo operasyon modülü. Bilgisayar, tablet ve el terminalinden sipariş toplama, raf yönetimi, depolar arası sevk, iç talep karşılama, sayım ve sarf işlemlerini yürütmek için hazırlanmıştır.

Bu depo yalnızca portföy amaçlıdır. Kaynak kod, veritabanı betikleri, kurulum paketleri ve çalıştırılabilir uygulama paylaşılmaz. Aşağıdaki ekran görüntüleri anonimleştirilmiş örneklerdir; güncel sürümün bütün ekranlarını kapsamaz.

## Modüller

| Modül | İşlev |
| --- | --- |
| Satış Siparişi | Açık siparişleri arama, sıralama ve toplama durumunu izleme. |
| Ürün Toplama | Ürün kodu, barkod, lot ve raf üzerinden seçim; yalnızca siparişte bulunan ürünleri toplama, eklenen satırları düzenleme. |
| Raf Değişimi | Yetkili olunan depolarda stok kontrolüyle raflar arasında taşıma. |
| Depolar Arası | Sevk, referans ve lot üzerinden arama; bekleyen ve teslim alınan sevkleri izleme. |
| İç Talep | Workcube’da oluşturulan talepleri toplama, taslak saklama ve depolar arası sevk oluşturma. |
| Ürün Arama | Ürün kodu, barkod, lot veya raf üzerinden stok konumunu ve miktarını inceleme. |
| Sayım | Sayım fişi hazırlama; tamamlanan sayımları yalnızca görüntüleme. |
| Sarf | Lot üzerinden ürün bulma; depo, raf ve zorunlu belge açıklamasıyla sarf fişi hazırlama. |
| Yetki Yönetimi | Modül erişimi ve birden fazla depo yetkisini tek formdan yönetme. |

## İç talep ve sevk

Talepler Workcube tarafında oluşturulur. Talep numarası, bağlı sevk numarası veya lot üzerinden aranabilir; depo ve karşılanma durumuna göre filtrelenir. Tamamı karşılanan talepler varsayılan listede gösterilmez.

Toplanan ürünler taslak olarak saklanabilir. Tam veya açıkça seçilen kısmi karşılama için yeni bir depolar arası sevk oluşturulur. Sevk edilmiş kayıtlar yalnızca görüntülenir; eksik kalan miktarlar daha sonra ayrı bir sevkle karşılanabilir.

Çıkış deposu kullanıcının yetkisine göre seçilir. Giriş deposu, yönetimde iç talep kullanımına açılmış depolardan seçilebilir. **Teslim alma otomatik yapılmaz**; giriş deposunda yetkili kullanıcı ayrıca teslim alır.

## Stok ve izlenebilirlik

- Depo bazlı net stok, gönderilebilecek miktarın temel kontrolüdür.
- Lot zorunludur. Ürünün stok bulunan lotları ve lota bağlı rafları seçimde gösterilir.
- Kullanılabilir lot rafı bulunmadığında çıkış deposundaki raflar seçilebilir; gerekli durumda lot elle girilebilir.
- Lot ve raf bazında eksi stok kuralları yönetimden ayrı ayrı ayarlanır.
- Ürün aramasında depo seçilmezse genel stoklar, seçilirse ilgili depo incelenir. Lot araması ilgili lotun stok ve konumlarına odaklanır.
- Sipariş toplama stok düşümü oluşturmaz; stok hareketi Workcube belge süreciyle gerçekleşir.

## Sade yetki yönetimi

Her modülde kullanıcı tek satırda, yetkili olduğu depolar yanında görünür. Kullanıcılar ad veya ID ile filtrelenebilir.

**Kullanıcıya Yetki Ver → Kullanıcı ID → Erişim → Depolar → Kaydet**

Modül erişimi ve çoklu depo seçimi birlikte kaydedilir. Düzenle mevcut kapsamı açar; erişimi kapatmak depo seçimlerini korur. Ekleme ve düzenleme formu ihtiyaç olduğunda açılır. Ekran bilgisayarda yan yana, tablet ve terminalde ekran genişliğine uygun yerleşir.

Tamamlanan sayımlar depo operasyon ekranından düzenlenemez; yalnızca görüntülenir.

## Ekran örnekleri

### Satış siparişleri

![Satış siparişleri ekranı](satis-siparisleri.png)

### Ürün toplama

![Mobil ürün toplama ekranı](urun-toplama.png)

### Depolar arası sevk

![Mobil depolar arası sevk ekranı](depolar-arasi-sevk.png)

### Sarf

Lot üzerinden ürün bulunur; varsa son kullanma tarihi alınır. Son kullanma tarihi zorunlu değildir. Belge açıklaması zorunludur.

![Sarf ekranı](sarf.png)

## Proje hakkında

İş akışları Workcube ERP ile bütünleşik çalışacak şekilde geliştirilmiştir. Bu çalışma kurum içi bir uyarlamadır; Workcube’un resmî ürünü veya dağıtımı değildir. Burada sunulan içerik işlevlerin ve arayüz çalışmalarının tanıtımıyla sınırlıdır.
