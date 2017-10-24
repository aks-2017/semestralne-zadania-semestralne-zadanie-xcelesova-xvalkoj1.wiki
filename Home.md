# Slovenská technická univerzita

Fakulta informatiky a informačných technológii

Ilkovičova 2, 812 19 Bratislava











# Bezpečná a vysoko výkonná architektúra s viacerými kontrolérmi pre softvérovo riadené siete

##













**Meno a priezvisko:**         Bc. Barbora Čelesová, Bc. Jozef Vaľko

**Študijný program:**         Internetové technológie

**Akademický rok:**         2017/2018

**Predmet:**                 Distribúcia obsahu v internete

1. 1.Existujúce riešenie

Autori [1] predstavili systém, ktorý sa zaoberá bezpečnostnými a výkonnostnými problémami súčasných SDN kontrolérov. Autori navrhli DRS (distribuované uloženie pravidiel), nové riešenie s viacerými kontrolérmi, ktoré môže pomôcť zmierniť bezpečnostné riziká v SDN a zlepšiť výkon SDN kontrolérov. Konkrétne, DRS dokáže zmierniť útok prostredníctvom zahltenia kontroléra strategickým rozdistribuovaním jednotlivých pravidiel tokov medzi kontroléry. DRS navyše používa kontrolu konzistencie založenú na MHT aby detegovalo zmeny pravidiel. Na zvýšenie výkonu DRS využíva ukladanie pravidiel do vyrovnávacej pamäte. Tým sa zníži čas potrebný na odozvu a zvýši výkon spracovania. Testovanie preukázalo efektívnosť kontroly konzistencie a aktualizácie pravidiel. Autori tvrdia, že DRS je výkonnejší a rýchlejší ako Floodlight a ONOS.

1. 2.Návrh

Našim cieľom je navrhnúť a implementovať systém, ktorý predstavili autori článku [1]. Z predstaveného systému sme si vybrali návrh a implementáciu DRS (distribuovaného úložiska pravidiel), do ktorého bude generovať pravidlá aplikácia bežiaca nad ním a to firewall. DRS bude rozdeľovať pravidlá medzi kontroléry. Každý kontrolér spravuje svoju SDN doménu, ako môžeme vidieť na obrázku 1.

![](https://www.draw.io/?lightbox=1&highlight=0000FF&edit=_blank&layers=1&nav=1&title=dovi_navrh#R7V1Nl6MsFv41WVaOgp%2FLqnT3O4v5qHN6MfOu%2BhgliVNGHDVVlffXD0QwIJqQRGO629pURECE5z73XrjgDC62n3%2FkQbb5B45QMgNG9DmDX2YAAOi65B9N2fMUy6hS1nkcVWnmMeF7%2FBdiiTzbLo5QIWUsMU7KOJMTQ5ymKCyltCDP8YecbYUT%2BalZsEZKwvcwSNTUf8dRualSPds4pv8NxesNf7JpsDvbgGdmCcUmiPCHkAS%2FzuAix7isfm0%2FFyihvcf7pSr3reNu3bAcpaVOAQstV44Poiiy%2FMiFT6yC9yDZsXedASchVb2sMKmRdmmC88Md53872sqXGYDG4U9MMopyz3qLJyZxip42rFueSZZDr9jkR1WCPuCpOIw1vWsZ2adYo7Om%2F7%2FERZnHyx1%2BD9LZAs6efVqe%2FHh5TvBsYc9evsbFG6Z9kAfvcRRT6FUvQDqheoeqJtb%2FdTNBjndphGi%2FmOT2xyYu0fcsCOndD4JjkrYptwm7nQRLlLwE4dv6UGzBeiXFKcn%2FQtqI39Ci7ioYuf7SoO%2B5ipNESF%2BtkBOGrHcZzm2DXQv5vh3%2BSHqG8niLSpTTpsXpmtym2d9RXsYEn89JvE5J2jaOIvpeVTtfcRGXMaY3QoILlAsl%2Ft7IUJcMWFV1iQ3O479IswLeB0Eeik1myCH1os9ONJo1xgk7IExeJd%2BTLLyAw8RiXwtOdf1xlDKX59kIEuaytIAJ9rqu%2Boh98oPBX08UwHCi0IA6aIX6wtRFLiGRjP7cfq4p4c7DuAjxvEA5GYxiHuLtdpeSsaYjXPyokmU0R0GxOSC%2FBaIGdDzfbQP16vBX3%2BFMCHTQdRqwnYIliAloERPW%2BSrsE7QqBUznFXL6gCwAQIJsDUUBsralItZ2%2BkcsVBC7ABNYHggs3iOBBSrQQBGxctgl60OChzhkYy1gAH3G5X9o8txmV38ernyPXb5yPcXKFmWQl8%2FU9BK1JEn7FtMWH%2FKgNGrkICnC%2Ff%2BistyzAQ12JSZJOC83eI1TAh6MM9Y4BXv1SKvY09W7VV%2FRDjo99KQ%2F8S4PUYd1ZbXDI0cJEbh3ue62wWZFX3F80EAch1BWmw7w5SpIR69RyUo1IFM34yoU2SrnXKcluWqryhYZMe80NGe7kfgtztFHkIiWX1Wh%2FJAxDcKlZ1t2m0HohWgyCDsNwicwokHImVnA%2Bh8oRTn1RWIkuxzXM2tKWilQK7388zoSxRlK702iJxVtPyTKKacitQ6iPYmqJ2NumJ7V7mpcy8U8C16tCtQ7zTotNNvAGCWerFPm2FRIsOTZjY7O7%2Bw125Vl0bJbjBezRRatIYTRss%2F3yJHAjd4J3Ak90iKVwKMAeavwAqEgA1X%2Bi3J3uWcN1eLNdoSogzfK4Jje%2BcHp8EM%2B4jLcoGL%2BgfPDSGQ%2FqqSRfJAlLku8bVGoJWVKfQdEw7jsacBZDdCU6c1RhdU0zBZXYwg4%2BBMcRoaD6XoSHmx7PDgA9xb7iHme%2FDe3jdqcTsGWou8vWFPm3LD49W%2FoqnaZFyd9V0%2FD7PLbQahtU10NKa8HSBGUONJsBoDngeW5kpU%2BdydcXYYrboiexJU3Fq6MSXONrbk82ZIBzoiqi1tVt%2FGMRDL2eY7xPZlj7IliLqMYHiPwiKoLqowy4Dz8qemlCVL9QkoI6Liz1mqL4pi01l3db0eeXhzV3%2FInpfUTMgx4YIbhC459Ki0NX8sEMqZ8MIGqd1CN58SDSW09mNoa1dmyBrCMLzWLBTU2UYwWxUD%2FkfWWuhLxulADodpZhiAt25HxL34EafSDBl5kG5QHSTHPwp%2BcaDSW7Xue1bFlooEt61N8yWLouA6rl0mdiWfuyzOWxrxxZUCMwDOWOm%2F8urAmnrk7z1im%2FTg8o0ZFfP%2FyT5IQ4W0Q03hH1eCh0SHymMvDybtYGHuWpITrdYYEtgXGPO6I1pvAeGRDS2ADDw4SRxQMERHonvdYhg7LAvLyyMhRWRpxakNGZXlgCR1HJcPIRl5kXYDci8NkKyI8K3Q1kV4nGm47FMYJ8moL%2FZ7c9X7d9Y4B5%2B66L8l%2By26S%2B8V4qcHRExruiwZguo8DB43w3AkOw5KD1zCURg0B1TAMJjzclR7AqHjQsJwnPNzTeBgVDlCFw%2BtCnZab5ktu965Pg8IEEijGnC6B6nTJq%2FZ%2B9gkTPSoOx3sYUFgqUTTm0FTW%2BB3n0M5IuQdl03DEOTSoTotfs%2FpSRzzqBijNpuikk%2BA5sxtEZxPuracdXB1I0g%2Bkqq0dNaSqnR1nthk5MqyqHSQTrvRxZWngyh4LV3YPuLps49psWiS%2BCU7OA8MJOr3Q1BT5%2F3iar2MJc3hI9cFQU6j3I7JUh0U%2FfChLP8bUFB11V0jxCbXHhNQAR89NkBocUjoHAIyl%2BOw%2BDgC48EyJXwlQt57bdZXa0%2BGo0eYQejHOJ0tq2PM0dShpLPfOVvcafMHZviSVOsGWThCnyyKbHc%2BjjOJ3fhZlGtC3wm974axK4XbP0DTPA9MyoIhMeoKeAbTAyU4hfDBwnuS7cJe%2F1%2Bd%2B9oNUcB6o1um4V3pmIQ8Qrk%2FDZNeXnVlI%2Bj3YCxkyeoJhITy8ebxsI5AE%2BkZDLqoa20s%2FNdsM5eYNcl4iX6ES1w7zOEKzhTV7%2BcoP7DwrhkQC8fsNIiji6Px0s2jPmnMD6Iil11AYhmFerh3CJCgK2jhBBs2RZbCVWB5IFoEtL6HZ5j1EEZq3iKK8jFsb9MNKonoWxaQFf10teAf1pcIayPVCYM9tzwPQBr5lmi73RXiNFTcop6G31OvMXeNYk%2FwUy%2FLnpHLHYlks%2BSEdR65fKvDuT6h7waR7f2Pd28kAlC09R45B5bGEtzKA484FgXcchQ%2BOcmpDPt1%2BMR%2B4dEGfP8NyGxuvCB%2FUtwzu%2FPVMB35T%2F7v%2BBXQg9329nD0sG6j7Qg76nyRR9a6IfXWGfnL4tpd5L%2FGHEAryT1VVV6zHryLdLFzF8GUK833%2FVvm%2F2fY%2Ba0d4lix5sB8SAQ1VW0fF9SzDwGg8B16k0hsMwG2fYYVY3c3zKsupkeU6Sv0Np2959d2%2BMtVxAUgBAvTqMX7exQeDsgQXF1MSFS2r%2FycliON5yLYYAkfsouoArhZe7IcddA5VPGtj%2BM2j967yzFXXGzS2U3kNY7rDjLjVxW98wfMyF99smCHDsEPL5o2JHX5VdtCX9FNiDM%2BLcePkjp7E2HNl50BXjFVj2jfncguBa85N5%2FjnDjMl0PQBbiOIu8wBqjt5Hs8HoF9MOeq6wyeiNBZsPU%2ByoE3uOvz2wn8ykuRWJ4COjiVree7M3koPBpw7ogw3JLwhLtpTB5Z3olrT8%2BW7A80l%2Bg2%2BYmSg6Xg0eLMxiXINcZDL45fOq%2BzHD8bDr%2F8H)

Obrázok 1 Architektúra navrhovaného systému

Z obrázku vyplýva, že firewall bude generovať pravidlá, ktoré budú uložené v DRS. DRS bude mať pohľad na celú topológiu. Na kontroléroch bude bežať Ryu kontrolér, ktorý si bude držať pravidlá a toky len pre svoju SDN doménu. Kontrolér sa bude pred vytvorením konkrétneho toku dopytovať na DRS, ktorý mu vygeneruje pravidlo. Na základe toho odošle tok do forwarder-a tak, aby spĺňal zadefinované pravidlá vo firewall-e. Každý kontrolér, DRS a aj firewall budú bežať ako samostatné služby na svojich portoch.

 DRS bude mať uložené všetky pravidlá, ktoré mu vygeneruje firewall. Takto bude vedieť rýchlo reagovať na dopyty od kontrolérov a odpovedať im. Tým pádom dosiahneme rýchlu odozvu. Rozložením pravidiel medzi viacero kontrolérov sa zníži pravdepodobnosť zahltenia niektorého z kontrolérov. Kontroléry budú ovládať len svoju SDN doménu. Nebudú mať prehľad aké toky sú v inej doméne. Budú vedieť len vygenerovať toky na dopravenie sieťovej premávky do druhej domény. Toto riešenie bude otestované voči single kontrolérom Floodlight a ONOS, rovnako ako to urobili autori článku [1].

 Firewall bude generovať pravidlá pre DRS. Tieto pravidlá budú do firewall-u pridané správcom systému. Na tento účel bude vytvorený sprievodca pridaním pravidla. Pravidlá budú povoľovať alebo zakazovať definované druhy komunikácie. Zameriame sa hlavne na ping, web a telnet komunikáciu.

1. 3.Testovanie

V tejto časti popíšeme, ktoré testovacie scenáre použijeme na overenie funkcionality konkrétnych častí nášho systému.

1.
  1. 3.1.Testovanie priepustnosti

V tomto scenári otestujeme základnú funkcionalitu nášho DRS a to zvýšenie priepustnosti rozdelením pravidiel medzi viacero kontrolérov. Výsledky porovnáme s architektúrou s jedným kontrolérom, Floodlight a ONOS.

1.
  1. 3.2.Testovanie pravidiel

Tento scenár bude zameraný na testovanie pravidiel. Správca vo firewall-e vytvorí pravidlo na zakázanie komunikácie medzi PC1 a PC2. Bude to testovanie, ako sa vytvoria toky v rámci jednej SDN domény.

Následne otestujeme kontrolu komunikácie medzi SDN doménami. DRS automaticky vygeneruje pravidlá pre všetky kontroléry pri zachytení paketu od zdroja.

        Na záver otestujeme dynamické správanie DRS pridávaním a odstraňovaním pravidiel počas behu všetkých služieb. DRS bude dynamicky odosielať pravidlá kontrolérom podľa príkazov, ktoré dostane od firewall-u.

1. 4.Zdroje

[1] WANG, Huan-zhao, et al. A secure and high-performance multi-controller architecture for software-defined networking. Frontiers of Information Technology &amp; Electronic Engineering, 2016, 17.7: 634-646.