# Pīļu mednieks: Mazais poligons — spēles dizaina dokuments

**Autors:** TOMATS69  
**Plānotā valoda:** C++  
**Žanrs:** vienkārša arkādes mērķēšanas spēle

## A. Nosaukums un spēles ideja

Iedvesmu gūstu no [Duck Hunt spēles apraksta](https://en.wikipedia.org/wiki/Duck_Hunt), kurā spēlētājs mēģina trāpīt lidojošiem mērķiem. *Pīļu mednieks: Mazais poligons* būs 2D arkādes spēle, kurā spēlētājs ar tastatūru vada tēmēkli un šauj uz ekrānā lidojošām pīlēm. Galvenais uzdevums ir trāpīt vismaz septiņām no desmit pīlēm un iegūt pēc iespējas vairāk punktu. Spēle paredzēta iesācējiem un ikvienam, kam patīk īsas, vienkāršas refleksu spēles. Saglabāšu oriģinālās idejas — kustīgu pīli, tēmēšanu un šāvienu —, bet vienkāršošu vadību, grafiku un spēles norisi: nebūs gaismas pistoles, suņa, vairāku pīļu vienlaikus vai sarežģītu līmeņu.

## B. Mērķis, noteikumi un spēles cikls

Spēlētājam vienā mēģinājumā jānomērķē uz **10 pīlēm**. Katrs trāpījums dod **100 punktus**; lai uzvarētu, jātrāpa vismaz 7 pīlēm (700 punkti). Katru pīli var mēģināt nomedīt vienu reizi: nospiežot šāviena taustiņu, tiek pārbaudīts, vai tēmēklis pārklājas ar pīli. Ja pārklājas, pīle ir trāpīta; ja ne, tas ir netrāpījums. Pīle, kas aizlido ārpus laukuma, arī skaitās netrāpīta. Pēc desmit pīlēm mēģinājums beidzas — rezultāts nosaka uzvaru vai zaudējumu. **Enter** sāk jaunu mēģinājumu, bet **R** pēc spēles beigām ļauj to atkārtot.

### Tipisks spēles cikls

1. Spēlētājs nospiež **Enter**, lai sāktu mēģinājumu.
2. Pīle parādās un lido pāri spēles laukumam; spēlētājs virza tēmēkli ar bulttaustiņiem.
3. Spēlētājs nospiež **Space**, lai izdarītu vienu šāvienu uz pīli.
4. Spēle parāda trāpījumu vai netrāpījumu un palaiž nākamo pīli; aizlidojusi pīle arī tiek ieskaitīta kā netrāpījums.
5. Pēc 10 pīlēm spēle parāda punktus un uzvaras vai zaudējuma paziņojumu; **R** sāk atkārtotu mēģinājumu.

## C. Vadība

| Darbība | Taustiņš | Rezultāts |
|---|---|---|
| Sākt mēģinājumu | Enter | Sākas jauna spēle ar 10 pīlēm un 0 punktiem. |
| Pārvietot tēmēkli | Bulttaustiņi | Tēmēklis pārvietojas pa spēles laukumu. |
| Šaut uz pašreizējo pīli | Space | Pārbauda trāpījumu; pīle tiek atrisināta un sākas nākamā. |
| Atkārtot mēģinājumu pēc beigām | R | Rezultāts un skaitītāji tiek atiestatīti, un spēle sākas no jauna. |

## D. Spēles objekti un mehānikas

| Objekts | Uzdevums | Uzvedība vai mijiedarbība |
|---|---|---|
| Pīle | Kustīgs mērķis | Lido pa laukumu; trāpījums dod 100 punktus, bet aizlidošana tiek skaitīta kā netrāpījums. |
| Tēmēklis | Spēlētāja vadīts objekts | Pārvietojas ar bulttaustiņiem; Space pārbauda tā pārklāšanos ar pīli. |
| Spēles lauks | Nosaka kustības robežas | Ierobežo tēmēkļa kustību; pīle, kas šķērso lauka malu, tiek uzskatīta par aizlidojušu. |
| Rezultāta josla | Parāda spēles informāciju | Attēlo punktus, trāpījumus un atlikušo pīļu skaitu; spēles beigās rāda iznākumu. |

**Galvenās mehānikas:**

- Tēmēkļa pārvietošana un tā pozīcijas ierobežošana spēles laukumā.
- Pīles kustība pāri laukumam un aizlidošanas noteikšana.
- Šāviens, sadursmes/pārklāšanās pārbaude un punktu piešķiršana.
- Desmit mērķu uzskaite, uzvaras vai zaudējuma noteikšana un atkārtota sākšana.

**Sadursmes piemērs:** kad spēlētājs nospiež **Space**, programma salīdzina tēmēkļa centru ar pīles taisnstūrveida robežām. Ja tēmēkļa punkts atrodas pīles robežās, tas ir trāpījums: rezultātam pieskaita 100 punktus, trāpījumu skaitu palielina par vienu, un pašreizējā pīle pazūd. Ja punkts atrodas ārpus robežām, tas ir netrāpījums; punktus nepiešķir, taču šī pīle tik un tā tiek pabeigta un spēle palaiž nākamo.

## E. Spēles ekrāna makets

[Atvērt plānotā ekrāna maketu](images/ekrana-makets.svg)

![Plānotais spēles ekrāns: augšā redzami punkti un pīļu skaits, vidū lidojoša pīle un tēmēklis, bet apakšā — vadības norāde un spēles laukuma robeža.](images/ekrana-makets.svg)

Makets ir **mans plānotās spēles skices attēls**, nevis Duck Hunt ekrānuzņēmums. Laukuma augšā redzams rezultāts un atlikušo pīļu skaits, centrā — pīle un spēlētāja vadītais tēmēklis, apakšā — Space vadības norāde. Robežlīnija parāda spēles laukumu.

## F. Īss tehniskais plāns C++

Spēli plānoju izstrādāt **C++** valodā. Grafikas rīku izvēli precizēšu C++ stundās.

| Mainīgais | Iespējamais tips | Uzdevums |
|---|---|---|
| `score` | `int` | Glabā punktu skaitu; par trāpījumu pieskaita 100. |
| `ducksRemaining` | `int` | Uzskaita, cik no 10 pīlēm vēl jāatrisina. |
| `crosshairX`, `crosshairY` | `float` | Glabā tēmēkļa pozīciju spēles laukumā. |
| `gameState` | `enum` | Norāda, vai spēle gaida sākšanu, ir aktīva vai beigusies. |

**Šāviena darbības pseidokods:**

```text
ja gameState nav AKTĪVA, beidz darbību
ja tēmēklis atrodas pīles robežās, pieskaiti score 100 un palielini trāpījumus
citādi palielini netrāpījumus
samazini ducksRemaining par 1 un paslēp pašreizējo pīli
ja ducksRemaining ir 0, parādi uzvaru, ja trāpījumi ir vismaz 7; citādi parādi zaudējumu
```

Loģika vispirms pārbauda, vai mēģinājums vēl notiek, un tad salīdzina tēmēkļa pozīciju ar pīles robežām. Pēc katra šāviena tiek atjaunoti rezultāta un atlikušā mērķu skaita dati; kad pīļu vairs nav, spēle pārbauda, vai trāpījumu pietiek uzvarai.

## G. Minimālā spēlējamā versija un darba plāns

**MVP funkcijas:**

- Sākuma ekrāns un mēģinājuma sākšana ar Enter.
- Tēmēkļa vadība ar bulttaustiņiem, neļaujot tam iziet ārpus laukuma.
- Viena kustīga pīle vienlaikus un desmit pīļu mēģinājums.
- Šāviens ar Space, trāpījuma pārbaude un 100 punktu piešķiršana.
- Trāpījumu, punktu un atlikušo pīļu attēlošana.
- Spēles beigas pēc 10 pīlēm, uzvaras/zaudējuma paziņojums un atkārtošana ar R.

| Posms | Darbs | Konkrētais rezultāts |
|---|---|---|
| 1. Pamats | Izveidot logu/laukumu, sākuma stāvokli un tēmēkļa kustību. | Var sākt spēli, tēmēklis kustas un paliek laukuma robežās. |
| 2. Spēles cikls | Pievienot pīles kustību, šāvienu, trāpījuma pārbaudi un skaitītājus. | Var izspēlēt desmit pīļu mēģinājumu un redzēt punktus. |
| 3. Pabeigšana | Pievienot aizlidošanu, spēles beigu nosacījumu, iznākumu un atkārtošanu. | Mēģinājums pilnībā noslēdzas, uzvara/zaudējums ir redzams un R sāk spēli no jauna. |

**Iespējas vēlāk:**

- Pievienot vairākus pīļu ātrumus un grūtības līmeņus.
- Pievienot skaņas efektus un animētu trāpījuma efektu.

## H. Pārbaudes plāns

| Situācija vai sākuma stāvoklis | Spēlētāja darbība | Sagaidāmais rezultāts |
|---|---|---|
| Sākuma ekrāns; spēle vēl nav sākusies. | Nospiež Enter. | Sākas mēģinājums, rezultāts ir 0 un atlikušo pīļu skaits ir 10. |
| Pīle atrodas zem tēmēkļa. | Nospiež Space. | Pīle tiek noņemta, rezultāts pieaug tieši par 100, trāpījumu skaits pieaug par 1 un atlikušās pīles samazinās par 1. |
| Tēmēklis ir ārpus pīles robežām. | Nospiež Space. | Punkti nemainās, netrāpījums pieaug par 1 un tiek palaista nākamā pīle. |
| Spēlēti visi 10 mērķi un trāpīts tieši 6 reizes. | Sagaida beigu ekrānu un nospiež R. | Tiek parādīts zaudējums; pēc R sākas jauns mēģinājums ar 0 punktiem un 10 pīlēm. |

## I. Avoti

- Iedvesmas spēles apraksts: [Duck Hunt — Wikipedia](https://en.wikipedia.org/wiki/Duck_Hunt).
- Markdown atgādne: [README.md File — GeeksforGeeks](https://www.geeksforgeeks.org/git/what-is-readme-md-file/).
- Paša veidots plānotās spēles makets: [images/ekrana-makets.svg](images/ekrana-makets.svg).
