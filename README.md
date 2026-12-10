# Zimmet Takip

Zimmetli ve zimmetsiz malzemeyi, bulundukları yerle (oda, bölge, dolap, bölme) birlikte
izlemek için tek dosyalık bir web uygulaması.

## Bu depoda veri yoktur

Burada yalnız **programın kendisi** (`index.html`, ~100 KB) durur. Zimmet listesi, malzeme
listesi, kroki ve fotoğraflar **kullanıcının kendi bilgisayarındaki bir klasörde** tutulur;
hiçbir zaman sunucuya ya da bu depoya gönderilmez.

## Kullanım

1. Uygulamayı yayımlandığı adresten açın.
2. Açılışta **Bir klasör seçin** deyip bilgisayarınızda boş bir klasör gösterin.
   Uygulama oraya `veri.json` ve `foto\` klasörünü yazar.
3. Elinizde hazır bir veri klasörü varsa onu gösterin; ya da **Daha önce aldığım yedeği aç**
   ile bir yedek dosyasından başlayın.

Verinizi başkasıyla paylaşmak için klasörü sıkıştırıp gönderin. Karşı taraf uygulamayı açıp
o klasörü gösterir.

**Birleştirme yoktur:** bir klasörü açmak kendi verinizin yerine geçer. İki kişi aynı veriyi
aynı anda düzenlerse biri ötekinin değişikliklerini ezer.

## Klasör seçimi hangi tarayıcılarda var

Klasör seçme özelliği (File System Access API) **masaüstü Chrome, Edge ve Opera**'da
çalışır; Firefox, Safari ve telefon tarayıcılarında yoktur. Oralarda uygulama veriyi
tarayıcının kendi deposunda tutar — bu durumda **Dışa aktar** ile düzenli yedek almak
kullanıcının sorumluluğundadır.

Klasör seçimi güvenli bağlam ister: uygulama HTTPS bir adresten (ya da `localhost`'tan)
açılmalıdır; dosyayı çift tıklayarak açmak yetmez.
