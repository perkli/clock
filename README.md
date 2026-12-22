# Klockan

En liten app för att öva på att läsa klockan, gjord för iPad och iPhone.
Allt ligger i `index.html`, utan beroenden och utan byggsteg. Appen är byggd på samma sätt som gångerappen.

## Nivåer och uppgifter
På startsidan väljer man en eller flera **nivåer**:
- **Hel:** 3:00
- **Halv:** 3:30
- **Kvart:** 3:15 och 3:45
- **5 min:** 3:05, 3:10, 3:20 och så vidare
- **1 min:** enstaka minuter, till exempel 3:07 och 3:52

Man väljer också hur man vill **svara**, med ett eller flera av tre sätt:
- **Digital klocka:** en analog klocka eller ett uttryck som "fem i halv fyra" visas, och man skriver tiden med siffror (`hh:mm`) på knappsatsen.
- **Analog klocka:** ett uttryck eller en digital tid visas, och man ställer visarna. När man drar i minutvisaren följer timvisaren med, som på en riktig klocka, och om man drar i timvisaren flyttas den hela timmar. Minutvisaren snäpper till 5 minuter, eller till 1 minut på nivån 1 min. Det finns också +/−-knappar för timme och minut.
- **Uttryck:** en analog klocka eller en digital tid visas, och man pusslar ihop hur man säger tiden. Det finns knappar för orden *fem, tio, kvart, tjugo, halv, minuter, över, i* och *klockan*, och siffror för timmar och antal minuter. "Kvart över tre" byggs alltså med knapparna *kvart*, *över* och *3*, och "sju minuter i halv fyra" med *7*, *minuter*, *i*, *halv* och *4*. Två siffror i rad blir ett tal (*1*, *6* blir 16). "Fem" och "5" räknas som samma sak, och "minuter" och "klockan" får tas med eller utelämnas. Säger man rätt tid på ett ovanligt sätt, till exempel "25 över 3" i stället för "fem i halv fyra", säger appen att tiden stämmer men att man brukar säga det på ett annat sätt.

Man väljer också hur **frågan visas**, med samma tre former: **analog klocka**, **digital klocka** och **uttryck**. Frågan visas aldrig på samma sätt som man svarar. Den som svarar med digital klocka får frågor som analog klocka eller uttryck, den som ställer visarna får digital tid eller uttryck, och den som svarar med uttryck får analog eller digital klocka. Om en vald svarsform inte har någon tillåten frågeform, till exempel svar med uttryck när frågan bara får visas som uttryck, förklarar startsidan varför och startknapparna är avstängda. Valen på startsidan (nivåer, svarssätt och frågeform) ligger i rutan "Fri övning" och gäller bara lugn övning och tidsutmaning. Klättra och Mina svåraste väljer själva vad som ska övas, och visar frågan i alla former utom svarets egen.

**Svarar man med digital klocka har varje fråga en dagsdel**, så att bara ett klockslag är rätt: på natten (00–05), på morgonen (06–09), på förmiddagen (10–11), mitt på dagen (12), på eftermiddagen (13–17) eller på kvällen (18–23). "Kvart i fem på eftermiddagen" ska alltså skrivas `16:45`, och `04:45` räknas som fel. Svarar man `04:45` har man läst klockan rätt men inte räknat om till 24 timmar, och då säger appen "Nästan! Tänk på att det är på eftermiddagen."

**Svarar man med analog klocka eller med uttryck** spelar dagsdelen ingen roll, eftersom urtavlan bara har 12 timmar. Uttrycken visas därför utan dagsdel, till exempel "Tjugo i sju". Digitala tider visas däremot med 24 timmar, till exempel `16:45`, och då måste man själv räkna ut att det är kvart i fem. Ställer eller säger man rätt minuter men en helt annan timme säger appen "Nästan! 16 betyder klockan fyra på eftermiddagen."

Svenska uttryck: hel, fem över, tio över, kvart över, tjugo över, fem i halv, halv, fem över halv, tjugo i, kvart i, tio i och fem i. Enstaka minuter uttrycks som "sju minuter över tre", "sju minuter i halv fyra", "åtta minuter över halv fyra" och "sexton minuter i fyra".

## Lägen
- **Klättra:** övning nivå för nivå, med en egen stege för varje svarssätt (digital klocka, analog klocka och uttryck). Se "Nivåer" nedan.
- **Lugn övning:** ingen tidtagning. Svarar man fel får man försöka igen. Efter två fel visas svaret, och man skriver in det eller ställer visarna efter de gula visarna. En uppgift man svarat fel på kommer tillbaka efter ett par andra frågor, och tider man nyligen haft svårt med får ett extra kort i nästa varv.
- **Tidsutmaning:** slumpade uppgifter på tid. Antal uppgifter (5–100) och tid (0:30–10:00) ställs in på startsidan. Omgången tar slut när alla uppgifter är klara eller när tiden är ute. Alla valda sorters uppgifter blandas. Rekord sparas per inställning, alltså per kombination av nivåer, uppgifter, antal och tid. Efteråt ser man vilka uppgifter som blev fel och vad man svarade.
- **Mina svåraste:** ett pass med 20 uppgifter på det man har svårast för, oavsett vilka nivåer som är valda. Läget låses upp när appen har sett minst 8 olika uppgifter och 10 tidtagna svar. Innan dess visas läget som låst, med en förloppsindikator och hur många svar som är kvar.

### Belöningar
**Figurer.** Varje stege har en egen figur: **roboten** för digital klocka, **ugglan** för analog klocka (ögonen är små klockor) och **papegojan** för uttryck (den pratar, och säger svårare tider ju högre den kommer). Figuren växer på nivå 4, 8, 11 och 13. Den krymper aldrig, inte ens om barnet går ner en nivå.

**Kugghjul** är appens valuta. Man får 1 kugghjul för varje rätt svar på första försöket, i alla lägen, och 25 för varje märke. Kugghjulen syns överst på startsidan.

**Memory, en gissning per ny nivå.** Varje gång man når en ny nivå för första gången får man en gissning i memory, det vill säga att vända två kort. Memoryt har 16 kort (8 par), och brädet ligger kvar mellan nivåerna. Hittade par ligger kvar uppvända, och övriga kort vänds tillbaka på samma plats, så den som kommer ihåg var korten låg vinner fortare. Bakom varje par finns en effekt, och hittar man paret får man effekten. Det finns ingen markering för kort man redan har vänt, och inget tröstpris vid en miss. Når man flera nivåer i samma pass får man lika många gissningar, och gissningar man inte har använt sparas och kan användas från startsidan.

När alla 8 par är hittade läggs ett nytt bräde ut med 8 nya effekter. Efter det andra brädet innehåller paren kugghjul (5–50). Enligt en simulering tar det ungefär 15–30 nya nivåer att hitta alla par på ett bräde, beroende på hur bra man minns. Det finns 39 nivåer sammanlagt (13 per stege).

**Effekter**
- *Bräde 1:* Snurr (klockan snurrar vid rätt svar), Pling (ljud vid rätt svar), Konfettikanon (vid fem rätt i rad), Fanfar och Stjärnregn (vid ny nivå), Hoppande figur (figuren hoppar på resultatsidan när man klättrar), Fyrverkeri och Guldring (när allt är rätt).
- *Bräde 2:* Regnbågsvisare och Glittersiffror (vid rätt svar), Studs (svaret studsar vid rätt svar), Gökur (ko-ko vid rätt svar på en hel timme), Hjärtregn (vid tio rätt i rad), Ballonger (vid ny nivå), Trumvirvel (när resultatet visas) och Applåder (när allt är rätt).

Ljuden skapas i appen med Web Audio, så det behövs inga ljudfiler. Effekterna finns i butiken, där man kan prova dem och slå av och på var och en. De går inte att köpa.

**Klockbutiken** öppnas med kugghjulsknappen. Där köper man nya urtavlor (solen, djungel, fotbollsplan, neon, rymden, romerska siffror och bara streck) och visare (pilar, svärd och guld). Romerska siffror och bara streck gör klockan svårare att läsa. Det man väljer används på alla klockor i övningarna.

**Presenter.** På nivå 3, 6 och 10 i varje stege får man en present med en sak från butiken. Innehållet är bestämt i förväg, så det är inget slumpspel. Har man redan köpt saken får man 50 kugghjul i stället. Startsidan visar nästa belöning på varje stege, till exempel "Present på nivå 6" eller "Ugglan växer på nivå 8".

**Märken.** 14 märken, till exempel Första steget, Kvartsmästare, Tio i rad, Felfri, Blixten, Nattuggla, Comeback och Trilling. Under Resultat syns alla märken, även de man inte har fått än, med vad som krävs för dem.

Efter ett pass visas det man har tjänat på resultatsidan, och nya figursteg, memory, presenter och märken visas ett i taget.

### Nivåer
Varje svarssätt har en egen stege med 13 nivåer. De följer ungefär hur man lär sig klockan:

| Nivå | Nytt på nivån |
|---|---|
| 1 | Hel |
| 2 | Halv |
| 3 | Kvart över |
| 4 | Kvart i |
| 5 | Fem och tio över |
| 6 | Tjugo över, tjugo i |
| 7 | Tio i, fem i |
| 8 | Fem i halv, fem över halv |
| 9 | Minuter 1–19 |
| 10 | Minuter 21–39 |
| 11 | Minuter 41–59 |
| 12 | Eftermiddag, 13–17 |
| 13 | Kväll, 18–23 |

**Att klara en nivå.** Varje nivå består av ett par tider, till exempel "tjugo över" och "tjugo i" på nivå 6. En tid **sitter** när de tre senaste svaren på den (rätt på första försöket) var rätt. När alla tider på nivån sitter går man upp. Alla svar räknas, i alla lägen, men bara på stegen för det svarssätt man använde. Startsidan visar för varje tid på nivån tre prickar med de senaste svaren, så att barnet ser hur nära nästa nivå det är, och vilken nivå som kommer härnäst.

**Att gå ner.** En tid har **fallit** när två av de tre senaste svaren var fel. Har mer än hälften av tiderna på nivån under fallit efter ett pass, och man inte har klarat någon ny nivå, går man ner ett steg och övar på den nivån igen. Det krävs alltså mer för att falla (två fel av tre) än för att ett enstaka misstag ska märkas, så man åker inte upp och ner hela tiden.

**Ett pass i Klättra** har 10 frågor utan tidtagning, som i lugn övning. Sju frågor handlar om nivån man står på, där varje tid kommer minst en gång. Tre frågor är repetition från tidigare nivåer, där tider som har fallit eller är osäkra kommer oftare. Före 24-timmarsnivåerna används bara tider fram till 12:59, så att 24-timmarstiden inte stör. På 24-timmarsnivåerna är de nya "tiderna" timmarna 13–23. Med analog klocka och uttryck visas de som digital tid, till exempel `16:45`, som man ska räkna om. När alla nivåer är klara repeterar passen hela stegen.

**När man börjar** placeras varje stege utifrån den statistik appen redan har, så ett barn som har övat mycket börjar inte från början.

### Vad som räknas som en "uppgift"
Statistik sparas på två sätt:
- **Per minutläge och svarssätt**, till exempel "Digital · kvart i", "Analog · fem i halv" eller "Uttryck · tjugo i". Enstaka minuter samlas per femminutersintervall, till exempel "Digital · :21–:24". Kortleken består av de här uppgifterna, och varje fråga är en konkret tid med en slumpad timme på dygnet.
- **Per timme på dygnet** ("Timme 16"). Här mäts om man räknar om rätt mellan 12 och 24 timmar: när man skriver en digital tid, och när man ställer en analog klocka eller säger ett uttryck utifrån en digital tid efter 12:59.

Ett digitalt svar delas upp. Har man läst klockan rätt (rätt minuter, och rätt timme på en 12-timmarsklocka) räknas minutläget som rätt, och då räknas timmen som rätt eller fel beroende på om 24-timmarstiden stämmer. Har man läst klockan fel räknas minutläget som fel, och timmen räknas inte alls. Ett avläsningsfel som `15:45` för kvart i fem syns alltså på "kvart i", medan `04:45` för 16:45 syns på "Timme 16". För analoga svar gäller samma sak: rätt minuter men en timme fel (kvart i sex i stället för kvart i fem) är ett avläsningsfel och sparas på minutläget, medan rätt minuter och en ännu större skillnad i timme (kvart i sju för `16:45`) är ett 24-timmarsfel och sparas på timmen. Uttryck räknas på samma sätt. Ingen svarstid sparas på timmen för analoga svar och uttryck, eftersom det tar längre tid att ställa visarna eller bygga ett uttryck än att skriva en tid.

### Hur "svårast" räknas ut
Appen mäter svarstiden för varje uppgift som besvaras rätt på första försöket, i alla lägen. När man skriver `hh:mm` dras 0,35 s av för varje siffra efter den första, och när man bygger ett uttryck för varje knapptryck efter det första, eftersom själva skrivandet tar tid. Att ställa visarna tar längre tid än att skriva, så svarstiden jämförs bara med andra svar av samma sort (digital klocka, analog klocka, uttryck eller timme).

Varje uppgift får en poäng som bygger på två saker:
- **Fel:** andelen fel bland de 6 senaste svaren, utjämnad så att ett enda fel inte väger som 100 %.
- **Långsamhet:** uppgiftens mediantid (de 5 senaste) jämfört med barnets egen vanliga svarstid för den sortens uppgift. Den vanliga tiden är medianen över alla svar av den sorten, och medianen över alla svar så länge det finns färre än 6 av sorten. Bara uppgifter som tar tydligt längre tid än vanligt räknas, från 1,2 gånger den vanliga tiden.

Uteliggare filtreras bort på tre sätt:
- Svar räknas inte om appen var i bakgrunden under frågan eller om det tog över 60 s.
- Svar som tar mer än 4 gånger den vanliga tiden (minst 8 s) ignoreras, eftersom man då troligen gjorde något annat.
- Medianer används i stället för medelvärden, så att enstaka långsamma svar inte slår igenom.

Passet består av upp till 10 tydligt svåra uppgifter. En svår timme ger digitala frågor på just den timmen. Finns det färre än 5 fylls det på med de näst svåraste. De allra svåraste får extra kort i leken. Under "Resultat" finns en tabell över de svåraste uppgifterna med antal fel och svarstid.

### Hur uppgifterna slumpas
Uppgifterna delas ut som en blandad kortlek: varje uppgift kommer en gång per varv innan någon upprepas. Är flera svarssätt valda får de lika många frågor, även i ett kort pass: skillnaden är aldrig mer än en fråga, och efter ett jämnt antal frågor är det exakt lika många. Ordningen är ändå slumpad, så det blir inte strikt varannan. Samma uppgift kommer aldrig inom de senaste fyra frågorna (i små kortlekar inom de senaste två). Om det går undviks två frågor i rad med samma minutläge, och samma timme (på urtavlan) kommer inte två gånger i rad.

Under "Resultat" finns en färgkodad översikt per svarssätt och minutläge, plus dygnets 24 timmar. Den motsvarar 10×10-tabellen i gångerappen. Där finns också tabellen "Svårast just nu" och en lista med de senaste tidsutmaningarna.

## Sparad data och uppdateringar
Resultat och statistik sparas i webbläsarens `localStorage` under nyckeln `klockan.v1` och ska överleva alla uppdateringar:
- **Nyckeln byts aldrig.** Dataformatet är nu version 4. Version 3 lade till nivåerna (`climb`), och befintlig statistik används för att placera barnet på rätt nivå. Version 4 lade till belöningarna (`coins`, `owned`, `equip`, `badges`, `totals`, `effects`, `memory` (brädet), `memoryPending` (gissningar kvar) och högsta nådda nivå per stege). Den som uppgraderar får presenterna för de nivåer som redan är nådda, men inga firanden eller gissningar för dem. I version 1 fanns en separat uppgiftstyp, "24-timmars". Den ingår nu i "Digital klocka", och den som hade valt den får "Digital klocka" vald i stället. Statistik och rekord finns kvar.
   Ändras dataformatet höjs `SCHEMA` i `index.html`, och ett migreringssteg läggs till i `migrate()`. Gamla data konverteras, de kastas aldrig.
- **Varje fält kontrolleras för sig.** Ett trasigt fält återställs utan att resten påverkas. Data som inte går att läsa alls sparas undan i `klockan.backup.unreadable` i stället för att skrivas över.
- **Okända fält behålls**, även statistik för okända sorters uppgifter. En äldre cachad version av appen raderar alltså inte data som en nyare version har sparat.
- **Säkerhetskopia:** före en uppgradering av dataformatet sparas en kopia av tidigare data i `klockan.backup`.
- **Skydd mot rensning:** appen ber webbläsaren att inte rensa lagringen (`navigator.storage.persist()`).

Statistiken försvinner bara om appen tas bort från hemskärmen, om webbplatsdata rensas i Safari, eller om appen öppnas från en annan adress.

## Publicera med GitHub Pages
Det här går inte i GitHub-appen, utan måste göras i en webbläsare, till exempel Safari.
1. Gå till *Settings → Pages* i repot.
2. Välj *Deploy from a branch*, branch `main` och mappen `/ (root)`, och tryck på *Save*.
3. Efter någon minut ligger appen på `https://perkli.github.io/clock/`.

## Installera på iPad eller iPhone
1. Öppna adressen i **Safari**.
2. Tryck på dela-knappen och välj **Lägg till på hemskärmen**.
3. Appen startar nu i helskärm från hemskärmen och fungerar även utan nät.

Obs: statistiken sparas separat för hemskärmsappen och för Safari, så använd alltid hemskärmsikonen.

## Uppdatera
När något ändras i filerna: höj versionen i `CACHE` i `sw.js`, så hämtar enheten den nya versionen nästa gång appen öppnas med nät.
