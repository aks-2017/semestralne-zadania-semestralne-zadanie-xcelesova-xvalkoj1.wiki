# **1.Existujúce riešenie**

Autori [1] predstavili systém, ktorý sa zaoberá bezpečnostnými a výkonnostnými problémami súčasných SDN kontrolérov. Autori navrhli DRS (distribuované uloženie pravidiel), nové riešenie s viacerými kontrolérmi, ktoré môže pomôcť zmierniť bezpečnostné riziká v SDN a zlepšiť výkon SDN kontrolérov. Konkrétne, DRS dokáže zmierniť útok prostredníctvom zahltenia kontroléra strategickým rozdistribuovaním jednotlivých pravidiel tokov medzi kontroléry. DRS navyše používa kontrolu konzistencie založenú na MHT aby detegovalo zmeny pravidiel. Na zvýšenie výkonu DRS využíva ukladanie pravidiel do vyrovnávacej pamäte. Tým sa zníži čas potrebný na odozvu a zvýši výkon spracovania. Testovanie preukázalo efektívnosť kontroly konzistencie a aktualizácie pravidiel. Autori tvrdia, že DRS je výkonnejší a rýchlejší ako Floodlight a ONOS.

# **2.Návrh**

Našim cieľom je navrhnúť a implementovať systém, ktorý predstavili autori článku [1]. Z predstaveného systému sme si vybrali návrh a implementáciu DRS (distribuovaného úložiska pravidiel), do ktorého bude generovať pravidlá aplikácia bežiaca nad ním a to firewall. DRS bude rozdeľovať pravidlá medzi kontroléry. Každý kontrolér spravuje svoju SDN doménu, ako môžeme vidieť na obrázku 1.

### Obrázok 1 Architektúra navrhovaného systému
![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-xcelesova-xvalkoj1/blob/master/docs/dovi_navrh.jpg)

Z obrázku vyplýva, že firewall bude generovať pravidlá, ktoré budú uložené v DRS. DRS bude mať pohľad na celú topológiu. Na kontroléroch bude bežať Ryu kontrolér, ktorý si bude držať pravidlá a toky len pre svoju SDN doménu. Kontrolér sa bude pred vytvorením konkrétneho toku dopytovať na DRS, ktorý mu vygeneruje pravidlo. Na základe toho odošle tok do forwarder-a tak, aby spĺňal zadefinované pravidlá vo firewall-e. Každý kontrolér, DRS a aj firewall budú bežať ako samostatné služby na svojich portoch.

 DRS bude mať uložené všetky pravidlá, ktoré mu vygeneruje firewall. Takto bude vedieť rýchlo reagovať na dopyty od kontrolérov a odpovedať im. Tým pádom dosiahneme rýchlu odozvu. Rozložením pravidiel medzi viacero kontrolérov sa zníži pravdepodobnosť zahltenia niektorého z kontrolérov. Kontroléry budú ovládať len svoju SDN doménu. Nebudú mať prehľad aké toky sú v inej doméne. Budú vedieť len vygenerovať toky na dopravenie sieťovej premávky do druhej domény. Toto riešenie bude otestované voči single kontrolérom Floodlight a ONOS, rovnako ako to urobili autori článku [1].

 Firewall bude generovať pravidlá pre DRS. Tieto pravidlá budú do firewall-u pridané správcom systému. Na tento účel bude vytvorený sprievodca pridaním pravidla. Pravidlá budú povoľovať alebo zakazovať definované druhy komunikácie. Zameriame sa hlavne na ping, web a telnet komunikáciu.

# **3.Testovanie**

V tejto časti popíšeme, ktoré testovacie scenáre použijeme na overenie funkcionality konkrétnych častí nášho systému.

## 3.1.Testovanie priepustnosti

V tomto scenári otestujeme základnú funkcionalitu nášho DRS a to zvýšenie priepustnosti rozdelením pravidiel medzi viacero kontrolérov. Výsledky porovnáme s architektúrou s jedným kontrolérom, Floodlight a ONOS.

## 3.2.Testovanie pravidiel

Tento scenár bude zameraný na testovanie pravidiel. Správca vo firewall-e vytvorí pravidlo na zakázanie komunikácie medzi PC1 a PC2. Bude to testovanie, ako sa vytvoria toky v rámci jednej SDN domény.

Následne otestujeme kontrolu komunikácie medzi SDN doménami. DRS automaticky vygeneruje pravidlá pre všetky kontroléry pri zachytení paketu od zdroja.

Na záver otestujeme dynamické správanie DRS pridávaním a odstraňovaním pravidiel počas behu všetkých služieb. DRS bude dynamicky odosielať pravidlá kontrolérom podľa príkazov, ktoré dostane od firewall-u.

# **4.Zdroje**

[1] WANG, Huan-zhao, et al. A secure and high-performance multi-controller architecture for software-defined networking. Frontiers of Information Technology &amp; Electronic Engineering, 2016, 17.7: 634-646.