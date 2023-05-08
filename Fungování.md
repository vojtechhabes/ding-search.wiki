# Soubory a složky

Vyhledávač se skládá z několika hlavních souborů a složek:

- **server.js**: Tento soubor spouští celý server a je nejdůležitějším souborem v celé aplikaci.
- **views**: Složka obsahující všechny .ejs soubory s HTML stránkami a šablonami pro vykreslování stránek.
- **routes**: Složka, která obsahuje definice jednotlivých cest (routes), používaných v aplikaci.
- **public**: Složka, kde se nacházejí veřejné statické soubory jako styly CSS, JavaScriptové soubory a obrázky.

# Fungování vyhledávání

1. Uživatel zadá hledaný výraz do vyhledávacího pole na hlavní stránce a stiskne tlačítko pro vyhledávání.
2. Požadavek je odeslán na server.
3. Server přijme požadavek a vytvoří vnoření slov pro hledaný dotaz.
4. Zkontrolují se překlepy pomocí OpenAI API.
4. V PostgreSQL databázi se vyhledají nejpodobnější stránky.
5. Zpět je vráceno HTML s výsledky vyhledávání.
6. Uživateli se výsledky zobrazí.

![Ding search Safari youtube](https://raw.githubusercontent.com/vojhab/ding-search/main/ding-search-safari-youtube.png)
