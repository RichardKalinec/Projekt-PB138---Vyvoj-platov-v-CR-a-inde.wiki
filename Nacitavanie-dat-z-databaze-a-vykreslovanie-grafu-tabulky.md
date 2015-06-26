Tato cast sa zaobera spracovanim dat z databaze/xml suboru ich nacitanie a filtrovanie podla zadanych kriterii. Vytvoril som si dve public metody ktore vykonavaju prave vyssie popisanu cinnost picom som do nich zahrnul aj tvorbu grafov/tabuliek pre webovu aplikaciu. Nizsiesu uvedene dvemetody ktore danu cinnost vykonavaju.

public static String GetComparision(String dir, String[] comparision, String[] filters, char time) 

Metoda sluzi na spracovanie a porovnanie dat jedneho typu, pricom tieto data este mozu byt obmedzene roznymi podmienkami. Nasledne po filtrovani sa vykresluje obrazok grafu v ktorom su vysledne hodnoty znazornene.

public static String GetComparision(String dir, String[] comparision, String[] comparision2, String[] filters, char time)

Pretazena metoda k vyssie uvedenej metode funguje na podobnom principe. Avsak porovnava dva tytpy medzi sebou a nasledne vykresluje obrazok tabulky s vyslednymi hodnotami.