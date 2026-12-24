<div align="center">

# Batch-Attack

**Mały skrypt dla Windows, który otwiera okna przeglądarki, aż komputer się podda. Do nauki, tylko w maszynie wirtualnej.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/Batch-Attack/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Batch-Attack/actions/workflows/ci.yml)
![Windows batch](https://img.shields.io/badge/Windows-batch-0078D4)
[![License](https://img.shields.io/github/license/pi0trdotsys/Batch-Attack)](LICENSE)

[**Jak zacząć**](#jak-zacząć) · [Jak to zatrzymać](#zatrzymanie-i-sprzątanie) · [Zgłoś problem](https://github.com/pi0trdotsys/Batch-Attack/issues)

</div>

> [!WARNING]
> **Nie uruchamiaj tego na komputerze, na którym ci zależy.** Batch-Attack bez końca otwiera okna Google Chrome. Może to mocno
> obciążyć procesor i pamięć i sprawić, że komputera nie da się używać. Skrypt służy wyłącznie do nauki. Uruchamiaj go tylko
> w jednorazowej maszynie wirtualnej i na własną odpowiedzialność.

Pokazuje, jak niewiele trzeba do żartu „zostałeś zhakowany”: jeden plik wsadowy z nieskończoną pętlą i jedna strona. Skrypt nigdzie się
nie włamuje i nie zmienia żadnych plików. Komputerowi po prostu kończą się zasoby.

## Zrzuty ekranu

<div align="center">

<img src="docs/screenshots/prank-page.png" width="80%" alt="Strona-żart: białe litery „ZOSTAŁEŚ ZHAKOWANY” na czarnym tle i kot w bluzie z kapturem przy laptopie" />

<sub>strona, którą pokazuje każde nowe okno</sub>

</div>

## Funkcje

- **Okna bez końca**: co 2 sekundy `run.bat` otwiera kolejne okno Chrome na pełnym ekranie, więc gromadzą się, aż system przestaje nadążać.
- **Strona-żart**: `html/anno_1.html` wypełnia ekran napisem „ZOSTAŁEŚ ZHAKOWANY” z efektem glitch i kotem w bluzie z kapturem.
- **Niegroźne sprawdzenie**: `test.bat` tylko wypisuje ścieżkę strony i czeka na klawisz. Niczego nie otwiera.
- **Nic do instalowania**: zwykły plik wsadowy Windows i jedna statyczna strona HTML. Skrypt potrzebuje Google Chrome.

## Jak zacząć

### Instalacja

Użyj jednorazowej maszyny wirtualnej z Windows i Google Chrome, a najpierw zrób jej migawkę. Nigdy nie uruchamiaj skryptu na głównym
systemie.

```bash
git clone https://github.com/pi0trdotsys/Batch-Attack.git
cd Batch-Attack
```

1. Najpierw uruchom `test.bat`. Pokaże, która strona zostałaby otwarta, i niczego nie otworzy.
2. `run.bat` uruchamia nieskończoną pętlę.

Oba uruchamiaj z folderu repozytorium, bo szukają strony w bieżącym folderze.

### Zatrzymanie i sprzątanie

- Zamknij okno konsoli, w którym działa skrypt (albo zakończ jego proces `cmd`), a potem pozostałe okna Chrome. Możesz też po prostu wrócić do migawki maszyny wirtualnej.
- Jeśli kopia trafi kiedyś do folderu Autostart (`shell:startup`) na prawdziwym komputerze, usuń ją stamtąd.

## Zastrzeżenie

**Batch-Attack służy wyłącznie do nauki.** Używaj go odpowiedzialnie i pamiętaj, czym grozi skrypt, który zużywa zasoby komputera.
Testuj go tylko w maszynie wirtualnej albo na komputerze, którego nikt nie potrzebuje, żeby nie zakłócić pracy głównego systemu. Nie
uruchamiaj go na cudzym komputerze.

## Technologie

- **Skrypt**: plik wsadowy Windows (`.bat`)
- **Strona**: statyczny HTML i CSS
- **Przeglądarka**: Google Chrome

## Dla deweloperów

- `run.bat`: nieskończona pętla
- `test.bat`: niegroźne sprawdzenie
- `html/anno_1.html` i `img/cat.jpg`: strona i jej obrazek

CI tylko ogląda pliki (poprawny HTML, niczego nie brakuje, oba skrypty wskazują istniejącą stronę) i nigdy nie uruchamia skryptów.
Pomysły i pull requesty są mile widziane.

## Status projektu

Projekt jest stabilny. Zmiany zdarzają się rzadko.

## Licencja

MIT, zobacz [LICENSE](LICENSE).
