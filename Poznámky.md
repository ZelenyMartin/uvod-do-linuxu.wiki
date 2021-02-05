## Změny
* Jiný název než _Úvod do Linuxu_? Zdůraznit, že se jedná příkazovou řádku?
  * nechat _Úvod do Linuxu_
  * _Úvod do Linuxu a příkazové řádky_ (Kamil)
  * _Úvod do linuxové příkazové řádky_ (Martin)
  * další možnosti?


## Instalace
* Návod: https://docs.microsoft.com/en-us/windows/wsl/install-win10
  * Ubuntu - dost velký balík ke stažení
    * Zvládne to wifi v Czechitas?
    * Na testovacím počítači dlouhá instalace bez odezvy
  * Debian - výrazně menší
    * Instalace rychlá
  * Chybová hláška při spuštění: **Installation failed with error 0x80070003 or error 0x80370102**
    * Please make sure that virtualization is enabled inside of your computer's BIOS. --> **Zapnout virtualizaci v BIOSu!**
  * Velikosti WSL distribucí:

| Velikost | WSL distribuce |
| - | - |
|  74M | wsl-debian-gnulinux |
| 190M | wsl-kali-linux-new  |
| 200M | wsl-opensuse-42     |
| 199M | wsl-sles-12         |
| 200M | wsl-ubuntu-1604     |
| 222M | wsl-ubuntu-1804     |
| 202M | wsl-ubuntu-1804-arm |
| 433M | wslubuntu2004       |
| 401M | wslubuntu2004arm    |
* Koučové s Windows: **Vyzkoušejte si instalaci WSL před workshopem!**


## Ovládání terminálu
* Klávesové zkratky - tahák
* Kopírování a vkládání textu do terminálu
* Linux rozlišuje na rozdíl od Windows velká a malá písmena

## Nezařazená látka
* _Command substitution_: `$(` `)`
  * Vytvořte soubor s aktualním datem ve formátu _YYYY-MM-DD_
* symlinky `ln -s`
* exit code programů


## Backup plan - bash v browseru
* https://repl.it/
* https://cocalc.com


## Zdroje
* https://ryanstutorials.net/linuxtutorial/
* https://missing.csail.mit.edu/
* http://swcarpentry.github.io/shell-novice/
* https://linuxjourney.com/