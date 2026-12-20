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

Man väljer också en eller flera sorters **uppgifter**:
- **Läs klockan:** en analog klocka visas, ibland i stället ett uttryck som "fem i halv fyra". Man skriver tiden med siffror (`hh:mm`) på knappsatsen. Både `03:25` och `15:25` räknas som rätt.
- **Ställ klockan:** ett uttryck eller en digital tid visas, och man ställer visarna. När man drar i minutvisaren följer timvisaren med, som på en riktig klocka, och om man drar i timvisaren flyttas den hela timmar. Minutvisaren snäpper till 5 minuter, eller till 1 minut på nivån 1 min. Det finns också +/−-knappar för timme och minut.
- **24-timmars:** en klocka med en dagsdel ("På eftermiddagen", "På kvällen") eller ett uttryck som "kvart över tre på eftermiddagen" visas. Man skriver tiden med 24 timmar, i det här fallet `15:15`. Tiderna ligger mellan 12:00 och 23:59.

Svenska uttryck: hel, fem över, tio över, kvart över, tjugo över, fem i halv, halv, fem över halv, tjugo i, kvart i, tio i och fem i. Enstaka minuter uttrycks som "sju minuter över tre", "sju minuter i halv fyra", "åtta minuter över halv fyra" och "sexton minuter i fyra".

## Lägen
- **Lugn övning:** ingen tidtagning. Svarar man fel får man försöka igen. Efter två fel visas svaret, och man skriver in det eller ställer visarna efter de gula visarna. En uppgift man svarat fel på kommer tillbaka efter ett par andra frågor, och tider man nyligen haft svårt med får ett extra kort i nästa varv.
- **Tidsutmaning:** slumpade uppgifter på tid. Antal uppgifter (5–100) och tid (0:30–10:00) ställs in på startsidan. Omgången tar slut när alla uppgifter är klara eller när tiden är ute. Alla valda sorters uppgifter blandas. Rekord sparas per inställning, alltså per kombination av nivåer, uppgifter, antal och tid. Efteråt ser man vilka uppgifter som blev fel och vad man svarade.
- **Mina svåraste:** ett pass med 20 uppgifter på det man har svårast för, oavsett vilka nivåer som är valda. Läget låses upp när appen har sett minst 8 olika uppgifter och 10 tidtagna svar. Innan dess visas läget som låst, med en förloppsindikator och hur många svar som är kvar.

### Vad som räknas som en "uppgift"
Timmen är sällan det svåra, det är minutläget. Statistiken sparas därför per sort och minutläge, till exempel "Läs · kvart i" eller "Ställ · fem i halv". Enstaka minuter samlas per femminutersintervall, till exempel "Läs · :21–:24". För 24-timmars sparas statistiken per timme, till exempel "24 h · 15:xx". Varje fråga är en konkret tid som skapas från en sådan uppgift med en slumpad timme.

### Hur "svårast" räknas ut
Appen mäter svarstiden för varje uppgift som besvaras rätt på första försöket, i alla lägen. När man skriver `hh:mm` dras 0,35 s av för varje siffra efter den första, eftersom själva skrivandet tar tid. Att ställa visarna tar längre tid än att skriva, så svarstiden jämförs bara med andra svar av samma sort.

Varje uppgift får en poäng som bygger på två saker:
- **Fel:** andelen fel bland de 6 senaste svaren, utjämnad så att ett enda fel inte väger som 100 %.
- **Långsamhet:** uppgiftens mediantid (de 5 senaste) jämfört med barnets egen vanliga svarstid för den sortens uppgift. Den vanliga tiden är medianen över alla svar av den sorten, och medianen över alla svar så länge det finns färre än 6 av sorten. Bara uppgifter som tar tydligt längre tid än vanligt räknas, från 1,2 gånger den vanliga tiden.

Uteliggare filtreras bort på tre sätt:
- Svar räknas inte om appen var i bakgrunden under frågan eller om det tog över 60 s.
- Svar som tar mer än 4 gånger den vanliga tiden (minst 8 s) ignoreras, eftersom man då troligen gjorde något annat.
- Medianer används i stället för medelvärden, så att enstaka långsamma svar inte slår igenom.

Passet består av upp till 10 tydligt svåra uppgifter. Finns det färre än 5 fylls det på med de näst svåraste. De allra svåraste får extra kort i leken. Under "Resultat" finns en tabell över de svåraste uppgifterna med antal fel och svarstid.

### Hur uppgifterna slumpas
Uppgifterna delas ut som en blandad kortlek: varje uppgift kommer en gång per varv innan någon upprepas. Samma uppgift kommer aldrig inom de senaste fyra frågorna (i små kortlekar inom de senaste två). Om det går undviks två frågor i rad med samma minutläge, och samma timme kommer inte två gånger i rad.

Under "Resultat" finns en färgkodad översikt per sort och minutläge, motsvarande 10×10-tabellen i gångerappen. Där finns också tabellen "Svårast just nu" och en lista med de senaste tidsutmaningarna.

## Sparad data och uppdateringar
Resultat och statistik sparas i webbläsarens `localStorage` under nyckeln `klockan.v1` och ska överleva alla uppdateringar:
- **Nyckeln byts aldrig.** Ändras dataformatet höjs `SCHEMA` i `index.html`, och ett migreringssteg läggs till i `migrate()`. Gamla data konverteras, de kastas aldrig.
- **Varje fält kontrolleras för sig.** Ett trasigt fält återställs utan att resten påverkas. Data som inte går att läsa alls sparas undan i `klockan.backup.unreadable` i stället för att skrivas över.
- **Okända fält behålls.** En äldre cachad version av appen raderar alltså inte data som en nyare version har sparat.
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
