~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~Handledningsmanual till VIM~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~     Av: PETTER MÅNSSON    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~         2018-09-21        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Introduktion:
Verktyg som används i denna handledning är VIM(Vi Improved)
Handledningen kommer vara uppdelad i sektioner som besvarar frågor vilka förklarar
olika funktioner och hur de används.
VIM defaultläge är normalmode då man varken skriver text eller ett kommando.
I detta läge behövs inga prefix anges för att utföra kommandon.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Vad är text och kommandmode? Innefattar även hur de används

När textmode är aktiverat kan en användare mata in karaktärer i en fil för att spara dessa i ett filsystem.
I VIM startar man detta läge genom att trycka på 'i'. Finns fler sätt att starta textmode 'O' och 'o' skapar en ny
rad antingen ovanför eller under din markör och startar sedan textmode så att det går att infoga karaktärer.
'A' hoppar till slutet av en rad och startr textmode för infogning.

För att stänga av textmode och återgå till normalmode så använder du ESC.

I normalmode kommer du åt kommandomode genom att skriva ':'. Efter detta finns det en uppsjö av kommandon att använda.
Ett exmpel är det vanligaste för att stänga ner VIM ':q'

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hur startar man och avslutar VIM? Innefattar även spara och öppna fil.

VIM körs via en terminal och finns det installerat på din maskin så är det bara att ange kommando vim.
Vill du öppna en specifik fil så görs detta med kommando vim <FILNAMN>.

Väl inne i VIM så avslutar man genom att ange kommando ':q' i normalmode.
För att avsluta och spara ändringar anger man ':wq'

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hur sker navigering i text?

Du kan uppnå navigering i text på olika sätta bereonde på vilke mode du befinner dig i.
Är du i normal mode sker simpel navigering med hjkl. 
h: flyttar markören ett steg åt vänster.
j: flyttar markören ett steg neråt.
k: flyttar markören ett steg uppåt.
l: flyttar markören ett steg åt höger.

I text mode kan navigering i text ske med piltangterna.

Utöver dessa simpla navigeringar kan man utföra mer komplexa kommandon för mer precis navigering.
Dessa kommandon fungerar bara i normalmode.

w: flyttar markören till början av nästa ord.
e: flyttar markören till slutet av nästa ord.
0: flyttar markören till början av rad.
$: flyttar markören till slutet av rad.

Utöver har VIM möjligheten att kombinera alla sina navigationskommandon
med en siffra för att ange hur långt markören skall röra sig.
Ett exempel är att flytta markören 3 ord frammåt: '3w'

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hur kan manipulation av text i VIM ske?

Ett bra sätt att markera text i VIM är att använda kommandot 'v' vilket sätter en i Visual mode. I visual mode kan 
text markeras för att lättare specifiera ett omfång.

Cut, copy och paste är 3 användbara funktioner i alla text editors och textbaserade verktyg generellt.
Cut uförs genom att ange kommando 'd'. d står för delete men fungerar även som cut.
Copy utförs genom att ange kommando 'y'. y står för yank och kopierar den text man valt.
Paste utförs genom att ange kommando 'p'. p står för paste och klistrar in den 
text som finns i buffer till den plats där markören är placerad.

För att söka efter ett ord i text använder du '/' följt av det ord du vill söka efter. 
Exempel: '/hej', denna sökning går att upprepa för att
hitta fler förekomster genom att trycka på 'n'.
Du kan även ändra inställningar för att underlätta din sökning. 
Med kommandot ':set hls' så kommer var förekomst av matchande ord att markeras.

För att ersätta ett ord i text använder du kommandot ':s' i kommandmode. 
Det kommandot följs sedan av ordet att ersätta följt av det nya ordet.
Exempel ':s/hje/hej' hje ersätts med hej. Detta ändrar bara den första förekomsten. 
Det finns ytterligare tillägg till kommandot för ökad kontroll
över vad som ändras.
Exempel: ':s/hje/hej/g' ändrar alla förekomster i raden och ':s/hje/hej/gc' ändrar alla förekomster i filen.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Denna sektion innehåller extra fakta angående olika textkodningsformat.
Var karaktär som används i text på en dator måste representeras av ett numeriskt värde. 
ASCII är ett kodningsformat på 7 bitar som ger 128 olika
möjligheter till att spara karaktärer. 
Detta fungerar alldeles utmärkt för att spara det engelska alfabetet a-z, A-Z, 0-9 och några ytterliggare
karaktärer som hjälper till vid identifiering av ny rad t.ex.
Med denna uppsättning uppstår det väldigt snabbt problem när språk som t.ex svenska med sina å,ä,ö inte 
reprensenteras av ASCII. 
Då har vi UTF-8 till räddning. 
UTF-8 utökar antalet bitar dedikerade till att spara tecken till 8bitar och med lite smart binär matte så ökar kombinationer av
bitar genom att man kan spara information i byte block för att få en ännu större kombination av tecken.
ISO 8859-1 är i motsatsen en standard som specifierar tecken från det Latinska alfabetet och
stödjer då alla språk som bygger pǻ det.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~