# Správa zdrojových súborov

Táto zložka projektu sa zaoberá webovou správou zdrojových súborov, ktoré sa neskôr spracúvajú do vhodnejšej podoby. Je urobená ako webová aplikácia s využitím servletov a JSP stránok a je zložená z dvoch častí - prihlasovacej stránky a administrácie. Obe tieto časti majú svoje príslušné servlety a používané JSP stránky.

## Prihlasovacia stránka

Jej úlohou je overenie identity užívateľa, bez úspešného prihlásenia sa do systému nie je možné vstúpiť do administrácie. Zabraňujeme tým neželaným zmenám zdrojových súborov a nepovoleným spracovania týchto súborov. Na stránke je jednoduchý formulár na vyplnenie, ktorého hodnoty sa predávajú po odoslaní servletu na spracovanie v metóde doPost.

## Administrácia

Po úspešnom prihlásení sa do systému je na stránke zobrazovaná tabuľka s nahranými súbormi. Užívateľ môže na web nahrávať ďalšie, mazať označené, alebo nechať spracovať pre ďalšie používanie. Všetky tieto akcie sú predávané servletu do metódy doPost, kde sa vyberie vhodná akcia a vykoná sa.   
Pri nahrávaní súboru sa kontroluje jeho prípona, aby nedošlo k nahraniu súboru, ktorý by nebolo možné spracovať a taktiež sa kontroluje meno nahrávaného súboru s menami už nahraných súborov. Pri konflikte mien sa hľadá vhodné meno pre nahrávaný súbor (pridáva sa prvé nepoužité číslo za meno súboru). Nahrávaným súborom je potrebné taktiež vybrať jeden z podporovaných zdrojov, keďže sa medzi sebou líšia vo formáte dát. Tento zdroj je vložený na začiatok mena súboru a umožňuje externej aplikácii na spracovanie rozlíšiť vnútornú štruktúru súboru.   
Pri spracúvaní súborov do vhodnej podoby je v metóde doPost volaná externá aplikácia. Tejto aplikácii servlet predáva cesty k vybraným súborom a spúšťa ju ako iný proces. V prípade, že externá aplikácia je už spustená a ešte neskončila prácu, nespúšťa sa znova a užívateľ je informovaný o už prebiehajúcom spracovaní.

## Pomocné časti

Súčasťou webovej aplikácie sú aj 2 triedy. Jedna z nich (trieda UploadedFile) slúži na uchovanie potrebných údajov o nahraných súboroch, ktoré sa potom môžu vypisovať do tabuľky na stránke. Druhá trieda (LogStreamReader) implementuje rozhranie Runnable a v metóde run() vypisuje obsah z InputStream predaného v konštruktore. Táto trieda slúži na vypisovanie správ externej aplikácie.