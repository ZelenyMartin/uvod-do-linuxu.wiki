## [Instalace WSL](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/instalace/instalace-wsl/instalace-wsl.md)
* Odkaz na oficiální dokumentaci

## [Historie](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/instalace/historie/historie.md)
* Sálové počítače, Unix, terminály, GNU, Linux
* Názvosloví: terminál, konzole, příkazová řádka, shell
* Nasazení Linuxu: servery, chytrá zařízení, Android, vestavěná zařízení, RaspberryPi
* Používání Linuxu: virtualizace, dual-boot, cloud
* Distribuce: Debian-based, RPM-based...
* Multiplatformní open source aplikace: Firefox, Thunderbird, VLC, Gimp, Audacity...
* Grafická prostředí: Gnome 3, KDE Plasma 5, Xfce, Mate, Cinnamon, LXDE, LXQt...
* Výhody příkazové řádky

## [Základní orientace v příkazové řádce](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/zakladni-orientace-v-prikazove-radce/zakladni-orientace-v-prikazove-radce.md)
* prompt
* speciální klávesy: Enter, Tab, šipka nahoru
* `pwd`, `ls`
* parametry příkazů
* Výstup `ls -l`: soubory `-` a adresáře `d`
* Absolutní a relativní cesta
* `cd <adresář>`, `cd`, `cd -`

## [Operace se soubory a adresáři](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/operace-se-soubory-a-adresari/operace-se-soubory-a-adresari.md)
* `touch`, `mkdir`, `mkdir -p`
* `rm`, `rmdir`, `rm -r`
* `cp`, `cp -r`, `mv`, `tree`
* Tahák klávesových zkratek

### Cvičení
* Tvorba adresářové struktury dle specifikace

## [Manuálové stránky](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/manualove-stranky/manualove-stranky.md)
* `man`, `man -K <hledaný výraz>`
* Ovládání manuálových stránek: `q`, `/`, `n`
* `-h`/`--help` parametr příkazů
* Syntaxe příkazů:
  * `[OPTION]` volitelný parametr je uveden v hranatých závorkách `[` a `]`
  * `[OPTION]...` akceptování více parametrů pomocí třech teček `...`

### Cvičení
* Vyhledávání informací

***
**Obědová pauza**
***

## [Specifikace cesty](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/specifikace-cesty/specifikace-cesty.md)
* `*`, `?`
* `find -name '*.txt'`

(Doinstalovat)
* `wget`
* `unzip`

### Cvičení

## [Prohlížení textových souborů](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/prohlizeni-textovych-souboru/prohlizeni-textovych-souboru.md)
* `cat`
* Přesměrování `>`, `>>`
* `head`, `tail` (`-n NUM`)
* `less` + navigace: `/`, `n`, `q`
* `wc`, `wc -l`
* `grep`
* stdin, stdout, `|`

### Cvičení

## [Zpracování textu](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/zpracovani-textu/zpracovani-textu.md)
* `sort | uniq -c`
* `tr`, `tr -d`
* Vyhledání a nahrazení: `sed 's/stary/novy/g'`
* `cut` nejzákladnější zpracování csv souborů
* Tisk sloupce: `awk '{print $1}'`

### Cvičení
* Zpracování `.bash_history`

## [Absolutní minimum editoru vim](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/main/prikazova-radka/absolutni-minimum-editoru-vim/absolutni-minimum-editoru-vim.md)
* `vim <soubor>`
* `i`, `Esc`, `:q`, `:wq`, `/`, `n`
* Pro zájemce: `vimtutor`
* (Další TUI aplikace: `mc`, `nano`)
* (apt/dnf: instalace balíčků)

## Bonus
### Dávkové zpracování v cyklu `for`
* `for f in *.jpg; do convert $f; done`

### Volitelná kapitola - vlastnictví souborů a oprávnění
* `chmod`
* `chown`

### Další užitečné věci
* `du -sh` (`df`)