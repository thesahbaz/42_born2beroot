# Born2beRoot savunma notlarım

Evo'ya hazırlanırken çıkardığım notlar. Her konu: kısa mantık, evo'da söylediğim cümle, gösterdiğim komutlar.

---

## 1. İmza (signature.txt)

**Mantık:** VM 15 GB, git'e konamıyor. İmza, teslim edilen makine ile evo'da açılan makinenin aynı olduğunu kanıtlıyor. SHA1, dosyanın içeriğinden hesaplanan 40 karakterlik parmak izi; tek bit değişse tamamen değişir. VM'i açmak bile diske log yazdığı için imzayı bozar.

> "signature.txt, VM diskimin SHA1 parmak izi. İmzayı aldıktan sonra diskin bir yedeğini sakladım; evo'dan sonra yedeği geri koyunca imza aynı kalıyor. Soğuk snapshot da alınabilir: sonunda önce restore, sonra delete."

```
sha1sum <vm>.vdi
```

---

## 2. Sözlü sorular

**Sanal makine**
> "Gerçek bilgisayarın içinde yazılımla oluşturulmuş bir bilgisayar. VirtualBox bir Type 2 hypervisor: host'un işlemci, RAM, disk ve ağını bölüp guest'e veriyor ve ikisini yalıtıyor. VM'in diski host'ta tek bir .vdi dosyası. Amaç: içeride ne bozarsam host etkilenmez, aynı makinede farklı sistemler çalışır, snapshot ile geri dönebilirim."

**Debian vs Rocky**
> "İkisi de aynı Linux çekirdeğini kullanan dağıtımlar. Debian topluluk projesi; .deb ve apt, güvenlik modülü AppArmor. Rocky, RHEL uyumlu kurumsal dağıtım; .rpm ve dnf, SELinux, daha uzun destek ama daha karmaşık. Yeni olduğum için Debian'ı seçtim."

**apt vs aptitude**
> "İkisi de dpkg'nin üstünde çalışan, bağımlılıkları kendisi çözen paket yöneticisi. apt sadece komut satırı ve hazır geliyor. aptitude sonradan kuruluyor, menülü arayüzü var, çakışmalarda birkaç çözüm önerip seçtiriyor."

**AppArmor** (grup değil, program başına profil!)
> "Normal izinler kullanıcıya göre çalışıyor; root olarak çalışan bir program ele geçirilirse her şeyi yapabilir. AppArmor her programa bir profil veriyor; program root olsa bile profilinin dışına çıkamıyor. SELinux aynı işi dosya yolu yerine etiketlerle yapıyor, daha ince ama daha zor."

```
sudo aa-status
```

---

## 3. Kurulum kontrolü

```
dpkg -l | grep -E "xorg|wayland"   # boş: grafik arayüz yok
sudo ufw status                     # active, 4242
sudo systemctl status ssh           # active (running), port 4242
head -n 2 /etc/os-release           # Debian 13
```

Açılışta iki ayrı şifre: önce disk parolası (LUKS), sonra kullanıcı şifresi.

---

## 4. Kullanıcı ve şifre politikası

```
groups muhakgul                         # sudo, user42
sudo adduser test42                     # kötü şifre reddedilmeli
sudo chage -l test42                    # 2 / 30 / 7
grep "^PASS" /etc/login.defs
grep pwquality /etc/pam.d/common-password
sudo addgroup evaluating
sudo adduser test42 evaluating
getent group evaluating
```

> "İki dosya değiştirdim. login.defs şifrenin ömrü: 30 günde bir değişiyor, 2 gün bekleme, 7 gün önce uyarı. Sadece yeni kullanıcılara uygulandığı için root ve muhakgul'a chage ile uyguladım. common-password'da pwquality ile şifrenin yapısı: en az 10 karakter, büyük harf, küçük harf, rakam, en fazla 3 tekrar, kullanıcı adı yok, eskisinden 7 farklı karakter, root dahil. Sonra bütün şifreleri değiştirdim."

- `-1` = "en az bu kadar olmak zorunda" (pozitif olsa sadece puan verirdi).
- difok root'a uygulanmıyor: root'tan eski şifre sorulmuyor, karşılaştıracak bir şey yok.
- Artısı: tahmin ve kaba kuvvet zorlaşır, çalınan şifre en fazla 30 gün işe yarar. Eksisi: insanlar kalıp şifre kullanır ya da bir yere yazar.
- `pam_unix` satırındaki `use_authtok`: "pwquality'nin onayladığı şifreyi kaydet." Silinmemeli.

---

## 5. Hostname ve disk

```
sudo hostnamectl set-hostname yeniad42
sudo nano /etc/hosts        # 127.0.1.1 satırı
sudo reboot
lsblk
```

- `/etc/hosts` değişmezse sudo "unable to resolve host" der.
- `/boot` şifresiz: GRUB çekirdeği okurken şifre çözen program henüz çalışmıyor.

**LVM:** disk → PV (sda5_crypt) → VG havuzu (LVMGroup) → LV'ler (root, home, swap...).
> "LVM disk ile dosya sistemleri arasına esnek bir katman koyuyor. Fiziksel alan bir havuzda toplanıyor, ondan istenen boyutta parçalar kesiliyor. Parçalar sonradan büyütülüp küçültülebiliyor, havuza disk eklenebiliyor. Bende LVM, LUKS ile şifreli sda5'in içinde."

Büyütme: `sudo vgs` (VFree) → `sudo lvextend -L +100M -r /dev/LVMGroup/home`. Havuz doluysa: yeni disk → `pvcreate` → `vgextend` → `lvextend`.

---

## 6. sudo

```
dpkg -l | grep sudo
sudo adduser test42 sudo
sudo -k ; sudo ls                       # yanlış şifre: mesaj, 3 hak
sudo whoami
sudo tail -n 3 /var/log/sudo/sudo.log   # yeni satır
```

> "sudo, sudo grubundaki kullanıcıların kendi şifreleriyle tek bir komutu root olarak çalıştırmasını sağlıyor. Root şifresi paylaşılmıyor, her komut kimin çalıştırdığıyla loglanıyor."

| Ayar | Tek cümle |
| --- | --- |
| `passwd_tries=3` | 3 şifre hakkı |
| `badpass_message` | Yanlış şifrede özel mesaj |
| `logfile` | Her komut: kim, hangi terminal, hangi klasör, ne |
| `log_input,log_output` | Yazılanlar ve ekrana basılanlar da kaydediliyor (varsayılan yer: /var/log/sudo-io) |
| `requiretty` | Sadece gerçek terminal; arka plan programları sudo kullanamaz |
| `secure_path` | Komutlar sadece güvenli klasörlerde aranır; sahte PATH işe yaramaz |

`%sudo ALL=(ALL:ALL) ALL` = sudo grubundaki herkes, her makinede, herhangi bir kullanıcı ve grup olarak, her komutu çalıştırabilir.

---

## 7. UFW

```
sudo ufw status numbered
sudo ufw allow 8080
sudo ufw delete allow 8080      # v4 ve v6 kuralını birden siler
```

> "UFW gelen bağlantıları kurallarla filtreleyen bir güvenlik duvarı arayüzü; filtrelemeyi çekirdek yapıyor. Gelen her şey reddediliyor, sadece 4242 açık."

- Numarayla silerken numaralar kayar; her silmeden önce listeye bak.
- `systemctl status ufw` → `active (exited)`: kuralları yükleyip çıkıyor, normal.
- 8080 açık olsa bile dinleyen program yoksa kimse bağlanamaz.

---

## 8. SSH

```
sudo grep -E "^Port|^PermitRootLogin" /etc/ssh/sshd_config
sudo ss -tunlp | grep ssh
ssh -p 10022 test42@127.0.0.1    # host'tan
ssh -p 10022 root@127.0.0.1      # Permission denied
```

> "SSH uzaktaki bir makinenin terminaline şifreli bağlantıyla erişmeyi sağlıyor. sshd sadece 4242'yi dinliyor, root girişi kapalı. VM NAT arkasında olduğu için host'un 10022 portunu VM'in 4242'sine yönlendirdim."

- SSH kapıyı açar, UFW hangi kapının açık olabileceğine karar verir. Bağlantı için ikisi de gerekli.
- Host key hatası: `ssh-keygen -R "[127.0.0.1]:10022"`

---

## 9. cron ve script

```
sudo crontab -u root -l          # */10 * * * *
sudo crontab -u root -e          # * * * * * = her dakika
sudo systemctl stop cron         # şimdi
sudo systemctl disable cron      # açılışta
sudo reboot
ls -l /usr/local/bin/monitoring.sh
```

> "cron zamanlanmış görevleri çalıştıran bir servis; her dakika başında crontab'lara bakıyor. Root'un crontab'ındaki */10 satırı script'i 10 dakikada bir root olarak çalıştırıyor. Script'e dokunmadan durdurmak için cron'u stop ve disable ediyorum."

- `*/10` = saatin 0, 10, 20... dakikaları; açılıştan saymıyor.
- `10 * * * *` = saatte bir (10. dakika), 10 dakikada bir değil.
- `crontab -r` tabloyu sormadan siler.

**Script:** her satır bir bilgiyi bir komut zinciriyle toplayıp değişkene koyuyor (`$(...)`), sonda `wall` hepsini bütün terminallere basıyor.

| Araç | Ne yapar |
| --- | --- |
| `#!/bin/bash` | Shebang: doğrudan çalıştırılınca hangi yorumlayıcı |
| `grep` | Satır süzer (`^` başta, `-v` tersi) |
| `sort \| uniq` | uniq sadece yan yana tekrarları siler, önce sort şart |
| `wc -l` / `-w` | Satır / kelime sayar |
| `awk` | Satırı parçalara böler (`$1`, `$2`), hesaplar |
| `%.2f` / `%d` / `%%` | 2 haneli ondalık / tam sayı / yüzde işaretinin kendisi |
| `df -Bg` | Disk tablosu GB cinsinden |
| `top -bn1` | Bir kez ölç, düz metin bas |

Script'e bilgi eklemek = bir değişken satırı + wall metnine bir satır, sonra `sudo bash /usr/local/bin/monitoring.sh` ile test.
