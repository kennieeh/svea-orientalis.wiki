Welcome to the svea-orientalis wiki!

# Minimum Viable Product

För att kunna ha en första release krävs:
- [ ] Ett sätt att trigga återföreningen (Sverige)
- [ ] Ett sätt att trigga återföreningen (Finland)
- [ ] Partier i Finland som faktioner (svekomaner, fennomaner)?
- [ ] Någon sorts flavor-events för Finland
- [ ] Flavor-events för Sverige?


Återföreningen, komponenter

## Sverige:

### Journal Entries

Namespace: so_je_swe_<SO_1> (all lowercase)

#### Svea Orientalis, eller Vägen till Återförening

- [ ] SO_1: It is Gone, but not Forgotten
* Tanken är en första JE för att få bollen i rullning.
- [ ] SO_2: Debate
* Bollen rullar. FIN ska bli SWE. Men hur? SWE har visat sina intentioner, triggar events tills X
- [ ] SO_3a: Prepare the guns
* Krig. En speciell sort.
- [ ] SO_3b: Prepare the diplomats
* På fredlig väg kan vi övertyga RUS

### Events

Namespace: so_reunion_swe.X (X = EvX)

#### Triggade av SO_1 (10-19)
- [ ] Ev10: Reserverad för beslutet - Välj en väg (blanda sig i FIN eller fokusera på väst) - påverkar vilka JE som ska fås
- [ ] Ev11: Debatten om Öst - är det värt besväret?
- [ ] Ev12: En delegation från FIN på besök

#### Triggade av SO_2 (20-39)
- [ ] Ev20: Reserverad för beslutet (ska man satsa på fred eller krig)
- [ ] Ev21: Debatt om FIN, vad ska SWE satsa på?
- [ ] Ev22: Oroligheter - riskerar SWE freden?

#### Triggade av SO_3a (40-49)
- [ ] Ev40: Reserverad för krigsbeslutet
- [ ] Ev41: Protester mot krigsindustrin
- [ ] Ev42: Ska SWE satsa på flottan eller armén?

#### Triggade av SO_3b (50-59)
- [ ] Ev50: Reserverad för diplomatbeslutet
- [ ] Ev51: Radikalerna uppviglar till en mer aggressiv linje. Oroligheter på gatorna.
- [ ] Ev52: Vi behöver bättre diplomater. Ätten Brahe, varthän for ni?

### Variabler

Namespace: so_var_swe_<var>
- [ ] so_var_swe_reunion = Används av SO_1/Ev10 för att kollas av andra som kräver valet att bry sig om FIN
- [ ] so_var_swe_so_1 = Används av SO_1 för att tracka progress för SO_1 (ungefär "hur länge har debatten pågått")

<details><summary>Legacy</summary>

### Journal Entries
- [x] JE1 (je_so_reunion_swe_provoke): Uppvigla till Finlands självständighet
- [x] JE2 (je_so_reunion_swe_svecoman): Få sentimentet för återförening att växa (onPulse), svekomaner - onComplete: trigga återföreningskrig (SWE:Ev3)
- [ ] JE3 (je_so_reunion_swe_fennoman): Få sentimentet för självständighet att växa (onPulse), fennomaner - onComplete: trigga självständighetskrig (SWE:Ev4)
- [ ] JE4 (je_so_reunion_swe_dip): Ett självständigt Finland, kan vi övertala dem att återförenas?
- [ ] JE5 (je_so_reunion_swe): Få Finland att återförenas
- [x] JE6 (je_so_reunion_reunification_war): Triggas av att återföreningskriget startar (SWE:Ev2), slutar med annekteringen av FIN för att simulera återföreningen

### Events
- [x] Ev1: (triggas av att spelaren uppnår X relation med Finland) Ska SWE stöda svekomaner eller fennomaner i FIN?
- [x] Ev2: (triggas av att förhållandena för finländsk återförening är optimala och att FIN valt aktiv motstånd mot RUS) - trigga ett återföreningskrig med FIN mot RUS
- [ ] Ev3: (triggas av att förhållandena för finländsk självständighet är optimala (definiera)) - trigga ett självständighetskrig för FIN mot RUS
- [ ] Ev4: (triggas av att FIN är självständigt utan SWE lagt sig i) försök övertala FIN på diplomatisk väg att återförenas? - Triggar FIN:Ev4
- [ ] Ev5: (triggas av att FIN återförenas) - ?
- [x] Ev6: (triggas av JE2 onPulse) - återkommande för att stöda svekomanernas kamp i FIN, triggar FIN:Ev2
- [x] Ev7: (triggas av JE3 onPulse) - återkommande för att stöda fennomanernas kamp i FIN, triggar FIN:Ev3
</details>

## Finland

### Journal Entries

Namespace: so_je_fin_<VtF_1> (all lowercase)

#### Vägen till frihet - återförening eller självständighet
- [x] Vtf_start: Initiation
* Används för att trigga variabeln som krävs för Vtf_1
- [x] VtF_1: Resist the Czar
* Passivt eller aktivt motstånd? -> välj "stig" i praktiken. På längre sikt kanske en funktion som påverkas av en pågående debatt, snarare än ett vägval i början?
- [x] VtF_2a: Passive resistance
* Passivt motstånd -> undvik aktiv konflikt, fokusera på "mjuka värden"? 
- [x] VtF_2b: Active resistance
* Aktivt motstånd. Vad?
- [ ] VtF_3a: Knyt näven i fickan, recitera Kalevala
* Passivt motstånd, fas 2. Nationalismen gror.
- [ ] VtF_3b: We need Jaegers
* Aktivt motstånd, fas 2.
- [ ] VtF_4a: If the Bear is passive too...
* Passivt motstånd, fas 3. Sprid det till Ryssland?
- [ ] VtF_4b: Operation klappa björnen med bly
* Aktivt motstånd, fas 3. Blir det krig nu?

#### Svensk inblandning

- [ ] SI_1: SWE stöder svekomaner. Triggar återkommande evenemang
* Med ett understöd för svekomanerna växer deras ställning kontinuerligt. Det här leder till friktion (en OnYearlyPulse triggar ett av några evenemang på måfå, där spelaren kan kämpa emot eller spela med).
- [ ] SI_2: SWE stöder fennomaner. Triggar återkommande evenemang
* Samma som SI_1, men fennomaner.

### Events

Namespace: so_reunion_fin.X (X = EvX)

#### Triggade av SWE (10-19) (legacy just nu)
- [ ] Ev10: (triggas av SWE:Ev1) - Sverige blandar sig i det nationalistiska uppvaknandet - välj hur FIN känner
- [ ] Ev11: (triggas av SWE:Ev6 där SWE väljer att aktivare stöda svekomaner) Sverige stöder, stretar FIN emot?
- [ ] Ev12: (triggas av SWE:Ev7 där SWE väljer att aktivare stöda fennomaner) Sverige stöder, stretar FIN emot?

#### Triggade av SI_1 (20-29)
- [ ] Ev20: Svekoman-event 1
- [ ] Ev21: Svekoman-event 2
- [ ] Ev22: Svekoman-event 3
- [ ] Ev23: Svekoman-event 4
- [ ] Ev24: Svekoman-event 4

#### Triggade av SI_2 (30-39)
- [ ] Ev30: Fennoman-event 1
- [ ] Ev31: Fennoman-event 2
- [ ] Ev32: Fennoman-event 3
- [ ] Ev33: Fennoman-event 4
- [ ] Ev34: Fennoman-event 5

#### Triggade av Vägen till Frihet (40-49)
- [x] Ev40: Valet: Ska Vägen till Frihet vara aktivt eller passivt motstånd? (Triggas när VtF_1 är avklarat.)
- [x] Ev41: Rysk tvångsmönstring. Aktivt eller passivt motstånd?
- [x] Ev42: Ryssland begränsar självstyret. Hur reagera?
- [x] Ev43: Torgmöte
- [ ] Ev44: VtF-event 5
- [ ] Ev45: VtF-event 6
- [ ] Ev46: VtF-event 7
- [ ] Ev47: VtF-event 8
- [ ] Ev48: VtF-event 9
- [ ] Ev49: VtF-event 10

#### Triggade av Vägen till Frihet 2a - passivt motstånd (50-59)
- [ ] Ev50: Reserverad för att triggas när Vtf_2a är klart
- [ ] Ev51: VtF-event 2
- [ ] Ev52: VtF-event 3
- [ ] Ev53: VtF-event 4
- [ ] Ev54: VtF-event 5
- [ ] Ev55: VtF-event 6
- [ ] Ev56: VtF-event 7
- [ ] Ev57: VtF-event 8
- [ ] Ev58: VtF-event 9
- [ ] Ev59: VtF-event 10

#### Triggade av Vägen till Frihet 3a - passivt motstånd (60-69)
- [ ] Ev60: Reserverad för att triggas när Vtf_3a är klart
- [ ] Ev61: Motstånd mot förryskningen, nu även i Ryssland?
- [ ] Ev62: VtF-event 3
- [ ] Ev63: VtF-event 4
- [ ] Ev64: VtF-event 5
- [ ] Ev65: VtF-event 6
- [ ] Ev66: VtF-event 7
- [ ] Ev67: VtF-event 8
- [ ] Ev68: VtF-event 9
- [ ] Ev69: _nice_

#### Triggade av Vägen till Frihet 2b - aktivt motstånd (70-79)
- [ ] Ev70: Reserverad för att triggas när Vtf_2b är klart
- [ ] Ev71: VtF-event 2
- [ ] Ev72: VtF-event 3
- [ ] Ev73: VtF-event 4
- [ ] Ev74: VtF-event 5
- [ ] Ev75: VtF-event 6
- [ ] Ev76: VtF-event 7
- [ ] Ev77: VtF-event 8
- [ ] Ev78: VtF-event 9
- [ ] Ev79: VtF-event 10

#### Triggade av Vägen till Frihet 3b - aktivt motstånd (80-89)
- [ ] Ev80: Reserverad för att triggas när Vtf_3a är klart
- [ ] Ev81: Mordet på rysk politiker
- [ ] Ev82: VtF-event 3
- [ ] Ev83: VtF-event 4
- [ ] Ev84: VtF-event 5
- [ ] Ev85: VtF-event 6
- [ ] Ev86: VtF-event 7
- [ ] Ev87: VtF-event 8
- [ ] Ev88: VtF-event 9
- [ ] Ev89: VtF-event 10

#### Triggade av Vägen till Frihet 4a - passivt slutligt motstånd (90-94)
- [ ] Ev90: Reserverad för att triggas när Vtf_4a är klart
- [ ] Ev91: VtF-event 2
- [ ] Ev92: VtF-event 3
- [ ] Ev93: VtF-event 4
- [ ] Ev94: VtF-event 5

#### Triggade av Vägen till Frihet 4b - aktivt slutligt motstånd (95-99)
- [ ] Ev95: Reserverad för att triggas när Vtf_4b är klart
- [ ] Ev96: VtF-event 2
- [ ] Ev97: VtF-event 3
- [ ] Ev98: VtF-event 4
- [ ] Ev99: VtF-event 5


<details><summary>Flavor-stuff (icke-återförening)</summary>

## Sverige:

## Finland:

### States:
Återspeglar Finlands [län på 1800-talet](https://sv.wikipedia.org/wiki/Finlands_l%C3%A4n#/media/Fil:Provinces_of_Finland_1831_-_1918.svg) (Åland skilt)

- [ ] STATE_SOUTHERN_FINLAND = Nylands län
- [ ] STATE_FINLAND_PROPER = Egentliga Finlands län (Åbo och Björneborgs län)
- [ ] STATE_TAVAST = Tavastehus län
- [ ] STATE_MICHELS = S:t Michels län
- [ ] STATE_KUOPIO = Kuopio län
- [ ] STATE_OULU = Uleåborgs län (hellre än Lappland)
- [ ] STATE_WEST_KARELIA = Wiborgs län
- [ ] STATE_ALAND = Åland
- [ ] STATE_OSTROBOTHNIA = Vasa län

### Events:
- [ ] EvF1: Kalevala
- [ ] EvF2: Svenskt hjälteepos
</details>

<details><summary>Avklarade ting</summary>

- [x] Lära sig att en TODO-list heter "task list"
- [x] Det var \<p\>-taggar runt av någon anledning?
- [x] Lära sig collapsible sections...
- [x] [Befolkningsdata i Finland 1836. hur många finlandssvenskar?](https://github.com/kennieeh/svea-orientalis/wiki/Bibliotek#befolkningsm%C3%A4ngd)
- [x] Hitta lista på kvinnonamn (med stafning) för perioden. (stafningen uteblev)

</details>