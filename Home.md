# Vývoj platov v ČR a inde

**Vývojári**:  
_Marek Jonis_ - vytvorenie správy zdrojových súborov  
_Richard Kalinec_ - spracovanie dát zo zdrojových súborov a ich uloženie do databázy  
[Záverečná správa v DocBook](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/blob/master/DocBooky/Final_report_Richard_Kalinec_409979.xml)  
_Peter Dúcky_ - načítavanie dát z databázy a vykresľovanie obrázkov  
_Jerguš Fašánek_ - návrh hlavnej stránky

[Internetová stránka projektu](http://richardkalinec.github.io/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/)

Projekt je naprogramovaný v Jave s použitím jej technológií pre prácu s XML a natívnej XML databázy BaseX.

**Komponenty**:  
_Správa zdrojových súborov_  
Jednoduchá webová administrácia, v ktorej má užívateľ po prihlásení sa možnosť nahrať nové súbory, zmazať existujúce alebo nechať spracovať označené súbory do vhodnejšej podoby pre ďalšie používanie vo webovej aplikácii.  
[Podrobnosti](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/wiki/WebAdministration)  
[DocBook - Jonis](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/blob/master/DocBooky/final-report-Jonis-Marek-410071.xml)

_Vytvorenie databázy alebo premazanie existujúcej_  
Primitívny program, ktorý vytvorí databázu Salaries a naplní ju obsahom súboru salaries.xml (ktorý obsahuje iba koreňový element "salaries") - ak databáza Salaries už existovala a obsahovala nejaké dáta, tieto sa týmto zmažú.

_Spracovanie dát zo zdrojových súborov a ich uloženie do databázy_  
Program, ktorý načítava dáta zo zdrojových súborov z Eurostatu alebo ČSÚ a ukladá ich do databázy Salaries.  
[Podrobnosti](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/wiki/ProcessingAndStorage)

_Načítavanie dát z databázy a vykresľovanie obrázkov_  
Jednoduchy program ktory nacita data z databaze/xml suboru a spracuje ich podla zadanych filtrov na webe. Nasledne dane data vezme a vytvori z nich tabulku/graf.  
[Podrobnosti](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/wiki/Nacitavanie-dat-z-databaze-a-vykreslovanie-grafu-tabulky)  
[DocBook_Ducky](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/blob/master/DocBooky/final_report_Peter_Ducky_409076.xml)

_Hlavná stránka_  
Webová stránka poskytujúca užívateľské rozhranie pre zadávanie atribútov vyhľadávania, podľa ktorých sa následne na stránke zobrazí tabuľka alebo graf.  
[Podrobnosti](https://github.com/RichardKalinec/Projekt-PB138---Vyvoj-platov-v-CR-a-inde/wiki/Hlavn%C3%A1-str%C3%A1nka)  