# Takvim Projesi

Bu proje, kullanıcıların etkinlikleri planlamalarına ve takip etmelerine yardımcı olmak için bir PHP takvim uygulamasıdır.

## İçerik

- [Proje Amaçları](#proje-amaçları)
- [Özellikler](#özellikler)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
- [Katkıda Bulunma](#katkıda-bulunma)
- [Lisans](#lisans)

## Proje Amaçları

Bu takvim projesinin temel amacı, kullanıcılara etkinliklerini planlamak, takip etmek ve hatırlamak için kullanıcı dostu bir arayüz sağlamaktır.

 ## Özellikler

Bu takvim projesi aşağıdaki özellikleri içermeyi hedeflemektedir:

- Etkinlik ekleme: Kullanıcılar, başlık, tarih, saat, konum ve diğer detaylarla birlikte etkinlikleri ekleyebileceklerdir.
- Etkinlik düzenleme: Varolan etkinlikleri düzenlemek veya güncellemek için kullanıcı dostu bir arayüz sunulacaktır.
- Etkinlik silme: Kullanıcılar, istedikleri etkinlikleri silme seçeneğine sahip olacaklardır.
- Takvim görünümü: Kullanıcılar, etkinlikleri bir aya, haftaya veya güne göre görüntüleyebileceklerdir.
- Hatırlatıcılar: Kullanıcılar, etkinliklere hatırlatıcı ekleyebilecek ve belirli bir süre öncesinde bildirim alabileceklerdir.

 ## Kurulum

      Bu bölümde, projeyi yerel bir geliştirme ortamına kurmak için adımları bulacaksınız. Aşağıdaki gereksinimleri sağladığınızdan emin olun:

      - Web sunucusu (ör. Apache veya Nginx)
      - PHP 7.x veya üstü
      - Bir veritabanı sunucusu (ör. MySQL veya PostgreSQL)

      1. Projeyi GitHub üzerinden klonlayın veya indirin:

         bash
         git clone https://github.com/kullanici/takvim-projesi.git
      2.Proje dizinine gidin:

      bash
      cd takvim-projesi

      3.Gerekli bağımlılıkları yüklemek için Composer'ı çalıştırın:

      bash
      composer install
      4.env dosyasını oluşturun ve veritabanı bağlantı bilgilerinizi ayarlayın:

      bash
      cp .env.example .env
      5.Uygulama anahtarını oluşturmak için aşağıdaki komutu çalıştırın:

      bash
      6.php artisan key:generate
      Veritabanını oluşturmak için aşağıdaki komutu çalıştırın:

      bash
      php artisan migrate
      Web sunucusunu yapılandırın ve projeyi yayınlayın.

      Tarayıcınızda projenin URL'sini açın ve takvim uygulamasını kullanmaya başlayın.
      
## Kullanım

  Takvim uygulamasını başarıyla kurduktan sonra aşağıdaki adımları izleyerek kullanabilirsiniz:

  1.Kullanıcı hesabı oluşturma: İlk kez kullanırken bir kullanıcı hesabı oluşturmanız gerekmektedir.
  2.Giriş yapma: Kullanıcı adı ve şifrenizle giriş yapın.
  3.Takvim görünümü: Takvim görünümünde etkinlikleri görsel olarak görüntüleyebilirsiniz.
  4.Etkinlik ekleme: Takvim üzerinde belirli bir tarihe tıklayarak yeni bir etkinlik ekleyebilirsiniz.
  5.Etkinlik düzenleme: Varolan bir etkinliği düzenlemek veya silmek için etkinliğe tıklayın ve gerekli değişiklikleri yapın.
  6.Hatırlatıcılar: Etkinliklere hatırlatıcı eklemek için ilgili alanı kullanın ve bildirimleri ayarlayın.
  7.Etkinlikleri filtreleme: Takvimdeki etkinlikleri tarih veya saat bazında filtrelemek için uygun seçenekleri kullanın.

## Katkıda Bulunma

Projenin geliştirilmesine katkıda bulunmak isterseniz, aşağıdaki adımları izleyebilirsiniz:

    1.Proje deposunu çatallayın (fork).
    2.Kendi yerel klonunuzu oluşturun.
    3.Yeni bir özellik veya hata düzeltmesi için bir dal (branch) oluşturun.
    4.Yapmak istediğiniz değişiklikleri yapın ve test edin.
    5.Değişikliklerinizi göndermek için bir "pull request" açın.
    6.İncelemeye gönderildikten sonra, projeye katkınız değerlendirilecektir.

    ## Lisans
    Bu projenin lisans bilgilerini LICENSE dosyasında bulabilirsiniz


