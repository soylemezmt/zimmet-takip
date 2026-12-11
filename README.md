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

**Birleştirme yoktur:** bir klasörü açmak kendi verinizin yerine geçer.

## Ortak çalışma

Klasörü Google Drive ya da OneDrive içinde tutarsanız, aynı klasörü seçen herkes aynı veriyle
çalışır. Aynı anda **tek kişi yazabilir**: klasöre yazılan `kilit.json` dosyası, düzenlemeyi
kimin yaptığını söyler; ötekiler görüntüleme kipinde kalır ve sıra kendilerine geçince
devralır. Ayrıntısı uygulamadaki **? Yardım** kılavuzunda.

## Yardım ve anlatım videoları

Üst satırdaki **? Yardım** düğmesi (ya da F1) adım adım kullanım kılavuzunu açar. Kılavuzun
**her bölümünde** Türkçe seslendirmeli, alt yazılı bir anlatım videosu vardır; ilk bölümdeki
iki dakikalık tanıtım videosu programın ne işe yaradığını topluca anlatır.

Videolar `video/` klasöründedir ve **kurgusal örnek veriyle** çekilmiştir — gerçek kişi, sicil
ya da fotoğraf içermez. Seslendirme Windows'un kendi Türkçe sesiyle çevrimdışı üretilir;
üretim betikleri `kaynak/video/` altındadır.

## Klasör seçimi hangi tarayıcılarda var

Klasör seçme özelliği (File System Access API) **masaüstü Chrome, Edge ve Opera**'da
çalışır; Firefox, Safari ve telefon tarayıcılarında yoktur. Oralarda uygulama veriyi
tarayıcının kendi deposunda tutar — bu durumda **Dışa aktar** ile düzenli yedek almak
kullanıcının sorumluluğundadır.

Klasör seçimi güvenli bağlam ister: uygulama HTTPS bir adresten (ya da `localhost`'tan)
açılmalıdır; dosyayı çift tıklayarak açmak yetmez.
