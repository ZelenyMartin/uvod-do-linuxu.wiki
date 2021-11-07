## [Instalace WSL](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/instalace/instalace-wsl/lesson.md)
* Odkaz na oficiální dokumentaci

## [Historie](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/instalace/historie/lesson.md)
* Sálové počítače, Unix, terminály, GNU, Linux
* Názvosloví: terminál, konzole, příkazová řádka, shell
* Nasazení Linuxu: servery, chytrá zařízení, Android, vestavěná zařízení, RaspberryPi
* Používání Linuxu: virtualizace, dual-boot, cloud
* Distribuce: Debian-based, RPM-based...
* Multiplatformní open source aplikace: Firefox, Thunderbird, VLC, Gimp, Audacity...
* Grafická prostředí: Gnome 3, KDE Plasma 5, Xfce, Mate, Cinnamon, LXDE, LXQt...
* Výhody příkazové řádky

## [Základní orientace v příkazové řádce](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/zakladni-orientace-v-prikazove-radce/lesson.md)
* prompt
* speciální klávesy: Enter, Tab, šipka nahoru
* `pwd`, `ls`
* parametry příkazů
* Výstup `ls -l`: soubory `-` a adresáře `d`
* Absolutní a relativní cesta
* `cd <adresář>`, `cd`, `cd -`

## [Operace se soubory a adresáři](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/operace-se-soubory-a-adresari/lesson.md)
* `touch`, `mkdir`, `mkdir -p`
* `rm`, `rmdir`, `rm -r`
* `cp`, `cp -r`, `mv`, `tree`
* Tahák klávesových zkratek

### Cvičení
* Tvorba adresářové struktury dle specifikace

## [Manuálové stránky](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/manualove-stranky/lesson.md)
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

## [Specifikace cesty](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/specifikace-cesty/lesson.md)
* `*`, `?`
* `find -name '*.txt'`

(Doinstalovat)
* `wget`
* `unzip`

### Cvičení

## [Prohlížení textových souborů](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/prohlizeni-textovych-souboru/lesson.md)
* `cat`
* Přesměrování `>`, `>>`
* `head`, `tail` (`-n NUM`)
* `less` + navigace: `/`, `n`, `q`
* `wc`, `wc -l`
* `grep`
* stdin, stdout, `|`

### Cvičení

## [Zpracování textu](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/zpracovani-textu/lesson.md)
* `sort | uniq -c`
* `tr`, `tr -d`
* Vyhledání a nahrazení: `sed 's/stary/novy/g'`
* `cut` nejzákladnější zpracování csv souborů
* Tisk sloupce: `awk '{print $1}'`

### Cvičení
* Zpracování `.bash_history`

## [Absolutní minimum editoru vim](https://github.com/ZelenyMartin/uvod-do-linuxu/blob/master/prikazova-radka/absolutni-minimum-editoru-vim/lesson.md)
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