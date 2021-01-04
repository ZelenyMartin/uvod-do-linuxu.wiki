## Instalace WSL 2
* Odkaz na oficiální dokumentaci
* Vlastní screenshoty instalace WSL2
* Povídání o GNU/Linux mimo WSL2
  * Nasazení Linuxu: servery, chytrá zařízení, Android, vestavěná zařízení, RaspberryPi
  * Používání Linuxu: virtualizace, dual-boot, cloud
  * Seznam distribucí (Debian-based, RPM-based...)
  * Ukázka screenshotů grafických prostředí: Gnome 3, KDE Plasma 5, Xfce, Mate, Cinnamon, LXDE, LXQt
  * Multiplatformní open source aplikace: Firefox, Thunderbird, VLC, Gimp, Audacity...
  * Myšlenka open souce (forky vs. roztříštěnost), github

## Základní orientace
* CLI
* prompt
* speciální klávesy
* `pwd`, `ls`
* parametry příkazů
* Absolutní a relativní cesta
* `cd <adresář>`, `cd`, `cd -`

## Operace se soubory a adresáři
* `touch`, `mkdir`, `mkdir -p`
* `rm`, `rmdir`, `rm -r`
* `cp`, `cp -r`, `mv`, `tree`

### Cvičení
* Tvorba adresářové struktury dle specifikace

## Manuálové stránky
* `man`, `man -K <hledaný výraz>`
* Ovládání manuálových stránek: `q`, `/`, `n`

### Cvičení
* Vyhledávání informací

***
**Obědová pauza**
***

## Prohlížení textových souborů
* `wget` - stažení pracovních dat
* `cat`
* `less` + navigace: `/`, `n`, `q`
* `grep`

### Cvičení

## Absolutní minimum editoru vim
* `vim <soubor>`
* `i`, `Esc`, `:q`, `:wq`, `/`, `n`
* Pro zájemce: `vimtutor`
* Další TUI aplikace: `mc`, `nano`

### Cvičení

## Specifikace cesty pomocí glob
* `*`, `?`
* `find -name '*.txt'`

### Cvičení

## Zpracování textu
* stdin, stdout, `|`, `<`, `>`, `>>`
* `head`, `tail`
* `sort | uniq -c`
* `wc`, `wc -l`
* `cut` - nejzákladnější zpracování csv souborů
* `tr`, `tr -d`

### Cvičení
* Zpracování `.bash_history`

## Pokročilejší filtry
* Vyledání a nahrazení: `sed 's/stary/novy/g`
* Tisk sloupce: `awk '{print $1}'`

## Bonus
### Dávkové zpracování v cyklu `for`
* `for f in *.jpg; do convert $f; done`

### Volitelná kapitola - vlastnictví souborů a oprávnění
* Výstup `ls -l`: soubory `-` a adresáře `d`
* `chmod`
* `chown`

### Rezervní látka - regulární výrazy
