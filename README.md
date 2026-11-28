# Příšerné hry

Hry s příšerami, které vymýšlí malý autor. Začíná se na rozcestníku `index.html`,
odkud se otevírají jednotlivé hry; každá hra má nahoře odkaz **← Všechny hry**.

Spuštění: otevři soubor `index.html` v prohlížeči.

## Příšerné počty (`priserne-pocty.html`)

Huňáč a Chrupák přetahují lano nad bažinou se zeleným slizem. Kdo dřív spočítá
příklad, přitáhne lano k sobě. Kdo stáhne soupeře do bažiny, vyhraje: soupeř spadne
do slizu, vyletí z něj duch a vykoukne krokodýl.

- Po **START** se ukáže příklad a hra ho přečte nahlas česky („Kolik je 3 plus 4?“).
- Oba hráči vidí stejné **čtyři výsledky** seřazené od nejmenšího. Výsledek se
  nevypisuje, jen vybírá, takže není potřeba numerická klávesnice:
  Huňáč vybírá klávesami **A S D F**, Chrupák klávesami **H J K L**,
  na mobilu se ťuká na čísla.
- Kdo první vybere správně, přitáhne lano o krok k sobě a hra řekne celý příklad
  i s výsledkem („3 plus 4 je 7“). Na vítězství je potřeba být o 5 kroků napřed.
- Špatná odpověď se přeškrtne a hráč musí 1,5 sekundy počkat, takže hádání
  se nevyplácí.
- **Příklady:** jen plus do 10, plus a mínus do 10, nebo plus a mínus do 20.
- **Proti počítači** hraje Chrupáka počítač (slabý, střední, silný). Začne počítat
  až po přečtení příkladu a občas se splete.
- Když ťukneš na příšeru před startem, změní barvu.

## Souboj o strom (`souboj-o-strom.html`)

Dvě příšery, Huňáč a Chrupák, třesou jedním stromem. Silnější vyhraje, slabší umře.

- Po **START** a odpočítávání 3, 2, 1 ťuká každý hráč co nejrychleji na svoje
  tlačítko **TŘES!** (na počítači klávesy **A** a **L**).
- Každá příšera má pomocníka, který visí na větvi: Huňáček (klávesa **S**)
  a Chrupáček (klávesa **K**), na mobilu tlačítko **POMOC!**. Když se na něj ťuká,
  rozhoupe se, třese korunou stromu a taky přidává sílu.
- Strom se kývá, padá z něj listí a jablka, a když jablko spadne příšeře
  na hlavu, řekne „Au!“.
- U každého hráče je vidět číslo **„+2 za ťuknutí“**: tolik síly přidá jedno
  ťuknutí na TŘES! nebo POMOC!. Na začátku kola je to 2 a zvětšuje se jen
  bonusy (nejvíc na 9). Obě tlačítka se smí mačkat i najednou.
- Občas se hra zastaví a vyskočí **BONUS**: oba hráči ve stejnou chvíli dostanou
  zlatou hvězdu s písmenkem z celé abecedy A–Z (každý jiné). Písmenka se ukážou
  až chvilku po zastavení, ať je nikdo netrefí omylem, když ještě ťuká.
  Hra čeká, dokud jeden z nich svoje písmenko nezmáčkne; kdo je první, tomu
  číslo za ťuknutí stoupne o 1 a hraje se dál. Kdo zmáčkne soupeřovo písmenko,
  dá bonus jemu. Na mobilu se ťuká na svoji hvězdu. Když už má někdo skoro
  plnou sílu (90), bonus nepřijde.
- Hra písmenka říká nahlas česky („Huňáč: dé. Chrupák: há.“) a pochválí
  nalezené („Huňáč našel dé.“). Na počítači se dá písmenko zopakovat kliknutím
  na hvězdu. Mluví jen se zapnutým zvukem a hlasem, který má prohlížeč
  (česky umí Windows, Mac, Android i iPhone).
- Pod hrou má každý hráč celou abecedu; písmenka, která už našel, svítí,
  a vedle je počet (třeba 7/26). Dokud nenajde všechna, dostává jen ta, která
  mu ještě chybí. Když má celou abecedu, hra ho pochválí a začne znovu.
  Abeceda se pamatuje i mezi koly.
- Kdo první naplní sílu, je silnější a vyhraje: dostane korunu a skáče radostí.
  Slabší padne na záda, vyletí z něj duch a zůstane po něm hrob.
  Pomocník vítěze se radostně houpe, pomocník poraženého spadne ze stromu a uteče.
- **Proti počítači** hraje Chrupáka i Chrupáčka počítač; jeho sílu jde přepnout
  na slabý, střední nebo silný. Svoje bonusové písmenko začne hledat, až hra
  dořekne písmenka; silnější počítač ho najde rychleji. Když hráč proti počítači
  zmáčkne špatné písmenko, musí 1 sekundu počkat a hra mu poradí
  („To je ef. Hledej dé.“).
- Když ťukneš na příšeru před startem, změní barvu.

## Bitva mozků (`bitva-mozku.html`)

Mozková kůra bojuje proti plazímu mozku. Každému z nich pomáhá malý dopamín,
jeden hodný a jeden zlý.

- **BOOST** vedle každého mozku mu přidá 10 životů.
- **FIGHT!** uprostřed spustí souboj. Vyhraje ten, kdo má víc životů,
  a ten, kdo prohraje, se vypaří. Při stejném počtu životů je remíza
  a vypaří se oba. Tlačítkem **ZNOVU** se hraje další kolo.
- Když ťukneš na bojovníka, mozková kůra se promění na plazí mozek a naopak
  (i se svými životy) a dopamíni se taky promění: hodný se stane zlým a zlý hodným.
