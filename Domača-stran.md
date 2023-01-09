# Informatizacija procesa oddaje vloge za pogodbeno opravljanje službe v civilni zaščiti

## OPIS PROJEKTA

### Cilji in vpliv
Z izvedbo projekta želimo doseči cilj popolne informatizacije procesa kar pomeni, da bo lahko končni 
uporabnik izpeljal proces od začetka do konca popolnoma preko spleta. Z izvedbo projekta bomo 
poskrbeli da bo možno storitev opraviti preko spleta kadarkoli in ne samo v času uradnih ur. S tem 
bomo poskrbeli predvsem za hitrejšo izvedbo procesa ter posledično boljšo razpoložljivost ter samo 
dostopnost storitve končnim uporabnikom.
Izvedba projekta bo pa imela tudi pozitivne učinke na naročnika projekta saj bo le ta s tem pridobil 
veliko in sicer popolno informatizacijo procesa kar bo imelo pozitivne učinke tako na sam čas 
izvedbe, manjšo obremenitev zaposlenih saj bo večino procesa avtomatiziranega in s tem 
posledično ne bo prevelike zahtevnosti prisotnosti zaposlenega pri samem procesu oziroma bo le ta 
minimalna. Naročnik bo pa z izvedbo projekta tudi predvsem znižal svoje stroške, ki nastajajo 
trenutno pri izvedbi procesa.

### Ciljne skupine uporabnikov storitve
Ciljna skupina uporabnikov, ki bi jih ta storitev utegnila zanimati so predvsem državljani oziroma 
osebe katere bi se želele pogodbeno vključiti v opravljanje službe za civilno zaščito. Ker je storitev 
namenjena dokaj širokemu spektru uporabnikov je predvidena izvedba promocijske kompanije s 
katero se bo potencialnim uporabnikom predstavil sistem civilne zaščite ter kako se lahko preko 
nove storitev vključijo v pogodbeno opravljanje službe civilne zaščite. Ker gre za storitev, ki bo 
delovala v okviru eUprave ni predvideno nobeno posebno izobraževanje s katerim bi uporabnikom 
predstavljali uporabo portala eUprava saj je za to zadolžen sam portal eUprava oziroma Ministrstvo 
za javno upravo katero je zadolženo za portal. Sam portal eUprava že vsebuje zakonsko predpisane 
elemente, ki so potrebni za to da je storitev na voljo tudi osebam s posebnimi potrebami oziroma starejšim uporabnikom. Zato je predvidena samo podrobnejšo izobraževanje oziroma prikaz kako 
izpolniti obrazce za pogodbeno opravljanje civilne zaščite.

### Predstavitev rešitve 
V osnovi ideje je predvideno, da bo ob koncu projekta storitev popolnoma informatizirana kar 
pomeni, da naj ne bi bilo nikakršnih korakov pri katerih bi moral uporabnik storitve kakorkoli fizično 
prisostvovati. Spodaj so navedeni glavni akterji kateri bodo sodelovali pri samem procesu. Z use case 
diagramom je predstavljeno kateri uporabnik bo izvajal posamezno funkcionalnost. Glede na 
zahteve naročnika lahko pri končni storitvi pride do manjših sprememb kar pa je predvsem odvisno 
glede na to kako se bo ta storitev oddaje vloge za pogodbeno opravljanje službe civilne zaščite 
integrirala v sam portal eUprava.
Seznam akterjev:
*  Uporabnik
*  Upravna enota
*  Ministrstvo za obrambo

Funkcionalnosti izdelka:
*  Prijava z digitalnim potrdilom
*  Elektronska izpolnitev obrazca za pogodbeno opravljanje službe civilne zaščite
*  Izvoz obrazca v obliki primerni za tiskanje
*  Elektronsko podpisovanje dokumenta oziroma obrazca
*  Pregled obrazca s strani uradne osebe
*  Zavrnitev obrazca
*  Zahteva po dopolnitvi obrazca
*  Odobritev obrazca
*  Pošiljanje potrdila o odobreni oziroma zavrnjeni vlogi
*  Ogled starih izpolnjenih vlog

![image](https://user-images.githubusercontent.com/17954677/211371897-63ba92fd-66a7-4624-9160-31293c8ae4d9.png)
![image](https://user-images.githubusercontent.com/17954677/211371927-2b637ee8-d685-4288-a4d2-5cc79dad4493.png)

BPMN diagram prikazuje potek oddaje vloge za pogodbeno opravljanje službe v civilni zaščiti. Oseba
najprej izpolni vlogo na portalu še prej pa se prijavi v portal. Ko je vloga izpolnjena se izvede 
elektronski podpis. V naslednjem koraku vlog pregleda uradna oseba in sicer če je vloga nepravilno 
izpolnjena se izbere razlog za nepravilno izpolnjeno vlogo ter se o tem obvesti državljana. V primeru 
pa, da je bila vloga pravilno izpolnjena se v naslednjem koraku preverja starost, če državljan dosega 
minimalno starost oziroma ne presega maksimalne starosti, če oseba ne ne izpolnjuje pogoja se 
postopek avtomatsko zaključi. V primeru, da oseba izpolnjuje starostni pogoj nato sledi preverjanje
državljanstva v primeru, da preverjanja državljanstva ne uspe se postopek avtomatsko zaključi, če pa 
je preverjanje uspelo se vloga posreduje ministrstvu za obrambo. Ministrstvo za obrambo prejme 
vlogo nakar začne odločanje, če vlogo odobrijo se podatki zabeležijo v evidenco v primeru, da pa je 
vloga zavrnjena se poda razlog ter se odločba pošlje osebi. V primer da je bila vloga odobren pa se 
prav tako pošlje odločba osebi.


