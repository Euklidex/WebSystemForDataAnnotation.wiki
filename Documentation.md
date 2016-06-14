#Web System For Data Annotation
Táto stránka obsahuje dokumentáciu k projektu.
____

##Čo je Web System For Data Annotation?
Web System For Data Annotation slúži na anotáciu dát. Dáta sa načítajú z textového súboru, program ich rozdelí do balíkov na anotovanie po 100 slovách. Administrátor určí prístupové práva jednotlivých užívateľov k balíkom na anotovanie. Po prihlásení užívateľ uvidí jemu prístupné balíky a môže začať s anotáciou. Má na výber označiť či slovo patrí do kategórie, nepatrí do kategórie alebo sa jedná o error. Taktiež má možnosť v prípade preklepu navrátiť sa o jedno slovo vzad a opakovane ho označkovať. Takto označkované dáta sa potom uložia do výstupu vo formáte xml. Sú prístupné takisto štatistiky k označkovaným dátam a jednotlivým anotátorom.

___
##Rozdelenie práce
###Python
Jozef Rózsa

dokumentácia: 
[xml](https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/rozsa_doc.xml)
[pdf] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/rozsa_doc.pdf)

###Javascript
Matúš Hromádka

dokumentácia: 
[xml](https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/hromadka_doc.xml)
[pdf] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/hromadka_doc.pdf)

###Testovacie dáta & dokumentácia 
Zuzana Schwarzová

dokumentácia: 
[xml](https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/schwarzova_doc.xml)
[pdf] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/schwarzova_doc.pdf)


###Gitpages & prezentace
Bc. Lucie Brychtová

dokumentácia: 
[xml](https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/pospisilova_doc.xml)
[pdf] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/project_documentation/pospisilova_doc.pdf)

____
##Bližšie oboznámenie s programom

Prvým krokom je nahrávanie súboru. Tlačidlom "Browse" prehľadáme počítač a vyberieme požadovaný textový súbor. Tlačidlom "Upload" potom súbor rozdelíme na balíky po 100 slovách.
![upload] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/Screenshots/upload.png)
Pri kliknutí na "Stats" si môžeme zobraziť alebo uložiť XML súbor s doteraz označkovanými balíkmi rozdelenými podľa kategórií.
![ouotput] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/Screenshots/output.png)
Nasleduje prihlasovanie užívateľa do aplikácie.
![login] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/Screenshots/login.png)
Keď sme prihlásený za užívateľa, vidíme balíky, ktoré nám boli priradené na označkovanie.
![listofblocks] (https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/Screenshots/listofblocks.png)
Samotná anotácia vyzerá takto.
![markup](https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/Screenshots/markup.png)
Po úspešnej anotácii balíka sa nám ukáže nápis "Completed", značiaci konec značkovania.
![completed](https://github.com/Euklidex/WebSystemForDataAnnotation/blob/master/Screenshots/completed.png)
A môžeme sa pustiť do ďalšieho balíka.

