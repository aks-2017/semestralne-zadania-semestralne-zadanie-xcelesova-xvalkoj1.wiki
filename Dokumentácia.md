# **Abstrakt**

# **1.Úvod**

Kľúčovým prvkom SDN sietí je riadiaci uzol. Keďže architektúra SDN je centralizovaná, riadiaci uzol sa stáva bodom náchylným na útok, ktorý keď zlyhá, ovplyvní to správanie v celej sieti, ktorú riadil. Môže ísť napríklad o útok zahltením pomocou UDP paketov, kedy na riadiaci uzol prichádza veľké množstvo požiadaviek na vytvorenie toku. Existujú riešenia, kedy je jeden riadiaci uzol nahradený architektúrou s viacerými riadiacimi uzlami, avšak tieto riešenia sú stále založené na architektúre s jedným riadiacim prvkom. Preto prichádza do úvahy riešenie s distribuovaným úložiskom pravidiel na viacero riadiacich uzlov. 

# **2.Analýza**

Súčasťou analýzy tohto projektu budú samotné softvérovo riadené siete, komunikačný protokol OpenFlow, kontroléry - Ryu, ONOS a Floodlight a emulačný nástroj Mininet.

## 2.1.Softvérovo definované siete

Softvérovo riadené siete (SDN) v sebe zahŕňajú sieťovú technológiu zameranú na agilnú a flexibilnú sieť ako virtualizovaná infraštruktúra moderného dátového centra. Cieľom SDN je vytvoriť takú infraštruktúru, ktorá bude umožňovať administrátorom rýchlo reagovať na zmeny v požiadavkách na sieť. Administrátor má v SDN možnosť ovládať premávku siete bez toho aby sa dotkol reálnych zariadení a poskytovať sieťové služby tam, kde sú potrebné. Nemusí brať ohľad na to ako sú jednotlivé zariadenia zapojené. Kľúčovými technológiami sú funkcionálne oddelenie častí, sieťová virtualizácia a automatizácia pomocou programovateľnosti. SDN sa primárne zameriava na oddelenie riadiacej časti siete, ktorá sa stará o to, ako budú pakety prechádzať sieťou, od dátovej časti, ktorá presúva pakety z bodu A do bodu B. SDN prepínače sa správajú ku každému paketu rovnako. V štandardnom fungovaní SDN, pravidlá na spracovanie paketov sú poslané do SDN prepínača z kontroléra. Je to riadiaci prvok, ktorý beží na centrálnom serveri. Sieťové zariadenia sa potom dopytujú na tento kontrolér a on im poskytuje informácie o tom ako majú spracovať sieťovú  premávku. Kontroléry komunikujú so sieťovými zariadeniami pomocou „south bound“ rozhrania, zvyčajne je to OpenFlow ale existujú aj iné protokoly [1]
Riadiaca vrstva je zodpovedná za smerovanie a signalizuje premávku. Riadi pakety medzi sieťovými zariadeniami. V SDN je riadiaca vrstva oddelená od hardvéru a implementovaná do softvéru. To jej umožňuje byť programovateľnou a výsledkom je oveľa flexibilnejšia správa siete. Administrátor je potom schopný riadiť premávku a meniť jednotlivé pravidlá siete – meniť priority paketov alebo blokovať určité typy paketov a to do najmenších detailov. Dátová vrstva, známa tiež ako používateľská alebo prenosná vrstva, je časť siete zodpovedná za prenos sieťovej premávky. [2]
SDN, vďaka oddelenej dátovej a riadiacej vrstve poskytuje výbornú kontrolu nad sieťovou premávkou. Táto vlastnosť so sebou prináša veľa výhod rozšíreného programovania, zvýšený výkon a inovácie v sieťovej architektúre a operáciách. Medzi hlavné výhody SDN patria:
-	Rozšírená konfigurácia: Konfigurácia je jedna z najdôležitejších funkcií. Správna konfigurácia je potrebná hlavne po pridaní nového zariadenia do siete. Vzhľadom na rozdielnosť zariadení od rôznych výrobcov, konfigurácia vyžaduje určitú úroveň manuálnej práce. Je to časovo náročné ako aj hľadanie chýb. SDN poskytuje správu všetkých zariadení, ako sú smerovače, prepínače, NAT, firewally prípadne vyvažovače záťaže, z jedného centrálneho bodu a to automaticky.
-	Zvýšenie výkonu: V sieťových operáciách je hlavným cieľom dosiahnuť maximálne využitie sieťovej infraštruktúry. Naproti tomu, optimalizovanie siete ako celku je ťažká úloha. Aktuálne prístupy k optimalizácii vedú k optimalizovaniu len určitej časti siete. Tieto prístupy sú založené len na lokálnych informáciách, bez brania v úvahu ostatné vrstvy. To môže viesť až ku konfliktným operáciám v sieti. SDN poskytuje možnosť globálnej optimalizácie. SDN dovoľuje centralizovanú kontrolu s globálnym pohľadom na sieť a spätno-väzobnú kontrolu s informáciami z rôznych vrstiev sieťovej infraštruktúry. Takto sa veľa výkonnostných problémov stane manažovateľnými so správne navrhnutými centralizovanými algoritmami.
-	Podporovať inováciu: Sieťové aplikácie by sa mali v budúcnosti skôr inovovať ako predpovedať to, ako sa budú siete správať a tým pádom perfektne vyhovovať požiadavkám budúcich aplikácií. Každý nový nápad čelí hneď implementácii, experimentovaniu a nasadeniu do existujúcej siete. Hlavným problémom je proprietárny hardvér, ktorý je nemožné modifikovať kvôli experimentovaniu. Aj keď je experimentovanie možné, tak je separované v zjednodušenej testovacej vetve. Experimenty takto nedávajú uspokojivé výsledky. SDN posúva inovácie tak, že poskytuje programovateľnú sieťovú platformu na implementovanie, experimentovanie a umiestňovanie nových nápadov, aplikácií a služieb. Vysoká konfigurovateľnosť SDN umožňuje separovanie virtuálnych sietí a to dovoľuje experimentovanie na reálnych zariadeniach. [3]

## 2.2.OpenFlow

OpenFlow je protokol, ktorý umožňuje riadiacemu prvku riadiť sieťové SDN prepínače, aby vedeli kam posielať pakety. Každý SDN prepínač obsahuje proprietárny software, ktorý riadi jeho prevádzku. S použitím OpenFlow protokolu, to ako budú pakety posielané je centralizované. Sieť je takto naprogramovaná nezávisle na SDN prepínačoch a ostatných zariadeniach na dátovej vrstve.

## 2.3.Kontrolér Ryu

Ryu kontrolér je voľne dostupný SDN kontrolér, ktorý je navrhnutý aby zvýšil agilitu siete. To dosahuje tým, že poskytuje jednoduchý pôsob ako spravovať premávku v sieti. Vo všeobecnosti môžeme povedať, že SDN kontrolér je mozgom SDN prostredia. Pomocou južného rozhrania komunikuje s prepínačmi a smerovačmi. Na komunikáciu s biznis logikou a aplikáciami využíva severné rozhranie. Kontrolér je implementovaný v jazyku Python a podporuje OpenFlow protokol.
Tento kontrolér poskytuje softvérové komponenty, ktoré umožňujú jednoduchú a rýchlu tvorbu aplikácií na správu siete. Prístup pomocou komponentov pomáha organizáciám upraviť ich infraštruktúry podľa vlastných predstáv. Vývojári dokážu rýchlo a jednoducho modifikovať existujúce komponenty alebo implementovať ich vlastné aby zabezpečili to, že sieť, ktorú kontrolér ovláda bude spĺňať požiadavky rôznych aplikácií.

## 2.4. Kontrolér ONOS

Open Network Operating System poskytuje riadiacu časť pre softvérovo definované siete, správu sieťových komponentov, ako sú prepínače a poskytuje komunikačné služby koncovým hostiteľom a susedným sieťam. Môže bežať ako distribuovaný systém na viacerých serveroch, čo mu umožňuje využívať zdroje CPU a pamäte viacerých serverov, zatiaľ čo poskytuje odolnosť voči chybám v dôsledku zlyhania servera a potenciálne podporuje upgrade hardvéru a softvéru bez prerušenia sieťovej prevádzky [4].

## 2.5. Kontrolér Floodlight

Floodlight je kontrolér SDN sietí, ktorý ponúka spoločnosť Big Switch Networks, ktorá pracuje s OpenFlow protokolom na riadenie tokov. Kontrolér je zodpovedný za udržiavanie všetkých sieťových pravidiel. Floodlight kontroler je stále open source, nezapojil sa do projektu OpenDaylight. Výhodami Floodlight sú tie, že je vhodný pre vývojárov, nakoľko im umožňuje ľahko prispôsobiť softvér a vyvíjať aplikácie. Zdrojový kód kontrolera je napísaný v jazyku Java. Zahrnuté sú aplikačné rozhrania - REST API, ktoré uľahčujú programovanie rozhrania s produktom a webstránka kontrolera ponúka príklady kódov, ktoré napomáhajú vývojárom pri budovaní kódu. Floodlight funguje v rôznych prostrediach a môže sa zhodovať s tým, čo už majú podniky k dispozícii. Taktiež môže byť spustený ako sieťový backend pre OpenStack pomocou doplnku Neutron.

## 2.6. Mininet

Mininet je sieťový emulátor, ktorý vytvára realistickú virtuálnu sieť s reálnym jadrom, routrami, switchmi a aplikačným kódom na jednom stroji (virtuálny stroj, cloud ...). Na vytvorenie stačí jediný príkaz a to >sudo mn. Mininet je užitočný pre development, výučbu či výskum, keďže poskytuje jednoduchú komunikáciu so sieťou pomocou Mininet CLI (a rozhraním API), umožňuje upravovanie, zdieľanie či nasadenie siete na skutočný hardvér. Tiež je to spôsob, ako vyvíjať a experimentovať s komunikačným protokolom OpenFlowom a SDN sieťami. V súčasnosti je Mininet aktívne vyvíjaný s podporovaný, s licenciou BSD Open Source [5].

# **3.Existujúce riešenie**

Autori [6] predstavili systém, ktorý zvyšuje bezpečnosť a výkon súčasných SDN kontrolérov. Navrhli DRS (Distributed Rule Store - distribuované úložisko pravidiel) pre architektúru s viacerými kontrolérmi. Tento systém dokáže znížiť pravdepodobnosť zahltenia niektorého z kontrolérov. To sa dosiahne tak, že každý kontrolér ovláda svoju doménu. Takže kontrolér má len prehľad o tokoch vo svojej doméne a takto vie rýchlejšie reagovať na zmeny a zvýši sa tým výkon kontroléra. Jednotlivé pravidlá pre kontroléry sú strategicky rozdistribuované medzi kontrolérmi. 

Na ochranu pred škodlivou modifikáciou niektorého z kontrolérov, DRS používa kontrolu konzistencie založenú na MHT. Pravidlá sú ukladané do primárneho kontroléra a potom aj do sekundárnych, aby bola možná detekcia škodlivej modifikácie. 

DRS si pravidlá, ktoré sú vygenerované aplikáciami, napr. na smerovanie, ukladá do vyrovnávacej pamäte. Takto vie rýchlo reagovať na dopyty od kontrolérov a strategicky im priraďovať pravidlá. Tým sa zníži čas potrebný na odozvu a zvýši výkon spracovania.

Testovanie preukázalo efektívnosť kontroly konzistencie a aktualizácie pravidiel. Autori tvrdia, že DRS je výkonnejší a rýchlejší ako Floodlight a ONOS.

# **4.Návrh**

Našim cieľom je navrhnúť a implementovať systém, ktorý predstavili autori článku [6]. Z predstaveného systému sme si vybrali návrh a implementáciu DRS (distribuovaného úložiska pravidiel), do ktorého bude generovať pravidlá aplikácia bežiaca nad ním a to firewall. DRS bude rozdeľovať pravidlá medzi kontroléry. Každý kontrolér spravuje svoju SDN doménu, ako môžeme vidieť na obrázku 1.

### Obrázok 1 Architektúra navrhovaného systému
![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-xcelesova-xvalkoj1/blob/master/docs/images/dovi_navrh.jpg)

Z obrázku vyplýva, že firewall bude generovať pravidlá, ktoré budú uložené v DRS. DRS bude mať pohľad na celú topológiu. Na kontroléroch bude bežať Ryu kontrolér, ktorý si bude držať pravidlá a toky len pre svoju SDN doménu. Kontrolér sa bude pred vytvorením konkrétneho toku dopytovať na DRS, ktorý mu vygeneruje pravidlo. Na základe toho odošle tok do forwarder-a tak, aby spĺňal zadefinované pravidlá vo firewall-e. Každý kontrolér, DRS a aj firewall budú bežať ako samostatné služby na svojich portoch.

DRS bude mať uložené všetky pravidlá, ktoré mu vygeneruje firewall. Tieto pravidlá sa budú ukladať na disk, aby sa nestratili v prípade nečakaného výpadku DRS. DRS bude vedieť rýchlo reagovať na dopyty od kontrolérov a odpovedať im. Tým pádom dosiahneme rýchlu odozvu. Rozložením pravidiel medzi viacero kontrolérov sa zníži pravdepodobnosť zahltenia niektorého z kontrolérov. Kontroléry budú ovládať len svoju SDN doménu. Nebudú mať prehľad aké toky sú v inej doméne. Budú vedieť len vygenerovať toky na dopravenie sieťovej premávky do druhej domény. Toto riešenie bude otestované voči single kontrolérom Floodlight a ONOS, rovnako ako to urobili autori článku [6].

Firewall bude generovať pravidlá pre DRS. Tieto pravidlá budú do firewall-u pridané správcom systému. Na tento účel bude vytvorený sprievodca pridaním pravidla. Pravidlá budú povoľovať alebo zakazovať definované druhy komunikácie. Zameriame sa hlavne na ping, web a telnet komunikáciu.

### Obrázok 2 Activity diagram pridania pravidla do firewallu
![](https://github.com/aks-2017/semestralne-zadania-semestralne-zadanie-xcelesova-xvalkoj1/blob/master/docs/images/activity_diagram_dovi.jpg)

Obrázok 2 znázorňuje vytvorenie a pridanie nového pravidla do DRS. Správca vytvorí nové pravidlo pomocou sprievodcu vo firewall-i. Toto pravidlo sa odošle do DRS a skontroluje sa, či sa náhodou už rovnaké pravidlo nenachádza v databáze. Ak tam také pravidlo ešte nie je, tak sa vytvorí a skontroluje sa, či toto nové pravidlo ovpyvňuje nejaké existujúce toky. V prípade, že ovplyvňuje, tak sa aktualizujú pravidlá v kontroléroch a tým pádom aj toky vo forwarderoch.

# **5.Implementácia**

Na implementáciu bol využitý jazyk Python.
 
## 5.1.Firewall


# **6.Testovanie**

V tejto časti popíšeme, ktoré testovacie scenáre použijeme na overenie funkcionality konkrétnych častí nášho systému.

## 6.1.Testovanie priepustnosti

V tomto scenári otestujeme základnú funkcionalitu nášho DRS a to zvýšenie priepustnosti rozdelením pravidiel medzi viacero kontrolérov. Výsledky porovnáme s architektúrou s jedným kontrolérom, Floodlight a ONOS.

## 6.2.Testovanie pravidiel

Tento scenár bude zameraný na testovanie pravidiel. Správca vo firewall-e vytvorí pravidlo na zakázanie komunikácie medzi PC1 a PC2. Bude to testovanie, ako sa vytvoria toky v rámci jednej SDN domény.

Následne otestujeme kontrolu komunikácie medzi SDN doménami. DRS automaticky vygeneruje pravidlá pre všetky kontroléry pri zachytení paketu od zdroja.

Na záver otestujeme dynamické správanie DRS pridávaním a odstraňovaním pravidiel počas behu všetkých služieb. DRS bude dynamicky odosielať pravidlá kontrolérom podľa príkazov, ktoré dostane od firewall-u.

# **7.Zdroje**
[1] ROUSE, M. and BURKE, J.: Software-defined networking. [Online] http://searchsdn.techtarget.com/definition/software-defined-networking-SDN

[2] ROUSE, M.: Data plane (DP). [Online] http://searchsdn.techtarget.com/definition/data-plane-DP

[3] XIA, Wenfeng, et al. A survey on software-defined networking. IEEE Communications Surveys & Tutorials, 2015, 17.1: 27-51.

[4] https://wiki.onosproject.org/

[5] https://github.com/mininet

[6] WANG, Huan-zhao, et al. A secure and high-performance multi-controller architecture for software-defined networking. Frontiers of Information Technology &amp; Electronic Engineering, 2016, 17.7: 634-646.
