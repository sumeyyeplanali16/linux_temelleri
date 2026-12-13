### 5.1. Linux Nedir?

Linux, açık kaynak kodlu ve ücretsiz olarak kullanılabilen bir işletim sistemi çekirdeğidir. Linux çekirdeği üzerine oluşturulan Ubuntu, Debian, Fedora ve Arch Linux gibi farklı işletim sistemi dağıtımları bulunmaktadır.

Linux; sunucularda, kişisel bilgisayarlarda, mobil cihazlarda ve yazılım geliştirme ortamlarında yaygın olarak kullanılmaktadır.

Linux'un temel özellikleri şunlardır:

- Açık kaynak kodludur.
- Ücretsiz olarak kullanılabilir.
- Güvenilir ve kararlı bir yapıya sahiptir.
- Çok kullanıcılı çalışma desteği sunar.
- Komut satırı üzerinden yönetilebilir.
- Yazılım geliştirme ve sunucu yönetiminde yaygın olarak kullanılır.

Linux, yazılımcıların işletim sistemini tanımasını, dosya ve sistem kaynaklarını yönetmesini sağlayan önemli bir teknolojidir.

### 5.2. Terminal Komutları

Linux işletim sisteminde terminal, kullanıcıların işletim sistemiyle komutlar aracılığıyla iletişim kurmasını sağlayan bir arayüzdür. Terminal kullanılarak dosya ve klasör işlemleri yapılabilir, sistem bilgileri görüntülenebilir ve çeşitli yönetim işlemleri gerçekleştirilebilir.

Linux'ta sık kullanılan terminal komutları şunlardır:

**ls:** Bulunulan dizindeki dosya ve klasörleri listeler.

**cd:** Bir dizinden başka bir dizine geçiş yapmak için kullanılır.

**grep:** Dosyaların içerisinde belirli kelime veya ifadeleri aramak için kullanılır.

**mkdir:** Yeni bir klasör oluşturmayı sağlar.

**chmod:** Dosya ve klasörlerin erişim izinlerini değiştirmek için kullanılır.
**top:** Sistemde çalışan işlemleri ve işlemci ile bellek kullanımını gerçek zamanlı olarak görüntüler.

Terminal komutları, Linux kullanıcılarının işlemlerini hızlı ve etkili bir şekilde gerçekleştirmelerine yardımcı olur.

 ### 5.3. Paket Yönetimi

Linux işletim sistemlerinde yazılımların kurulması, güncellenmesi ve kaldırılması için paket yönetim sistemleri kullanılır. Paket yöneticileri, gerekli yazılımların ve bağımlılıkların düzenli bir şekilde yönetilmesini sağlar.

Linux dağıtımlarında kullanılan başlıca paket yöneticileri şunlardır:

- **apt:** Debian ve Ubuntu tabanlı Linux dağıtımlarında kullanılır.
- **pacman:** Arch Linux dağıtımında kullanılır.
- **dnf:** Fedora ve bazı Red Hat tabanlı dağıtımlarda kullanılır.

Paket yönetimi sayesinde kullanıcılar yazılımları kolayca yükleyebilir, güncelleyebilir ve sistemdeki programları yönetebilir. Bu sistemler yazılım kurulum süreçlerini kolaylaştırır.

### 5.4. Dosya İzinleri

Linux işletim sisteminde dosya ve klasörlerin kimler tarafından görüntülenebileceği, değiştirilebileceği veya çalıştırılabileceği dosya izinleri aracılığıyla belirlenir. Dosya izinleri, sistem güvenliğini sağlamak ve kullanıcıların erişimlerini kontrol etmek açısından önemlidir.

Linux'ta üç temel dosya izni bulunmaktadır:

- **r (read):** Dosyayı okuma ve içeriğini görüntüleme iznidir.
- **w (write):** Dosyaya yazma ve dosyanın içeriğini değiştirme iznidir.
- **x (execute):** Dosyayı çalıştırma iznidir.

Dosya izinleri üç farklı kullanıcı grubu için tanımlanır:

- **Owner (Sahip):** Dosyanın sahibi olan kullanıcıdır.
- **Group (Grup):** Dosyanın bağlı olduğu kullanıcı grubudur.
- **Others (Diğerleri):** Sistemdeki diğer kullanıcılardır.

Linux'ta dosya izinlerini değiştirmek için chmod komutu kullanılır. Bu komut sayesinde dosyalara erişim yetkileri düzenlenerek sistem güvenliği artırılabilir.

Dosya izinlerinin doğru yapılandırılması, yetkisiz erişimlerin önlenmesine ve dosyaların güvenli bir şekilde kullanılmasına yardımcı olur.

### 5.5. Servis Yönetimi (systemctl)

Linux işletim sistemlerinde servisler, arka planda çalışan ve sistemin çeşitli görevlerini yerine getiren programlardır. Servisler; ağ bağlantısı, veritabanı yönetimi ve sistem işlemleri gibi birçok alanda görev yapabilir.

Linux'ta servisleri yönetmek için systemctl komutu kullanılır. Bu komut sayesinde servislerin çalışma durumları kontrol edilebilir, servisler başlatılabilir, durdurulabilir veya yeniden başlatılabilir.

Systemctl komutunun temel kullanım amaçları şunlardır:

- Servislerin çalışma durumunu görüntülemek.
- Durdurulmuş servisleri başlatmak.
- Çalışan servisleri durdurmak.
- Servisleri yeniden başlatmak.
- Servislerin sistem açılışında otomatik başlamasını sağlamak.

Servis yönetimi, Linux sistemlerinin düzenli ve verimli çalışmasını sağlamak açısından önemlidir. Özellikle sunucu yönetiminde servislerin kontrol edilmesi önemli bir işlemdir.

### 5.6. Linux Kullanmanın Yazılımcılar Açısından Önemi

Linux, yazılım geliştirme süreçlerinde önemli bir yere sahiptir. Birçok sunucu ve geliştirme ortamında Linux işletim sistemi tercih edilmektedir.

Linux öğrenmek yazılımcılara şu avantajları sağlar:

- Terminal üzerinden işlem yapabilme becerisi kazandırır.
- Dosya ve klasör yönetimini kolaylaştırır.
- Sistem kaynaklarının kontrol edilmesini sağlar.
- Yazılım ve paket kurulum süreçlerini öğretir.
- Sunucu ve servis yönetimi konusunda temel bilgi kazandırır.
- Açık kaynak kodlu yazılımlarla çalışma imkânı sunar.

Sonuç olarak Linux temellerini öğrenmek, yazılım geliştiricilerin yalnızca programlama dillerini değil, yazılımların çalıştığı sistemleri de anlamalarına yardımcı olur. Bu nedenle Linux bilgisi yazılım alanında önemli bir altyapı oluşturmaktadır.