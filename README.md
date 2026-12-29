# ZeroDrop

Přehrávač pro vlastní filmy a seriály uložené v počítači nebo na disku. Nic nestreamuje a žádné filmy neobsahuje.

## Stáhnout

| | |
|---|---|
| **Windows 10 a 11** | [ZeroDrop-Windows.zip](https://github.com/marek5721/zerodrop/releases/latest/download/ZeroDrop-Windows.zip) (285 MB) |
| **Debian 13** | [ZeroDrop-Debian.deb](https://github.com/marek5721/zerodrop/releases/latest/download/ZeroDrop-Debian.deb) (165 MB) |
| **Android 6 a novější** | [ZeroDrop-Android-1.1.1.apk](https://github.com/marek5721/zerodrop/raw/main/ZeroDrop-Android-1.1.1.apk) (33 MB) |

### Windows
1. Stažený zip rozbal, třeba do `C:\ZeroDrop`.
2. Spusť `ZeroDrop.exe`.
3. Když Windows ukáže modré okno „Systém Windows ochránil váš počítač“, klikni na **Další informace → Přesto spustit**. Objeví se proto, že program nemá placený certifikát.
4. Vyber složku s filmy.

### Debian
```
sudo apt install ./ZeroDrop-Debian.deb
```

### Android
Otevři stažený soubor a povol instalaci z neznámých zdrojů. Potřebuje 64bitový telefon nebo tablet (ARM). Je to jednoduchý přehrávač videí, bez knihovny s plakáty.

## Aktualizace
ZeroDrop si je hledá sám. Na počítači se nainstalují při spuštění, v Androidu je stačí potvrdit.
Každá aktualizace je podepsaná a bez správného podpisu se nenainstaluje.

## Použité součásti
- [FFmpeg](https://ffmpeg.org): ve Windows sestavení [BtbN](https://github.com/BtbN/FFmpeg-Builds) (GPLv3), v Androidu verze 6.1.1 (LGPL 2.1), v Debianu balíček ze systému
- [dav1d](https://code.videolan.org/videolan/dav1d) 1.4.1 (BSD), [Electron](https://www.electronjs.org) (MIT), písmo [Inter](https://rsms.me/inter/) (OFL)
