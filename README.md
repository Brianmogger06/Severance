# Lumon MDR — Makroveri Arıtımı Simülasyonu

Severance (Ayrılma) dizisindeki **Macrodata Refinement** (Makroveri Arıtımı)
bölümünün bilgisayar başında yaptığı işin oynanabilir bir simülasyonu.
Tek bir HTML dosyası — kurulum ve bağımlılık gerektirmez.

## Çalıştırma

`index.html` dosyasını herhangi bir tarayıcıda açman yeterli:

```bash
# doğrudan aç
xdg-open index.html        # Linux
open index.html            # macOS

# veya küçük bir sunucuyla
python3 -m http.server 8000
# → http://localhost:8000
```

## Nasıl oynanır?

1. Açılış ekranındaki brifingi oku ve tıkla.
2. Izgaradaki sayıların çoğu sakin sakin süzülür; ama bazı **kümeler
   huzursuzca titrer**. Bunlar "korkutucu" (scary) sayılardır — Mark S.'in
   dediği gibi, hangilerinin korkutucu olduğunu *hissedersin*.
3. Fareyle (dokunmatik ekranda parmağınla) sürükleyerek titreyen kümenin
   etrafına bir seçim kutusu çiz.
4. Kümenin çoğunu yakalarsan sayılar uçarak alttaki beş kutudan birine
   sevk edilir; kutunun kapağı açılır ve dört mizacın (WO/FC/DR/MA —
   Keder/Neşe/Korku/Kin) dağılımı görünür.
5. Beş kutu da dolunca dosya **%100** olur — çeyrek sonu ödülü olarak
   waffle partisini ve **Müzik Dans Deneyimi**'ni hak edersin.

## Kısayollar

| Tuş | İşlev |
|-----|-------|
| `H` | Yardım ekranı |
| `S` | Sesi aç/kapat |
| `Esc` | Yardımı kapat |

## Özellikler

- Dizideki gibi CRT görünümü: tarama çizgileri, vinyet, hafif titreme
- Fare yaklaşınca büyüyen sayılar (balıkgözü efekti)
- Her dosyada rastgele dosya adı (Cold Harbor, Siena, Tumwater, …)
- WebAudio ile üretilen bip sesleri ve "Defiant Jazz" esintili
  Müzik Dans Deneyimi melodisi
- Dokunmatik ekran desteği

*Kier'e övgüler olsun.*
