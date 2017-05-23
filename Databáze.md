# Databáze
## Generování databáze:
Databáze byla částečně vytvořena ručně a částečně byla vygenerována automaticky z textů, které se nachází na stránkách jednotlivých zápasů dostupných z adresy http://www.hcsparta.cz/zapasy.asp. Automatické generování části se zápasy bylo využito vzhledem k jejich vysokému počtu a náročnosti ruční tvorby jejich záznamů.

Ke tvorbě automaticky generované části databáze slouží program MatchXMLGenerator, který z textů popisujících jednotlivé zápasy generuje soubor ve formátu XML. Zároveň se tento program zabývá detekcí chyb a nepravidelností ve zdrojových textech, ty musí být opraveny ručně. 

## Struktura databáze:
Databáze obsahuje seznam týmů a seznam zápasů. Záznam týmu obsahuje jeho jméno a logo.
#### Pro zápasy se ukládají tyto parametry: 

    id
    datum
    jméno domácího týmu
    jméno hostujícího tým
    seznam hráčů domácího týmu
    seznam hráčů hostujícího týmu
    počet diváků
    počty střel
    popis zápasu
    seznam gólů obou týmů.

#### Záznam gólu obsahuje:

    minutu, kdy padl
    střelce, který ho dal
    případně hráče, kteří k němu přispěli asistencí