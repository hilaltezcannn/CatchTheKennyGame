# 🎯 Catch the Kenny

Ekranda rastgele beliren karakteri süre dolmadan yakalamaya çalıştığın basit bir refleks oyunu. UIKit ile geliştirilmiş bir iOS uygulamasıdır.

## Özellikler

- **10 saniyelik oyun:** Geri sayım bitince oyun sona erer.
- **Rastgele beliren karakter:** Karakter her yarım saniyede 3x3'lük alanda farklı bir yerde görünür.
- **Skor:** Karaktere her dokunuşta skor 1 artar.
- **En yüksek skor:** Rekor `UserDefaults` ile cihazda saklanır, uygulama kapansa da kaybolmaz.
- **Tekrar oyna:** Süre bitince çıkan uyarıdan oyunu yeniden başlatabilirsin.

## Teknolojiler

| | |
|---|---|
| Dil | Swift |
| Arayüz | UIKit, Storyboard |
| Kullanılanlar | `Timer`, `UITapGestureRecognizer`, `UIAlertController`, `UserDefaults` |

## Çalıştırma

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/hilaltezcannn/CatchTheKennyGame.git
   ```
2. `CatchTheKennyGame.xcodeproj` dosyasını Xcode ile açın.
3. Bir iPhone simülatörü seçip **▶︎ Run** ile çalıştırın.
