# bsat-kulup-sunucu

Ad Soyad: Gürkan İlişen
Port: 8055

## Adımlar

**Adım 0:** GitHub'da `bsat-kulup-sunucu` adında herkese açık bir depo açtım. SSH anahtarı üretip GitHub'a ekledim, depoyu `git clone` ile Ubuntu'ya indirdim ve içinde `kanitlar` klasörünü oluşturdum.

**Adım 1:** `free -h`, `df -h /`, `nproc` ve `ip -br addr` komutlarıyla makinenin belleğine, kök dizinin bulunduğu diske, işlemci sayısına ve IP adresine baktım. Çıktıları `>` ve `>>` ile tek bir dosyaya yazdım.

**Adım 2:** `kulup` grubunu oluşturup kendimi bu gruba ekledim. `/srv/kulup` klasörünü açtım, sahibini kendim, grubunu `kulup` yaptım ve izinlerini `775` (drwxrwxr-x) olarak ayarladım.

**Adım 3:** Nginx'i kurdum ve ayar dosyasında yalnızca iki `listen` satırını 8055 portuna, `root` satırını `/srv/kulup` klasörüne çevirdim. `nginx -t` ile ayarı denetledikten sonra servisi yeniden başlattım ve açılışta başlayacak şekilde etkinleştirdim.

**Adım 4:** Duyuruları `duyurular.txt` dosyasına yazdım ve `duyuru.sh` betiğindeki iki eksik satırı tamamladım: duyuru sayısını `cat` ile `wc -l` arasında boru kullanarak, zamanı da `date` ile aldım. Betiğe çalıştırma izni verip cron'a her 5 dakikada bir çalışacak şekilde tam yoluyla ekledim ve yeni eklediğim duyurunun birkaç dakika içinde sayfada göründüğünü kontrol ettim.

**Adım 5:** `ss -tln` ile Nginx'in 8055 portunu dinlediğini gördüm. `curl -I` ile sayfaya istek gönderip `200 OK` yanıtını aldım ve sayfayı Windows'taki tarayıcıda da açtım.

**Adım 6:** `journalctl` ile Nginx servisinin günlüğüne baktım ve yeniden başlatma kayıtlarını gördüm. Erişim günlüğünde curl'ün `HEAD` isteğini, tarayıcının `GET` isteğini ve sekme simgesi için dönen `404` yanıtını inceledim.

**Adım 7:** `~/yedek` klasörünü açtım ve `/srv/kulup` klasörünü `tar` ile bugünün tarihini taşıyan sıkıştırılmış bir arşive yedekledim. Arşivi açmadan içindekileri `tar -t` ile listeledim.

## Yapay zekâ kullanımı

Ödev boyunca Claude'u (Anthropic) kullandım. Ödev metnini ve adımları anlamak, WSL kurulumu, her komutun ne yaptığını öğrenmek ve çıktıları yorumlamak için yardım aldım. `duyuru.sh` dosyasındaki iki "TAMAMLAYIN" satırı ve bu README'nin taslağı da yapay zekâ yardımıyla hazırlandı. Komutların hepsini kendi terminalimde çalıştırdım ve çıktılarını kendim okudum.
