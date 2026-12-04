# Audio DaD Converter – vydání / releases

Tento repozitář obsahuje jen **vydání** aplikace Audio DaD Converter (Windows 11, x64):
hromadný převod zvuku z videí a audia do formátů pro poslech mluveného slova na mobilu.
Zdrojový kód tu není. Aplikace z tohoto repa zjišťuje, jestli je k dispozici nová verze.

**Stažení:** [nejnovější vydání](../../releases/latest) → `AudioDDConverter-<verze>-win64.zip`
(kontrolní součty v `SHA256SUMS.txt`).

## Instalace

1. ZIP před rozbalením odblokujte: pravé tlačítko → Vlastnosti → **Odblokovat**.
2. Rozbalte kamkoli (např. `C:\Programy\AudioDDConverter`) a spusťte `AudioDDConverter.exe`.
3. Aplikace není podepsaná: SmartScreen → **Další informace → Přesto spustit**. Antivirus může
   u aplikací z PyInstalleru hlásit falešný poplach.
4. Nespouštějte jako správce – Windows by blokoval přetahování souborů z Průzkumníka.

Podrobný návod je v ZIPu (`README_cs.txt`, `README_en.txt`).

## Licence FFmpeg

Aplikace přibaluje **FFmpeg** (statický build BtbN FFmpeg-Builds, varianta `win64-lgpl`), licencovaný
pod **GNU LGPL v2.1 nebo novější**. Text licence je v ZIPu jako `LICENSE-ffmpeg.txt`.
Zdrojový kód FFmpeg: <https://github.com/FFmpeg/FFmpeg>, skripty buildu:
<https://github.com/BtbN/FFmpeg-Builds>. Přesná verze a odkazy na zdroje jsou v poznámkách
k vydání.

---

## English

This repository contains **releases only** of Audio DaD Converter (Windows 11, x64) – batch
conversion of audio from videos and audio files into formats for listening to spoken word on a
phone. No source code here; the application checks this repository for new versions.

**Download:** [latest release](../../releases/latest) → `AudioDDConverter-<version>-win64.zip`
(checksums in `SHA256SUMS.txt`). Unblock the ZIP (Properties → Unblock), extract anywhere, run
`AudioDDConverter.exe`; the app is unsigned (SmartScreen → More info → Run anyway). Do not run it
as administrator.

Bundled **FFmpeg** (BtbN FFmpeg-Builds, `win64-lgpl`) is licensed under the **GNU LGPL v2.1 or
later**; see `LICENSE-ffmpeg.txt` in the ZIP. FFmpeg source: <https://github.com/FFmpeg/FFmpeg>.
