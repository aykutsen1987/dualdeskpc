<div align="center">

# 🖥️ DualDesk PC

**Bilgisayar ve telefon arasında görüşme ve ekran izleme · Calls and screen viewing between your PC and phone**

[![64-bit](https://img.shields.io/badge/⬇_İndir_/_Download-Windows_64--bit_(x64)-19D3F3?style=for-the-badge&labelColor=0B1220)](https://github.com/aykutsen1987/dualdeskpc/releases/latest/download/DualDeskPC_Setup_x64.exe)
[![32-bit](https://img.shields.io/badge/⬇_İndir_/_Download-Windows_32--bit_(x86)-8A9BB0?style=for-the-badge&labelColor=0B1220)](https://github.com/aykutsen1987/dualdeskpc/releases/latest/download/DualDeskPC_Setup_x86.exe)

[![Sürüm](https://img.shields.io/github/v/release/aykutsen1987/dualdeskpc?label=s%C3%BCr%C3%BCm%20%2F%20version&color=19D3F3)](https://github.com/aykutsen1987/dualdeskpc/releases/latest)
![Windows](https://img.shields.io/badge/Windows-x64%20%7C%20x86-0078D4)
[![Android](https://img.shields.io/badge/Android-Google_Play-3DDC84)](https://play.google.com/store/apps/details?id=com.dualdesk.mobil)

[🇹🇷 Türkçe](#-türkçe) · [🇬🇧 English](#-english) · [🛠 Geliştirici / Developer](#-geliştirici--developer)

</div>

---

## 🇹🇷 Türkçe

DualDesk iki parçadan oluşur: bilgisayarınızdaki **DualDesk PC** ve telefonunuzdaki **DualDesk Mobil**. Hesap açmadan, yalnızca ID ve şifreyle bağlanırsınız.

### ⬇️ PC kurulumu

| Sisteminiz | Kurulum dosyası |
|---|---|
| Windows 64-bit | [DualDeskPC_Setup_x64.exe](https://github.com/aykutsen1987/dualdeskpc/releases/latest/download/DualDeskPC_Setup_x64.exe) |
| Windows 32-bit | [DualDeskPC_Setup_x86.exe](https://github.com/aykutsen1987/dualdeskpc/releases/latest/download/DualDeskPC_Setup_x86.exe) |

1. Sisteminize uygun dosyayı indirin. Hangisi olduğunu **Ayarlar → Sistem → Hakkında → Sistem türü** bölümünde görebilirsiniz.
2. Kurulum dosyasını çalıştırıp adımları izleyin.
3. DualDesk PC'yi açın; ekranda ID ve şifreniz görünür.

> Windows SmartScreen uyarı verirse, dosyayı bu sayfadan indirdiğinizden emin olduktan sonra **Daha fazla bilgi → Yine de çalıştır** seçeneğini kullanın.

### 📱 Android uygulaması

[Google Play'den DualDesk Mobil'i indirin](https://play.google.com/store/apps/details?id=com.dualdesk.mobil)

### ✨ Özellikler

- 📞 Birebir görüntülü ve sesli görüşme: telefon–telefon, telefon–PC, PC–PC
- 🖥️ Bilgisayar ekranını telefondan canlı izleme (yalnızca izleme, fare ve klavye kontrolü yok)
- 🔑 Hesap gerektirmeden ID ve şifreyle bağlantı
- 🌐 Aynı ağda olma şartı yok: Wi-Fi veya mobil veri

### 🔐 Gizlilik

Görüntü ve ses, cihazlar arasında DualDesk sunucusu üzerinden aktarılır. Sunucu bu içeriği kaydetmez. Bağlantı uçtan uca şifreli değildir. ID ve şifrenizi yalnızca güvendiğiniz kişilerle paylaşın.

### 🧰 Sorun giderme

| Sorun | Çözüm |
|---|---|
| Bağlanılamıyor | İki cihazda da internet olduğundan ve DualDesk'in açık olduğundan emin olun. ID ve şifreyi kontrol edin |
| İlk bağlantı yavaş | Sunucu bir süre kullanılmadıysa uyanması yaklaşık bir dakika sürebilir |
| Çok fazla hatalı deneme | Birkaç dakika bekleyip tekrar deneyin |

---

## 🇬🇧 English

DualDesk has two parts: **DualDesk PC** on your computer and **DualDesk Mobil** on your phone. No account is needed, just an ID and a password.

### ⬇️ PC setup

| Your system | Installer |
|---|---|
| Windows 64-bit | [DualDeskPC_Setup_x64.exe](https://github.com/aykutsen1987/dualdeskpc/releases/latest/download/DualDeskPC_Setup_x64.exe) |
| Windows 32-bit | [DualDeskPC_Setup_x86.exe](https://github.com/aykutsen1987/dualdeskpc/releases/latest/download/DualDeskPC_Setup_x86.exe) |

1. Download the installer for your system (see **Settings → System → About → System type**).
2. Run it and follow the steps.
3. Open DualDesk PC to see your ID and password.

> If Windows SmartScreen warns you, make sure you downloaded the file from this page, then choose **More info → Run anyway**.

### 📱 Android app

[Get DualDesk Mobil on Google Play](https://play.google.com/store/apps/details?id=com.dualdesk.mobil)

### ✨ Features

- 📞 One-to-one video and voice calls: phone–phone, phone–PC, PC–PC
- 🖥️ Watch your PC screen live from your phone (view only, no mouse or keyboard control)
- 🔑 Connect with an ID and password, no account
- 🌐 Devices do not need to be on the same network

### 🔐 Privacy

Video and audio pass between devices through the DualDesk server. The server does not record them. The connection is not end-to-end encrypted. Share your ID and password only with people you trust.

---

## 🛠 Geliştirici / Developer

Sinyalleşme ve aktarım sunucusu `backend/` klasöründedir (Python, `websockets`). · The signaling and relay server is in `backend/`.

```bash
cd backend
pip install -r requirements.txt
python server.py   # varsayılan / default port: 8765
```

Render.com için `backend/render.yaml` dosyası hazırdır. · A Render blueprint is in `backend/render.yaml`.

---

<div align="center">

Made with ❤️ by [@aykutsen1987](https://github.com/aykutsen1987)

</div>
