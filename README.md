# Kemilådan

Faromärken och kemikalier i hemmet: vad märkena betyder, vad man gör när något hänt och var resten lämnas. 15 frågor i tre nivåer, frågan läses upp.

![Kemilådan](public/kort.png)

**Spela:** https://kemiladan.skolappar.org · **På Skolappar:** [skolappar.org/app/kemiladan](https://www.skolappar.org/app/kemiladan) · öppen källkod (MIT)

## Om appen

Kemilådan tränar vanliga kemikalier i hemmet i kemi åk 4–6 (Lgr22 KE.4-6.1.8): hur de är märkta, hur de bör hanteras och var resten ska lämnas.

Nivå 1 – vad betyder märket? Ett faropiktogram enligt CLP/GHS på en flaska, dunk eller burk: frätande, brandfarligt, giftigt, miljöfarligt och oxiderande. Nivå 2 – vad gör du? Klorin och ättika i samma hink, en diskmaskinstablett i munnen, nagellack vid ett levande ljus, oljefärg i vasken och diskvatten som ska bort. Nivå 3 – var hamnar resten? Gammal medicin, färg och thinner, lösa batterier, ogräsmedel och diskvatten ska till apoteket, miljöstationen, batterilådan eller avloppet.

Rätt svar på första försöket ger en stjärna. Fel kostar inget: efter ett fel kommer en ledtråd, efter två visas rätt svar med en förklaring. Frågan står skriven och läses upp med förinspelad röst, så appen fungerar med ljudet avstängt. Allt ritas i kod – inga bildfiler, inga konton, ingen reklam, inga länkar ut.

## Läroplanen

Kemilådan följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Vanliga kemikalier i hemmet. Deras användning och påverkan på miljön och människan samt hur de är märkta och bör hanteras. (KE.4-6.1.8)

## Om Skolappar

Kemilådan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kemilådan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
