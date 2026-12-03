---
title: "UP3 · Del menjar a les cèl·lules"
description: "Presentació interactiva del projecte manual de la UP3."
hide:
  - toc
---

<!--
PILOT · PRESENTACIÓ INTERACTIVA · 3r PDC · UP3
FINALITAT: presentació guiada del repte i dels productes físics.
NO és un qüestionari individual en línia ni substitueix el dossier.
Metodologia: predicció oral → discussió → revelació o comprovació → producció manual.
Interaccions: reusa el JavaScript existent docs/interaccio.js sense modificar-lo.
Criteris previstos: CA 1.1 en interpretació d'etiquetes i esquemes; CA 1.3
en el mural funcional i la seva explicació individual. CA 3.5 només si es
recull una evidència específica de cooperació, no pel simple fet de fer grups.
No confondre energia amb matèria: la respiració cel·lular transfereix
energia química de les molècules orgàniques a formes utilitzables.
-->

<div class="presentacio-vertical pv-projecte" data-pv-presentacio markdown="1">

<section class="pv-seccio pv-portada" markdown="1">

<span class="pv-etapa">3r PDC · UP3 · Projecte manual</span>

# Del que menjam a les nostres cèl·lules

<p class="pv-subtitol">Què ha de passar perquè un entrepà ens ajudi a caminar, pensar o córrer?</p>

<div class="pv-missatger">
  <span>ALIMENTS</span><b>→</b><span>?</span><b>→</b><span>CÈL·LULES</span>
</div>

<p class="pv-meta">Treballarem amb envasos, retalls, fletxes, cordills, pòsters i un gran mural col·lectiu.</p>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">01 · El repte</span>

## Després de berenar, on va el menjar?

<p class="pv-pregunta">Imagina que menges un entrepà i després puges les escales de l'institut. Com arriba allò que necessites a les cèl·lules de les cames?</p>

<div class="pv-dues-caixes">
  <div class="pv-capsa"><strong>Què entra?</strong><p>Aliments, aigua i aire.</p></div>
  <div class="pv-capsa"><strong>Què passa després?</strong><p>Ho haurem d'explicar amb un model propi.</p></div>
</div>

<p><strong>EN VEU ALTA:</strong> proposau un recorregut. Encara no cercam la resposta perfecta.</p>

<button type="button" class="pv-boto-revela" data-pv-revela="up3-objectiu">Descobreix el repte final</button>
<div class="pv-revelacio" id="up3-objectiu" hidden markdown="1">

Construirem un **mural gegant de la nutrició** per explicar com es connecten els aliments, els pulmons, la sang i les cèl·lules. Cada fletxa haurà de tenir sentit.

</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">02 · Primera investigació</span>

## Un aliment és el mateix que un nutrient?

<p class="pv-pregunta">Una ametla és un aliment. Els greixos i les proteïnes que conté són aliments o nutrients?</p>

<div class="pv-quiz" data-pv-quiz>
  <div class="pv-opcions">
    <button type="button" class="pv-opcio" data-feedback="up3-nut-a">Són també aliments: no hi ha diferència.</button>
    <button type="button" class="pv-opcio" data-feedback="up3-nut-b">Són nutrients que formen part de l'aliment.</button>
    <button type="button" class="pv-opcio" data-feedback="up3-nut-c">Un aliment només pot tenir un nutrient.</button>
  </div>
  <div class="pv-feedback" data-feedback-id="up3-nut-a" hidden>Un aliment i els seus nutrients no són el mateix. Un aliment sol contenir diversos nutrients.</div>
  <div class="pv-feedback" data-feedback-id="up3-nut-b" hidden><strong>Correcte.</strong> L'ametla és l'aliment; els greixos, les proteïnes i altres components són nutrients.</div>
  <div class="pv-feedback" data-feedback-id="up3-nut-c" hidden>Un aliment pot aportar diversos nutrients en quantitats diferents.</div>
</div>

<p class="pv-recordatori">No classificarem els aliments com si cadascun contingués un sol nutrient.</p>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">03 · Taller amb objectes reals</span>

## Ens convertim en detectius d'etiquetes

<div class="pv-dues-caixes">
  <div class="pv-capsa pv-capsa-emfasi" markdown="1">
    <strong>Portarem a classe</strong>
    <p>Envasos buits i nets de cereals, iogurts, galetes, llet, fruits secs o altres aliments.</p>
  </div>
  <div class="pv-capsa" markdown="1">
    <strong>Compararem</strong>
    <p>Glúcids (i sucres), greixos, proteïnes i energia, sempre amb la mateixa referència: <strong>per 100 g o per 100 ml</strong>.</p>
  </div>
</div>

<p class="pv-pregunta">Si un envàs diu 20 g de sucres per 100 g i un altre diu 8 g, què podem afirmar? Què no podem concloure només amb aquesta dada?</p>

<button type="button" class="pv-boto-revela" data-pv-revela="up3-etiqueta">Pista per comparar bé</button>
<div class="pv-revelacio" id="up3-etiqueta" hidden markdown="1">

El primer conté **més sucres per 100 g**. Però aquesta dada sola no ens diu si un aliment és «bo» o «dolent», ni descriu tota la seva composició. També cal mirar els altres nutrients, la quantitat que se'n menja i el conjunt de la dieta.

</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Producte físic 1 de 5</span>

## Pòster 1 · Què hi ha dins el que menjam?

<div class="pv-fitxa-producte" markdown="1">
  <strong>Materials:</strong> etiquetes reals, retalls, tisores, adhesiu i cartolina.

  <strong>Al pòster hi haurà:</strong> aliments reals, els seus nutrients predominants i una explicació breu de com ho hem deduït.
</div>

<p class="pv-pregunta">Quina frase seria més científica?</p>

<div class="pv-quiz" data-pv-quiz>
  <div class="pv-opcions">
    <button type="button" class="pv-opcio" data-feedback="up3-cart-a">«Aquest aliment només té greix.»</button>
    <button type="button" class="pv-opcio" data-feedback="up3-cart-b">«Segons l'etiqueta, aporta sobretot greixos, però també altres nutrients.»</button>
  </div>
  <div class="pv-feedback" data-feedback-id="up3-cart-a" hidden>Vigila amb el «només»: molts aliments contenen més d'un tipus de nutrient.</div>
  <div class="pv-feedback" data-feedback-id="up3-cart-b" hidden><strong>Ben justificat.</strong> Diu què sabem, d'on surt la informació i n'evita una simplificació excessiva.</div>
</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Producte físic 2 de 5</span>

## Pòster 2 · El viatge d'un entrepà

<p class="pv-subtitol">Un còmic científic amb peces, finestretes i fletxes.</p>

<div class="pv-ruta" aria-label="Seqüència digestiva simplificada">
  <span>BOCA</span><b>→</b><span>ESTÓMAC</span><b>→</b><span>INTESTÍ PRIM</span><b>→</b><span>SANG</span>
</div>

<p class="pv-pregunta">El menjar entra a la sang tal com l'hem mastegat?</p>

<button type="button" class="pv-boto-revela" data-pv-revela="up3-digestio">Obre la solapa científica</button>
<div class="pv-revelacio" id="up3-digestio" hidden markdown="1">

<strong>No.</strong> Durant la <strong>digestió</strong>, molts components dels aliments es descomponen en molècules més petites. Durant l'<strong>absorció</strong>, els nutrients passen de l'intestí al medi intern, principalment a la sang; alguns greixos passen primer a la limfa.

</div>

<div class="pv-avís"><strong>Repte del pòster:</strong> distingir on es digereix de com s'absorbeix. No basta posar noms d'òrgans.</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Comprovam si ho hem entès</span>

## Digestió i absorció no són sinònims

<p class="pv-pregunta">Què vol dir que un nutrient ha estat absorbit?</p>

<div class="pv-quiz" data-pv-quiz>
  <div class="pv-opcions">
    <button type="button" class="pv-opcio" data-feedback="up3-abs-a">Que hem mastegat l'aliment.</button>
    <button type="button" class="pv-opcio" data-feedback="up3-abs-b">Que ha travessat l'epiteli intestinal i ha passat al medi intern.</button>
    <button type="button" class="pv-opcio" data-feedback="up3-abs-c">Que ja s'ha convertit tot en energia.</button>
  </div>
  <div class="pv-feedback" data-feedback-id="up3-abs-a" hidden>Mastegar ajuda a la digestió, però no és absorbir.</div>
  <div class="pv-feedback" data-feedback-id="up3-abs-b" hidden><strong>Correcte.</strong> L'absorció permet que els nutrients continuïn el recorregut cap als teixits.</div>
  <div class="pv-feedback" data-feedback-id="up3-abs-c" hidden>Els nutrients no es transformen simplement «en energia». Les cèl·lules poden emprar-los per obtenir energia utilitzable i per construir matèria cel·lular.</div>
</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Producte físic 3 de 5</span>

## Pòster 3 · El viatge de l'oxigen

<div class="pv-ruta" aria-label="Seqüència respiratòria simplificada">
  <span>AIRE</span><b>→</b><span>PULMONS / ALVÈOLS</span><b>→</b><span>SANG</span><b>→</b><span>CÈL·LULES</span>
</div>

<p>Farem servir <strong>dos colors de cordill o de fletxes</strong> per seguir l'entrada d'oxigen i la sortida de diòxid de carboni.</p>

<p class="pv-pregunta">Què passa als alvèols?</p>

<button type="button" class="pv-boto-revela" data-pv-revela="up3-alveols">Descobreix els dos sentits</button>
<div class="pv-revelacio" id="up3-alveols" hidden markdown="1">

<strong>Oxigen:</strong> passa de l'aire dels alvèols cap a la sang.

<strong>CO₂:</strong> passa de la sang cap a l'aire dels alvèols i surt quan expiram.

La sang transporta substàncies; **la sang sencera no entra dins les cèl·lules musculars**.

</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Connectam dues històries</span>

## Dos camins diferents. Un destí comú.

<div class="pv-dos-camins">
  <div class="pv-cami" markdown="1"><strong>Aliments</strong><span>Digestiu → nutrients → sang</span></div>
  <div class="pv-cami" markdown="1"><strong>Aire</strong><span>Respiratori → oxigen → sang</span></div>
  <div class="pv-cami pv-cami-final"><strong>Capil·lars → cèl·lules</strong><span>El circulatori apropa les substàncies als teixits.</span></div>
</div>

<p class="pv-pregunta">Per què el digestiu no pot substituir el circulatori?</p>

<button type="button" class="pv-boto-revela" data-pv-revela="up3-circulatori">Comprova la idea</button>
<div class="pv-revelacio" id="up3-circulatori" hidden>El digestiu permet obtenir i absorbir nutrients. És la circulació sanguínia la que els reparteix pels teixits. Són funcions diferents i complementàries.</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Producte físic 4 de 5</span>

## Pòster 4 · La cèl·lula rep el paquet

<div class="pv-cellula">
  <div><small>ARRIBEN</small><strong>Nutrients + oxigen</strong></div>
  <b>→</b>
  <div class="pv-cellula-centre"><strong>CÈL·LULA</strong><small>respiració cel·lular i altres processos</small></div>
  <b>→</b>
  <div><small>RESULTEN</small><strong>Energia utilitzable + CO₂ + aigua</strong></div>
</div>

<p class="pv-pregunta">Tots els nutrients serveixen únicament per obtenir energia?</p>

<button type="button" class="pv-boto-revela" data-pv-revela="up3-energia">Una precisió important</button>
<div class="pv-revelacio" id="up3-energia" hidden markdown="1">

<strong>No.</strong> Les cèl·lules també utilitzen nutrients com a **matèria per construir i reparar estructures**. A la respiració cel·lular s'allibera una part de l'energia química de determinades molècules orgàniques i es transfereix a formes que la cèl·lula pot utilitzar. El model del pòster se centra en aquesta funció.

</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Un error freqüent</span>

## La matèria no desapareix quan obtenim energia

<p class="pv-pregunta">Quina afirmació explica millor què passa durant la respiració cel·lular?</p>

<div class="pv-quiz" data-pv-quiz>
  <div class="pv-opcions">
    <button type="button" class="pv-opcio" data-feedback="up3-energia-a">La matèria dels aliments desapareix i es converteix tota en energia.</button>
    <button type="button" class="pv-opcio" data-feedback="up3-energia-b">La cèl·lula transforma substàncies i aprofita part de la seva energia química.</button>
    <button type="button" class="pv-opcio" data-feedback="up3-energia-c">L'oxigen és el nutrient que aporta tota l'energia.</button>
  </div>
  <div class="pv-feedback" data-feedback-id="up3-energia-a" hidden>No. Cal conservar la idea que la matèria es transforma i que l'energia es transfereix.</div>
  <div class="pv-feedback" data-feedback-id="up3-energia-b" hidden><strong>Exacte.</strong> No hem de confondre la matèria amb l'energia.</div>
  <div class="pv-feedback" data-feedback-id="up3-energia-c" hidden>L'oxigen participa en la respiració cel·lular, però l'energia química aprofitada prové de les molècules orgàniques.</div>
</div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Producte físic 5 de 5 · Repte final</span>

## El mural · Tot està connectat

<p class="pv-subtitol">Unirem els quatre pòsters i hi afegirem les connexions que falten.</p>

<div class="pv-mural" role="img" aria-label="Esquema de les connexions: nutrients i oxigen arriben per la sang a les cèl·lules; el diòxid de carboni retorna als pulmons i altres residus s'eliminen pels ronyons">
  <div class="pv-mural-caixa">ALIMENTS <small>Digestiu · absorció</small></div>
  <div class="pv-mural-caixa">AIRE <small>Pulmons · oxigen</small></div>
  <div class="pv-mural-nexe">NUTRIENTS + OXIGEN <small>Transport per la sang</small></div>
  <div class="pv-mural-cellula">CÈL·LULES <small>Utilitzen matèria i energia</small></div>
  <div class="pv-mural-sortida">CO₂ → pulmons · Altres residus → ronyons</div>
</div>

<p class="pv-pregunta">Si dibuixam una fletxa, hem de poder explicar <strong>què transporta, d'on surt i on arriba</strong>.</p>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Com treballarem</span>

## Cada persona ha d'entendre tot el recorregut

<div class="pv-dues-caixes">
  <div class="pv-capsa" markdown="1">
    <strong>En equip</strong>
    <p>Retallarem, compararem etiquetes, dissenyarem seqüències i muntarem pòsters.</p>
  </div>
  <div class="pv-capsa" markdown="1">
    <strong>Individualment</strong>
    <p>Cadascú haurà de poder explicar el camí dels nutrients, el de l'oxigen i què fa la cèl·lula.</p>
  </div>
</div>

<p><strong>Important:</strong> podem repartir feines manuals, però no repartir el coneixement en quatre grups que només entenguin una part.</p>

<div class="pv-quadern"><strong>AL QUADERN</strong><span>Fes un primer esquema amb tres paraules: <em>aliments, sang, cèl·lules</em>. El revisarem en acabar el mural.</span></div>

</section>

<section class="pv-seccio" markdown="1">

<span class="pv-etapa">Què valorarem?</span>

## No cercam el pòster més decorat

<ul class="pv-llista-control">
  <li>Les fletxes representen recorreguts reals, no només decoració.</li>
  <li>Les etiquetes alimentàries es comparen amb dades i justificacions.</li>
  <li>Distingim digestió, absorció i transport.</li>
  <li>Explicam per què necessitam nutrients i oxigen.</li>
  <li>Mostram què surt de les cèl·lules i com s'elimina.</li>
  <li>Podem detectar i corregir errors del nostre model.</li>
</ul>

<div class="pv-avís"><strong>Evidència formal prevista · CA 1.3:</strong> mural funcional revisat i explicació individual. Els pòsters i els assajos previs serveixen sobretot per construir i millorar el model.</div>

</section>

<section class="pv-seccio pv-tancament" markdown="1">

<span class="pv-etapa">Començam!</span>

## El primer pas no és dibuixar: és fer-se preguntes

<p class="pv-pregunta">Què sabem? Què hem de comprovar? Com ho representarem perquè una altra persona ho entengui?</p>

<div class="pv-missatger">
  <span>PREGUNTAR</span><b>→</b><span>COMPROVAR</span><b>→</b><span>CONSTRUIR</span><b>→</b><span>EXPLICAR</span>
</div>

<p><a href="../../activitats/up2/a02_up02/index.md">Recorda l'activitat de la UP2: com arriba tot al seu lloc?</a></p>

<p class="pv-peu">La presentació és una guia de classe. Els productes reals es construeixen sobre paper i cartolina.</p>

</section>

</div>
