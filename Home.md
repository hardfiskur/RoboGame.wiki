## Inngangur
Hér er haldið utan um öll gögn sem tengjast þróun leiksins

## Í hvað fór tíminn?
Þar sem ég valdi mér að hafa level leiks hringlótt þá þurfti að aðlaga þyngdarafl þannig að player gæti labbað í heilann hring utan um levelið, eða tunglið. Þetta var leyst með því að finna áttina frá player og að miðju tungls og bæta við þyngdarafli í þá átt.

  Næst var það almenn stjórnun á player, og þar þurfti aftur að nota átt frá player að miðju tungls svo hægt væri að hreyfa player til hægri og vinstri þó svo að y og x hnitin voru stanslaust að breytast

  Ákvað svo að bæta við skyldi, sem var frekar auðveld viðbæta. Skjöldur vísar í þá átt sem músin bendir

  En þá var komið að enemy ai, sem reyndist vera lang erfiðast af allri leikjagerðinni. Ég þurfti einhvernveginn að vita hvorum meigin við enemy player væri, og ég gat ekki bara litið á eitt hnitið eins og er oft gert í 2d leikjum, þar sem borðið er hringlótt. Eftir mikinn lestur á netinu reyndi ég að nota gráður til að finna þetta út, en aðal vandamálið með því er að um leið og player fer yfir ákveðin mörk á tungli, hoppa gráðurnar frá t.d. 0 uppí 360. þessu má líkja við flatt borð, þar sem x hnit á borði fer frá 0 - 100, og þegar player kemur að x100 er hann fluttur til x0 og öfugt, en núna þarf enemy að elta player yfir þessi mörk, og ég var ekki viss hvernig það er farið að þessu. 
Ég endaði þeð því að skipta tungli í 4 hluta eftir því hvort y og x voru í plús eða mínus(-x,y|x,y|x,-y|-x,-y). Svo fann ég á hvorum hluta player stendur á, og hvorum hluta enemy stendur á. Ef enemy stendur á hluta vinstrameginn við player, fer enemy til hægri, og ef enemy er hægrameginn fer hann til vinstri, en ef enemy er á sama hluta og player eru notaðar gráður, sem virka vel á svona litlu svæði og ekki á heilum hring.

  Bætti svo við energy sem fer niður ef notað er power-ups, og fer upp ef engin power-up eru í notkun.

## Hvað var næst?
  Ég átti eftir að bæta helling við leikinn. Sprites, Hljóð. En aðalega almenn virkni sem mig langaði mest að halda áfram með. Fleiri enemies hefði mátt bæta, klára power-ups. og gera leikinn að einhverju sem hægt er að spila.
