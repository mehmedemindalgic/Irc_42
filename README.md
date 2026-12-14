# Irc_42 (ft_irc)

42 Kocaeli müfredatı kapsamında, **C++98** ile sıfırdan geliştirilmiş, non-blocking TCP socket ve `select()` I/O multiplexing kullanan IRC (Internet Relay Chat) sunucusu.

## Genel Bakış

`ircserv`, tek iş parçacıklı (single-threaded) olay döngüsü içinde birden fazla IRC istemcisine bloklanmadan (non-blocking) hizmet verir. İstemci doğrulaması, takma ad (`NICK`) yönetimi, kanal operasyonları, operatör yetkileri, özel/kanal mesajlaşması ve parçalı TCP paket birleştirme süreçlerini yönetir; ayrıca opsiyonel bağımsız bir IRC botu (`bonus`) içerir.

## Öne Çıkan Teknik Özellikler

- **Non-Blocking I/O ve Multiplexing:** POSIX TCP socket'leri (`socket`, `setsockopt(SO_REUSEADDR)`, `bind`, `listen`, `accept`), `fcntl(..., O_NONBLOCK)` ve okuma/yazma dosya tanımlayıcı kümeleri üzerinde `select()` kullanır.
- **Parçalı Mesaj Tamponlama (Partial Read Buffering):** Parçalar halinde gelen TCP verilerini her istemci için ayrı tamponda biriktirir; yalnızca satır sonu (`\n`) alındığında komutu işler.
- **Kuyruklu Yazma (Queued Writes):** İstemcilere gönderilecek mesajları istemci bazlı kuyrukta (`_messageBox`) tutar ve yazma olay döngüsü üzerinden iletir.
- **Sinyal Yönetimi:** `SIGINT` sinyalini yakalayarak sunucu socket'ini ve kaynakları temiz biçimde kapatır.
- **Bağımsız Bonus Bot:** Sunucuya TCP (`127.0.0.1`) üzerinden bağlanır ve `bot` tetikleme komutlarına `NOTICE` ile yanıt verir.

## Desteklenen IRC Komutları

| Kategori | Komutlar |
| :--- | :--- |
| **Bağlantı ve Kayıt** | `PASS`, `NICK`, `USER`, `CAP`, `QUIT` |
| **Kanal İşlemleri** | `JOIN`, `PART`, `TOPIC`, `WHO`, `INVITE` |
| **Mesajlaşma** | `PRIVMSG`, `NOTICE` |
| **Operatör Moderasyonu** | `KICK`, `MODE` (`+o`, `+l`/`-l`, `+k`/`-k`) |
| **Bonus** | `bot` |

## Proje Yapısı

```text
Irc_42/
├── Makefile
├── includes/
│   ├── Server.hpp       # Singleton sunucu sınıfı ve olay döngüsü tanımları
│   ├── Client.hpp       # İstemci socket durumu, doğrulama bilgisi ve tamponlar
│   ├── Channel.hpp      # Kanal durumu, üyeler, operatör, konu ve limitler
│   ├── Bot.hpp          # Bonus bot istemci tanımı
│   └── Utils.hpp        # RFC yanıt makroları ve yardımcı fonksiyonlar
└── srcs/
    ├── main.cpp         # Giriş noktası ve argüman/port doğrulaması
    ├── Server.cpp       # Socket kurulumu, select() döngüsü ve komut yönlendirme
    ├── Channel.cpp      # Kanal yönetim mantığı
    ├── Utils.cpp        # Socket yazma ve doğrulama yardımcıları
    ├── UtilsServer.cpp  # Sunucu yardımcı metotları
    ├── commands/        # IRC komut işleyicileri (15 komut)
    └── bot/             # Bağımsız bonus IRC botu
```

## Derleme ve Kullanım

### Gereksinimler

- C++98 destekleyen `c++` derleyicisi (`g++` veya `clang++`)
- `make`
- Bir IRC istemcisi (`irssi`, `HexChat`, `WeeChat` veya ham protokol testi için `nc`)

### Derleme

```bash
git clone https://github.com/mehmedemindalgic/Irc_42.git
cd Irc_42
make          # ./ircserv ikili dosyasını derler
make bonus    # ./bot bonus ikili dosyasını derler (opsiyonel)
```

### Sunucuyu Çalıştırma

```bash
./ircserv <port> <password>
```

- `<port>`: `1024` ile `49151` arasında geçerli bir port numarası
- `<password>`: `PASS` komutu ile bağlantı doğrulaması için sunucu şifresi

Örnek:

```bash
./ircserv 6667 gizlisifre
```

### Bonus Botu Çalıştırma (Opsiyonel)

```bash
./bot 6667 gizlisifre
```

### `nc` ile Hızlı Test

```bash
nc 127.0.0.1 6667
PASS gizlisifre
NICK emin
USER emin 0 * :Mehmed Emin
JOIN #genel
PRIVMSG #genel :Merhaba IRC!
```

### Temizlik

```bash
make clean    # Çalıştırılabilir dosyaları siler
make fclean   # Çalıştırılabilir dosyaları ve nesne dosyalarını siler
make re       # Baştan temiz derleme yapar
```
