# Sortera i labbet

Sortera i labbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://sorteralabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/sorteralabbet

> Ett prov i taget: löser ämnet sig i vatten, leder det ström, är det surt eller basiskt? Tryck på rätt låda och få en faktarad som förklarar vad som händer i försöket. 28 ämnen från köket och labbet, fyra nivåer där den sista blandar alla tre proven.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Ett prov i taget: löser ämnet sig i vatten, leder det ström, är det surt eller basiskt? Tryck på rätt låda och få en faktarad som förklarar vad som händer i försöket. 28 ämnen från köket och labbet, fyra nivåer där den sista blandar alla tre proven.

![Sortera i labbet](public/kort.png)

**Spela:** https://sorteralabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/sorteralabbet](https://www.skolappar.org/app/sorteralabbet) · öppen källkod (MIT)

## Om appen

Sortera i labbet tränar det centrala innehållet i kemi åk 4–6: att dela in ämnen och material efter egenskaperna löslighet, ledningsförmåga och surt eller basiskt. Varje fråga visar ett prov – ett glas vatten, en sluten krets med batteri och lampa eller ett pH-papper – och barnet trycker på den av två lådor som passar. Rätt svar ger en faktarad som både skrivs och läses upp, till exempel att saltvatten leder ström men rent vatten nästan inte alls, att blyertspetsen av grafit leder ström, och att tvål är basisk.

Fyra nivåer: löslighet, ledningsförmåga, surt eller basiskt, och en sista nivå där provet byts för varje föremål så att barnet måste läsa provet i stället för lådorna. Fel svar kostar ingenting – efter två försök pulserar rätt låda och faktaraden förklarar. Inga tidsgränser, inga liv, ingen inloggning och ingen reklam. Allt är ritat i kod, inga bildfiler och inga tredjepartsförfrågningar utom kodsnutten.

Lgr22, kemi åk 4–6: ”Indelning av ämnen och material utifrån egenskaperna löslighet, ledningsförmåga, surt eller basiskt.” och ”Vattnets egenskaper och kretslopp.” Fakta är kontrollerad mot skolans vanliga försök, och verify.cjs prövar varje post mot en oberoende tabell: 28 ämnen och 130 000 dragna frågor, 0 fel. Källa: Skolverket, läroplanen för grundskolan (Lgr22).

## Läroplanen

Sortera i labbet följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Indelning av ämnen och material utifrån egenskaperna löslighet, ledningsförmåga, surt eller basiskt. (KE.4-6.1.2)
- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Vattnets egenskaper och kretslopp. (KE.4-6.1.3)

## Om Skolappar

Sortera i labbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Sortera i labbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
