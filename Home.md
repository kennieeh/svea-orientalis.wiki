Welcome to the svea-orientalis wiki!

# Minimum Viable Product

För att kunna ha en första release krävs:
- [ ] Ett sätt att trigga återföreningen (Sverige)
- [ ] Ett sätt att trigga återföreningen (Finland)
- [ ] Partier i Finland som faktioner (svekomaner, fennomaner)?
- [ ] Någon sorts flavor-events för Finland
- [ ] Flavor-events för Sverige?


<details><summary>Återföreningen, komponenter</summary>

## Sverige:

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


## Finland

### Journal Entries

Namespace: so_je_fin_<VtF_1> (all lowercase)

#### Vägen till frihet - återförening eller självständighet
- [ ] VtF_1: Passivt eller aktivt motstånd? -> välj "stig" i praktiken. På längre sikt kanske en funktion som påverkas av en pågående debatt, snarare än ett vägval i början?
- [ ] VtF_2a: Passivt motstånd -> undvik aktiv konflikt, fokusera på "mjuka värden"? 
- [ ] VtF_2b: Aktivt motstånd
- [ ] VtF_3a: Knyt näven i fickan, recitera Kalevala
- [ ] VtF_3b: Organisera jägarna, signalera åt svensken
- [ ] VtF_4a: Destabilisera RUS
- [ ] VtF_4b: Operation klappa björnen med bly

#### Svensk inblandning

- [ ] SI_1: SWE stöder svekomaner. Triggar återkommande evenemang (20-29)
- [ ] SI_2: SWE stöder fennomaner. Triggar återkommande evenemang (30-39)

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
- [ ] Ev40: VtF-event 1
- [ ] Ev41: VtF-event 2
- [ ] Ev42: VtF-event 3
- [ ] Ev43: VtF-event 4
- [ ] Ev44: VtF-event 5

#### Triggade av Vägen till Frihet - passivt motstånd (50-69)
- [ ] Ev50: VtF-event 1
- [ ] Ev51: VtF-event 2
- [ ] Ev52: VtF-event 3
- [ ] Ev53: VtF-event 4
- [ ] Ev54: VtF-event 5

#### Triggade av Vägen till Frihet - aktivt motstånd (70-89)
- [ ] Ev70: VtF-event 1
- [ ] Ev71: VtF-event 2
- [ ] Ev72: VtF-event 3
- [ ] Ev73: VtF-event 4
- [ ] Ev74: VtF-event 5

</details>

<details><summary>Flavor-stuff (icke-återförening)</summary>

## Sverige:

## Finland:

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