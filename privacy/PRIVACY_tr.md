# The Rig Buddy – Gizlilik Politikası

Sürüm 1.0 · yürürlük tarihi 18 Aralık 2026 · [English](../PRIVACY.md)

The Rig Buddy, Orhan Kökbudak ("biz") tarafından geliştirilmektedir. Bu politika, The Rig Buddy'nin Windows uygulamasının ve mobil uygulamasının verilerle ne yaptığını açıklar. Asıl metin bu Türkçe metindir; diğer diller çeviridir.

## Kısaca

- Hesap, analiz (analytics), reklam ve izleme yoktur.
- **Uygulamalardan hiçbir kişisel veri almayız.** Sizinle, bilgisayarınızla ya da oyunlarınızla ilgili hiçbir şey bize gönderilmez.
- Verileriniz kendi bilgisayarınızda ve kendi ağınızda onunla eşleştirdiğiniz mobil cihazlarda kalır.
- Windows uygulaması internete yalnızca iki iş için çıkar: güncellemeleri (GitHub'dan) ve oyunda bir internet radyosu dinlerken o istasyonun şarkı adı.

## Bilgisayarınızda kalanlar

Windows uygulaması bunları bilgisayarınızda `%APPDATA%\The Rig Buddy` klasöründe tutar:

- **Ayarlar:** oyun klasörleri, haritaların klasörü, dil, tema, Windows ile başlatma, seçtiğiniz direksiyon tuşları.
- **Eşleşmiş cihazlar:** her eşleşmiş mobil cihaz için rastgele bir kimlik ile eşleştiği ve en son görüldüğü zaman. Cihaz adı, telefon numarası ya da donanım kimliği yoktur.
- **Lisans kabulü:** kabul ettiğiniz lisans sözleşmesinin sürümü ve kabul zamanı.
- **Günlük (log):** uygulamanın yaptıkları ve hatalar; eşleşmek isteyen bir cihazın yerel ağ adresini (örneğin 192.168.1.20) içerir.
- Kurulu oyununuzdan oluşturulan **haritalar ve önbellekler**.

Verilerinizi tablette göstermek için uygulama oyununuzun dosyalarını ve oyun kayıtlarınızı (profil adınız, şirketiniz, paranız, tırınız, dorseleriniz, işleriniz ve benzerleri) **okur**. Bunları hiçbir zaman değiştirmez ve eşleştirdiğiniz cihazlar dışında hiçbir yere göndermez.

## Mobil cihazınızda kalanlar

Mobil uygulama bilgisayarın adresini, kendi rastgele cihaz kimliğini, ayarlarını (dil, tema, birimler, rota tercihi, menü sırası), kabul ettiğiniz lisans sürümünü ve kabul zamanını ve bilgisayarınızdan indirdiği haritaları tutar. Uygulamanın kendisi internete hiçbir bağlantı kurmaz: haritaları ve verileri bilgisayarınızdan gelir. Yalnızca yerel ağınızda bilgisayarınıza ulaşmak için gereken ağ izinlerini ister.

## Yerel ağınız

Windows uygulaması çalıştığı sürece yerel ağınızda yanıt verir: TCP 62840 ve 62843 numaralı portlar ve kendisini arayan mobil uygulamaya bilgisayarın adını söylediği UDP 62846 numaralı port. Yeni bir mobil cihaz onu ancak siz Windows uygulamasında izin verdikten sonra kullanabilir. Bilgisayarınız ile eşleşmiş cihazlarınız arasındaki veriler **yalnızca yerel ağınızda taşınır ve şifrelenmez**; bu yüzden The Rig Buddy'yi yalnızca ev ağınız gibi güvendiğiniz ağlarda kullanın ve bu portları internete yönlendirmeyin. Tüm eşleşmeleri Windows uygulamasından istediğiniz zaman silebilirsiniz.

## İnternete çıkanlar ve kimin gördüğü

- **Güncellemeler.** Windows uygulaması yeni bir sürüm olup olmadığını GitHub'dan denetler ve onu oradan indirir. GitHub, Inc. IP adresinizi ve isteğin teknik ayrıntılarını (uygulamanın kullanıcı aracısı gibi) [GitHub Gizlilik Bildirimi](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) uyarınca görür. İndirme sayfasını açtığınızda da aynısı geçerlidir.
- **Radyo şarkı adları.** Oyunda bir internet radyosu dinlediğinizde Windows uygulaması o anda çalan şarkıyı okumak için istasyonun yayınına bağlanır. İstasyon (oyunda sizin seçtiğiniz) IP adresinizi kendi politikasına göre görür.

Bunların hiçbirini biz görmeyiz ve almayız.

## Hukuki dayanak ve haklarınız

Uygulamalardan hiçbir kişisel veri almadığımız için, uygulamaları kullandığınızda 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) ya da AB Genel Veri Koruma Tüzüğü (GDPR) kapsamında veri sorumlusu olarak kişisel verilerinizi işlemiyoruz; yukarıdaki veriler kendi cihazlarınızda, sizin denetiminizde işlenir. GitHub ve radyo istasyonları gördükleri verileri kendi adlarına, bağımsız veri sorumlusu olarak işler.

Bizimle iletişime geçerseniz (örneğin indirme sayfasında bir "issue" açarak) oraya yazdıklarınızı ve GitHub hesabınızı görürüz ve bunları yalnızca size yanıt vermek için kullanırız. Herkese açık bir "issue"ya kişisel veri yazmayın. Hakkınızda ne tuttuğumuzu sorabilir, düzeltilmesini ya da silinmesini isteyebilir ve veri koruma otoritenize (Türkiye'de Kişisel Verileri Koruma Kurumu) şikâyette bulunabilirsiniz.

## Verilerinizi silmek

- **Windows:** The Rig Buddy'yi kaldırın, ardından `%APPDATA%\The Rig Buddy` klasörünü silin. Uygulamadaki "Eşleşmeleri unut" düğmesi tüm eşleşmiş cihazları siler.
- **Mobil:** uygulamayı kaldırın ya da Android ayarlarından depolamasını temizleyin.

## Çocuklar

The Rig Buddy kamyon simülasyonu oyunları için bir araçtır ve çocuklara yönelik değildir. Kimseden veri toplamaz.

## Değişiklikler

Bu politika değişirse sürümü ve tarihi burada değişir ve değişiklik indirme sayfasında açıklanır.

## İletişim

İndirme sayfası üzerinden: <https://github.com/okokbudak/the-rig-buddy-releases> (Issues).
