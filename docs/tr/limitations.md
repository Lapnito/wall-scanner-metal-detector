# MetalHunt sınırlamaları

Geliştirici (lapnito.cz s.r.o.) tarafından güncel tutulur. 2026-11-27 tarihinde mağazalarla karşılaştırılarak doğrulandı.

## MetalHunt neleri bulamaz?

MetalHunt altın, gümüş, bakır, alüminyum veya pirinç bulamaz. Telefonun manyetometresi yalnızca ferromanyetik malzemelere tepki verir: demir, çelik ve nikel. Google Play sayfasına göre hiçbir telefondaki hiçbir uygulama diğer metalleri bulamaz.

## MetalHunt ahşap dikmeleri bulabilir mi?

Ahşabın kendisini bulamaz. README'ye göre ahşap manyetik değildir; bu yüzden ahşap dikme yalnızca içindeki çelik çiviler, vidalar veya bağlantı elemanları sayesinde görünür.

## MetalHunt bir şeyin ne kadar derinde olduğunu ölçer mi?

Hayır. MetalHunt derinliği değil, manyetik alan şiddetini ölçer. Güçlü bir ölçüm, yüzeye yakın küçük bir nesneden de, daha derindeki büyük bir nesneden de gelebilir.

## MetalHunt bir güvenlik cihazı mı?

Hayır. Google Play sayfasına göre MetalHunt tıbbi bir cihaz ya da güvenlik cihazı değildir; sayfada ayrıca şöyle yazar: delmeden önce her zaman gerçek bir duvar dedektörüyle kontrol edin.

## Bir kabloda elektrik olup olmadığını MetalHunt ile kontrol edebilir miyim?

Hayır. Bakır kablo ferromanyetik değildir ve README'nin kendisi de EMF ölçümünün yaklaşık olduğunu ve gerçek bir voltaj test cihazının yerini tutmadığını söyler. Her türlü elektrik işi için voltaj test cihazı kullanın.

## MetalHunt ölçümü ne zaman güvenilmezdir?

- Kalibrasyondan önce. Uygulama sekiz hareketini onaylayana kadar boş bir masada bile metal bulmuş gibi görünebilir.
- Wall Map'te (duvar haritası) düzensiz hızla tarandığında. Wall Map beta aşamasındadır ve satırları mesafeye göre değil zamana göre böler.
- Mıknatıslı bir telefon kılıfıyla veya telefonun yakınında bir mıknatısla. README'ye göre bu, sensörü doygunluğa ulaştırır ve uygulama bir doygunluk uyarısı gösterir.
- Paslanmaz çelikte. README'ye göre kalitesine bağlı olarak yalnızca bazen algılanır.
- Bazı Android telefonlarda. README'ye göre manyetometre doğruluğu Android cihazlar arasında değişir.

## EMF Inspector sonucu nasıl okunmalı?

EMF Inspector (elektromanyetik alan denetçisi), bir manyetik alan ölçümünü o alet için yayınlanmış tipik aralığın yanında gösterir. Bu bir karşılaştırmadır, sağlık değerlendirmesi değildir; MetalHunt tıbbi bir cihaz değildir.

## Ne zaman başka bir araç daha iyi bir seçimdir?

- Delmeden önce: mağaza sayfasının dediği gibi gerçek bir duvar dedektörü.
- Altın, gümüş veya diğer demir dışı metaller için: README, darbe indüksiyonlu (pulse induction) bir metal dedektörünü önerir.
- Elektrikli kablolar için: voltaj test cihazı.

Uygulamanın neler yapabildiği için [özellikler](features.md) sayfasına bakın.
