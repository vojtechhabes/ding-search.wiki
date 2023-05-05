# Soubory a složky

Vyhledávač se skládá z několika hlavních souborů a složek:

- **server.js** - Tento soubor spouští celý server a je nejdůležitějším souborem v celé aplikaci.
- **views** - Složka obsahující všechny .ejs soubory s HTML stránkami a šablonami pro vykreslování stránek.
- **routes** - Složka, která obsahuje definice jednotlivých cest (routes), používaných v aplikaci.
- **public** - Složka, kde se nacházejí veřejné statické soubory jako styly CSS, JavaScriptové soubory a obrázky.

# Fungování vyhledávání

1. Uživatel zadá hledaný výraz do vyhledávacího pole na hlavní stránce a stiskne tlačítko pro vyhledávání.
2. Požadavek je odeslán na server.
3. Server přijme požadavek, prohledá PostgreSQL databázi a vše zpracuje.
5. Zpět je vráceno vygenerované HTML se všemi výsledky vyhledávání.
6. Uživatel vše přijme a výsledky se mu zobrazí.
