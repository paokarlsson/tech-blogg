---
layout: post.njk
translationKey: alla-behover-inte-hora-allt
title: "Alla behöver inte höra allt"
subtitle: "Vi skulle aldrig låta varje tjänst i ett system ta emot varje meddelande. Ändå organiserar vi ofta människor precis så."
eyebrow: "Organisation · systemtänkande · en idé under utveckling"
dek: "Tre hundra personer, en timme, en gemensam introduktion. Allt som sägs är relevant för någon. Frågan är hur mycket som är relevant för var och en, och vad det kostar att låta alla lyssna på allt. Det här är ett försök att tänka på kommunikationen i en organisation på samma sätt som vi tänker på arkitektur."
description: "Om stormöten, samordningskostnad och skillnaden mellan att dela information och att dela förståelse – och vad som händer om man designar kommunikationen i en organisation som ett distribuerat system."
date: 2026-12-02
image: "/assets/images/hora-allt-hero.sv.svg"
imageAlt: "Två nätverk sida vid sida. Till vänster når en sändare alla fyrtioåtta mottagare med varsin linje. Till höger går sändaren via tre ämnen, och bara de mottagare som berörs av ett ämne lyser."
chips:
  - "Broadcast är inte transparens"
  - "Samordningskostnad"
  - "Signal och brus"
  - "Pub/sub för människor"
---
  <p class="lead">Föreställ dig en inkrementsplanering. Tre hundra personer samlas för en gemensam introduktion, och under en timme passerar strategier, initiativ, tekniska förutsättningar och planer för de kommande månaderna förbi på skärmen. Allt som sägs är förmodligen relevant för någon. Men om vi ritade samma sak som ett system skulle de flesta av oss reagera direkt: en sändare, tre hundra mottagare och varje meddelande till alla. <strong>Vad skulle hända om vi designade kommunikationen i en organisation lika medvetet som vi designar ett system?</strong></p>

  <section class="section">
    <div class="copy">
      <p class="eyebrow">01 · Tanken</p>
      <h2>Att ha hört är inte att ha förstått</h2>
      <p>Det finns goda skäl att samla en hel organisation. Att förstå varför vi gör något, vart vi är på väg och hur det egna arbetet hänger ihop med andras har ett värde som inget dokument riktigt kan ersätta. Det här är inget inlägg mot stormöten.</p>
      <p>Men någonstans på vägen verkar vi ha börjat förväxla två saker: gemensam förståelse och gemensam exponering för information. De låter lika, men de är ganska olika. Det första handlar om vad människor kan göra med det de vet. Det andra handlar bara om vad som har passerat deras öron.</p>
      <p>Kanske har vi gjort mötet till lösningen på fler kommunikationsproblem än det egentligen är byggt för.</p>
      <div class="quote">Att 300 personer har hört samma presentation betyder framför allt en sak: att 300 personer har hört samma presentation.</div>
    </div>
  </section>

  <section class="section">
    <p class="eyebrow">02 · Den dolda kostnaden</p>
    <h2>Mötet som kostade sju veckor</h2>
    <p class="copy">När vi bokar ett möte ser vi dess längd i kalendern. Det vi inte ser är dess sammanlagda resursåtgång. En timme för tio personer är tio timmar arbetstid. En timme för tre hundra personer är tre hundra.</p>
    <div class="metrics">
      <div class="metric"><strong>1 timme</strong><span>Det som syns i kalendern.</span></div>
      <div class="metric"><strong>300 timmar</strong><span>Det som faktiskt går åt när 300 personer deltar.</span></div>
      <div class="metric"><strong>7,5 veckor</strong><span>En persons heltid, räknat med 40-timmarsveckor.</span></div>
      <div class="metric"><strong>243 timmar</strong><span>Om 90 procent av innehållet har låg relevans för 90 procent av deltagarna.</span></div>
    </div>
    <p class="copy" style="margin-top:28px">Det behöver inte vara dyrt. Om mötet förhindrar flera veckors felriktat utvecklingsarbete är det en utmärkt investering. Men den sista siffran är värd att stanna vid. Den är ett tankeexperiment, inte ett mätresultat, och de 90 procenten är ett antagande. Ändå pekar den på något som är lätt att missa.</p>
    <div class="rule">Kostnaden för en presentation växer med antalet lyssnare. <em>Värdet</em> gör det inte nödvändigtvis.</div>
  </section>

  <section class="section">
    <p class="eyebrow">03 · Parallellen</p>
    <h2>Stormötet är ett broadcast-meddelande</h2>
    <p class="copy">För den som bygger system finns det något bekant här. Fred Brooks visade redan på 1970-talet att antalet kommunikationsvägar i en grupp växer som n(n−1)/2. Med tre hundra personer blir det 44 850 möjliga par. Ingen organisation klarar att låta alla prata med alla.</p>
    <p class="copy">Stormötet är på sätt och vis ett smart svar på det problemet. En sändare, många mottagare, och kostnaden växer linjärt i stället för kvadratiskt. Men kostnaden försvinner inte. Den flyttas till mottagarna, som var och en får filtrera fram det som angår dem. Anropet är dessutom synkront: alla blockerar tills den sista bilden är visad.</p>
    <p class="copy">I ett distribuerat system skulle vi knappast nöja oss med det. Vi skulle försöka skapa tydliga ansvarsområden, relevanta informationsflöden och medvetna beroenden. Ett system där allt behöver känna till allt blir svårt att skala, svårt att ändra och svårt att förstå.</p>
    <div class="table-wrap" style="margin-top:28px"><table>
      <thead><tr><th>I systemet</th><th>I organisationen</th><th>Hur det kan se ut</th></tr></thead>
      <tbody>
        <tr><td>Broadcast</td><td>Alla får all information samtidigt</td><td>Stormötet</td></tr>
        <tr><td>Publish/subscribe</td><td>Berörda tar del av det som berör dem</td><td>Riktade samordningsmöten</td></tr>
        <tr><td>Lös koppling</td><td>Team kan arbeta utan att vänta på varandra</td><td>Tydliga ansvarsområden</td></tr>
        <tr><td>Kontrakt och API:er</td><td>Team delar mål, ramar och förväntningar</td><td>Ett gemensamt planeringsunderlag</td></tr>
        <tr><td>Asynkrona meddelanden</td><td>Var och en läser i sin egen takt</td><td>Skriftligt underlag före mötet</td></tr>
        <tr><td>Observability</td><td>Informationen finns där när den behövs</td><td>Sökbar dokumentation</td></tr>
      </tbody>
    </table></div>
    <p class="copy" style="margin-top:28px">Liknelsen håller förstås inte hela vägen. Människor är inte tjänster. Vi behöver sammanhang, relationer och ibland information vars betydelse vi ännu inte känner till. Men om Conways lag stämmer, och system tenderar att spegla kommunikationsstrukturen i organisationen som bygger dem, borde kommunikationsstrukturen förtjäna samma omsorg som arkitekturen.</p>
  </section>

  <section class="section">
    <p class="eyebrow">04 · Vad forskningen säger</p>
    <h2>Samordning är också arbete</h2>
    <div class="copy">
      <p>Inom organisationsforskningen talar man om <em>coordination overhead</em>: de resurser som går åt till att samordna arbetet snarare än att utföra det.</p>
      <p>Geimer och kollegor publicerade 2015 en studie av möteseffektivitet som bland annat pekar på att människor ofta bjuds in till möten med låg personlig relevans. En systematisk litteraturöversikt om metoder för storskalig agil utveckling, av Edison, Wang och Conboy, beskriver något liknande. Tidsåtgången i stora gemensamma planeringsmöten, PI-planering i SAFe inräknad, lyfts fram som en form av slöseri – samtidigt som samma möten beskrivs som värdefulla för transparens och samarbete.</p>
      <p>Roels och Corbett närmar sig frågan från ett annat håll. De modellerar team som växlar mellan att producera och att samordna, där samordningen löser problem men tar tid från produktionen. Det som fungerar i ett litet team fungerar inte nödvändigtvis i ett stort. Intressant nog visar de också att ett fast mötesschema fungerar bra för mycket stora team. Det talar för att stora, återkommande samordningstillfällen har sin plats. Frågan är snarare vad de ska innehålla.</p>
      <p>Det intressanta är motsättningen. För lite samordning leder till dubbelarbete, felaktiga beslut och lokala optimeringar. För mycket samordning gör att organisationen får allt mindre tid över till det som skulle samordnas.</p>
    </div>
    <div class="quote">Det finns förmodligen en optimal nivå. Den ligger sällan där alla bjuds in till allt.</div>
  </section>

  <section class="section">
    <p class="eyebrow">05 · Uppmärksamhet</p>
    <h2>Bra information hos fel mottagare är brus</h2>
    <div class="copy">
      <p>Det finns ytterligare ett problem med att låta alla höra allt, och det är kanske det viktigaste. Inom signalbehandling talar man om signal–brus-förhållandet. En signal behöver inte vara svag för att vara svår att uppfatta. Det räcker att den omges av tillräckligt mycket brus.</p>
      <p>I ett planeringsmöte är bruset sällan dålig information. Det är ofta utmärkt information som har hamnat hos fel mottagare. Men för den som tar emot den är effekten densamma.</p>
      <p><em>Team Topologies</em> av Matthew Skelton och Manuel Pais gör kognitiv belastning till en designparameter: ett team ska inte behöva bära mer än det kan hantera. Samma tanke går att använda här. Uppmärksamhet är en begränsad resurs, och varje punkt på agendan drar från samma konto.</p>
      <p>Den som under fyrtio minuter har lyssnat på frågor som inte rör det egna arbetet är inte längre särskilt skärpt när det plötsligt kommer något som verkligen gör det. Vi förbrukar alltså inte bara tid. Vi riskerar också att försvaga genomslaget för just det vi helst ville få fram.</p>
    </div>
    <div class="rule">Mer information kan ge <em>mindre</em> förståelse.</div>
  </section>

  <section class="section callout big">
    <p class="eyebrow">06 · Ett förslag på ordning</p>
    <h2>Fyra frågor före varje punkt på agendan</h2>
    <p class="copy">Det här är inget nytt ramverk. Det är mest ett sätt att göra valet av kommunikationsform medvetet, i stället för att allt hamnar i stormötet för att det är där alla redan finns.</p>
    <div class="flow">
      <div class="step"><b>1. Behöver alla förstå det?</b><span>Gemensamma mål, prioriteringar och förändringar som påverkar hela organisationen. Då hör det hemma i stormötet.</span><span class="arrow">→</span></div>
      <div class="step"><b>2. Behöver alla kunna hitta det?</b><span>Om det ska vara transparent men inte behöver tas emot samtidigt räcker ett gemensamt och sökbart underlag.</span><span class="arrow">→</span></div>
      <div class="step"><b>3. Behöver några samordna sig?</b><span>Ett konkret beroende mellan några team löses bäst av just de teamen, tillsammans.</span><span class="arrow">→</span></div>
      <div class="step"><b>4. Finns det ett värde i att göra det samtidigt?</b><span>Beslut, dialog, frågor och relationer kan motivera synkron närvaro. Ren informationsöverföring gör det sällan.</span></div>
    </div>
  </section>

  <section class="section">
    <p class="eyebrow">07 · Ett möjligt experiment</p>
    <h2>En timme kan bli fyrtio minuter</h2>
    <p class="copy">Om syftet med introduktionen är att ge organisationen så bra förutsättningar som möjligt inför nästa inkrement, skulle något i den här riktningen vara värt att pröva. Det ersätter inte inkrementsplaneringen. Det renodlar dess gemensamma början.</p>
    <div class="table-wrap" style="margin-top:28px"><table>
      <thead><tr><th>Tid</th><th>Innehåll</th><th>Fråga som besvaras</th></tr></thead>
      <tbody>
        <tr><td>5 min</td><td>Syfte och sammanhang</td><td>Varför är vi här?</td></tr>
        <tr><td>10 min</td><td>Nuläge och lärdomar</td><td>Vad har förändrats sedan sist?</td></tr>
        <tr><td>10 min</td><td>Mål och prioriteringar</td><td>Vad är viktigast nu?</td></tr>
        <tr><td>5 min</td><td>Gemensamma ramar</td><td>Vilka förutsättningar gäller alla?</td></tr>
        <tr><td>5 min</td><td>Risker och beroenden som berör alla</td><td>Vad behöver vi lösa tillsammans?</td></tr>
        <tr><td>5 min</td><td>Frågor och nästa steg</td><td>Hur tar vi med oss det här in i planeringen?</td></tr>
      </tbody>
    </table></div>
    <p class="copy" style="margin-top:28px">Resten av innehållet försvinner inte. Det flyttar dit mottagarna finns.</p>
    <div class="cards">
      <div class="card"><span class="tag keep">Stormötet</span><h3>Riktning och prioriteringar</h3><p>Varför vi gör det vi gör och vad som är viktigast nu. Det här är det som alla faktiskt behöver bära med sig.</p></div>
      <div class="card"><span class="tag keep">Stormötet</span><h3>Risker som berör alla</h3><p>Beroenden och risker som ingen enskild grupp kan lösa själv. Här finns ett värde i att alla hör samma sak samtidigt.</p></div>
      <div class="card"><span class="tag assess">Riktat forum</span><h3>Beroenden mellan några team</h3><p>Ett API som ändras, en leverans som måste komma före en annan. Låt de berörda prata, och skriv ner vad de kom fram till.</p></div>
      <div class="card"><span class="tag assess">Riktat forum</span><h3>Tekniska fördjupningar</h3><p>Ovärderliga för dem som ska bygga det. För alla andra är de mest brus, hur bra de än är.</p></div>
      <div class="card"><span class="tag remove">Skriftligt underlag</span><h3>Featuregenomgångar</h3><p>Bra att kunna hitta, sällan nödvändiga att lyssna på tillsammans. Publicera dem före mötet.</p></div>
      <div class="card"><span class="tag remove">Skriftligt underlag</span><h3>Lokal status</h3><p>Det som ändras varje vecka hör hemma där det kan uppdateras varje vecka, inte på en bild som visas en gång.</p></div>
    </div>
    <p class="copy" style="margin-top:28px">Och om det gemensamma innehållet bara räcker till trettiofem minuter behöver ingen fylla ut resten.</p>
    <div class="rule">Tjugo minuter kortare för 300 personer är <em>100 timmar</em>. Två och en halv arbetsvecka, varje gång.</div>
  </section>

  <section class="section">
    <p class="eyebrow">08 · Hur vet vi om det blev bättre?</p>
    <h2>Mät förståelse, inte närvaro</h2>
    <p class="copy">Det är lätt att mäta hur många som deltog, hur länge mötet pågick och om alla hann visa sina bilder. Det är betydligt svårare att mäta vad mötet faktiskt åstadkom. Ett experiment behöver andra mått.</p>
    <div class="table-wrap" style="margin-top:28px"><table>
      <thead><tr><th>Vi brukar mäta…</th><th>Vi skulle kunna mäta…</th></tr></thead>
      <tbody>
        <tr><td>Hur många som deltog</td><td>Hur stor del av introduktionen som upplevdes som relevant</td></tr>
        <tr><td>Att agendan hölls</td><td>Om deltagarna kan återge organisationens viktigaste prioriteringar</td></tr>
        <tr><td>Att alla hann presentera</td><td>Om teamen vet vilka andra team de behöver samordna sig med</td></tr>
        <tr><td>Antal presentationer</td><td>Hur många beroenden som upptäcktes först efter planeringen</td></tr>
        <tr><td>Mötets längd</td><td>Den sammanlagda deltagartiden</td></tr>
      </tbody>
    </table></div>
    <p class="copy" style="margin-top:28px">Om deltagartiden går ner utan att förståelsen eller planeringen blir sämre har vi förmodligen vunnit något. Om vi i stället får fler missförstånd, upptäcker beroenden för sent eller tappar helheten har vi gått för långt. Båda utfallen vore värdefulla att känna till. Det är det som skiljer ett experiment från en åsikt.</p>
  </section>

  <section class="section">
    <p class="eyebrow">09 · Så här långt</p>
    <h2>Transparens behöver inte betyda närvaro</h2>
    <p class="copy">Målet är inte en organisation med så få möten som möjligt. En organisation som aldrig samordnar sig blir knappast effektiv. Däremot går det att skilja tydligare mellan tre saker som i dag ofta hamnar i samma rum.</p>
    <div class="cards">
      <div class="card"><h3>Gemensam riktning</h3><p>Det som alla behöver förstå. Hör hemma i det gemensamma mötet.</p></div>
      <div class="card"><h3>Riktad samordning</h3><p>Det som berörda behöver lösa tillsammans. Hör hemma hos dem det berör.</p></div>
      <div class="card"><h3>Tillgänglig information</h3><p>Det som alla ska kunna hitta när behovet uppstår. Hör hemma i skrift.</p></div>
    </div>
    <p class="copy" style="margin-top:28px">Vi behöver alla tre. Men de behöver inte hanteras i samma möte. Kanske är det samma sorts minimalism som vi eftersträvar i systemutveckling, fast i organisationsform. Inte mindre funktionalitet, utan färre onödiga beroenden. Inte mindre information, utan mindre onödig informationsbearbetning.</p>
    <div class="quote">Frågan är inte hur vi får alla att lyssna. Den är hur vi bygger en organisation där alla vet tillräckligt för att göra ett bra arbete – utan att alla behöver veta allt.</div>
    <div class="note"><strong>Det här är en idé under utveckling, inte ett färdigt förslag.</strong> Den kan mycket väl hålla sämre i verkligheten än på pappret. Kanske är det just den till synes irrelevanta presentationen som en dag kopplar ihop två team som annars aldrig hade hittat varandra. Har du prövat något liknande, eller sett det gå åt andra hållet? Berätta gärna.</div>
  </section>

  <section class="section">
    <p class="eyebrow">Vidare läsning</p>
    <ul class="copy">
      <li>Geimer, Leach, DeSimone, Rogelberg och Warr (2015). <a href="https://doi.org/10.1016/j.jbusres.2015.02.015">”Meetings at work: Perceived effectiveness and recommended improvements”</a>. <em>Journal of Business Research</em>.</li>
      <li>Edison, Wang och Conboy (2022). <a href="https://doi.org/10.1109/TSE.2021.3069039">”Comparing Methods for Large-Scale Agile Software Development: A Systematic Literature Review”</a>. <em>IEEE Transactions on Software Engineering</em>.</li>
      <li>Roels och Corbett (2024). <a href="https://doi.org/10.1287/mnsc.2021.03227">”Too Many Meetings? Scheduling Rules for Team Coordination”</a>. <em>Management Science</em>.</li>
      <li>Rogelberg, Kreamer och Gray (2026). <a href="https://doi.org/10.1146/annurev-orgpsych-031925-091223">”Thirty Years of Meeting Science: Lessons Learned and the Road Ahead”</a>. <em>Annual Review of Organizational Psychology and Organizational Behavior</em>.</li>
      <li>Fred Brooks (1975). <em>The Mythical Man-Month</em>.</li>
      <li>Matthew Skelton och Manuel Pais (2019). <em>Team Topologies</em>.</li>
      <li>Scaled Agile Framework. <a href="https://framework.scaledagile.com/pi-planning">”PI Planning”</a>.</li>
    </ul>
  </section>
