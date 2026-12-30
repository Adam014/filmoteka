# Spotřeba Vercel Hobby limitů

Ověřeno: 2026-12-30 · Stav: rozhodnuto

## Závěr

Limity vyčerpávali roboti, ne návštěvníci. Hlavní zdroj byl scraper maskovaný za Chrome, který procházel detaily
osob a filmů. Od 2026-12-30 ho zastavuje firewall filmoteky:

1. Bot Protection: Challenge.
2. AI Crawlers: Deny.
3. Vlastní cílené pravidlo: Challenge pro provoz, který neodpovídá běžnému procházení webu.
   Přesné podmínky jsou jen ve Vercelu (Firewall, Rules), protože tento repozitář je veřejný.

Zbývá nasadit commit `551c5bb` (robots.txt a CDN cache), který v produkci nikdy nebyl. Při změně domény je potřeba
upravit pravidlo 3.

## Rozhodnutí

- 2026-12-30: místo Attack Mode schválil Adam cílené pravidlo; po ověření v režimu Log přepnuto na Challenge.
- 2026-12-30: Adam váhal s Attack Mode, protože by se týkal každého návštěvníka.
- 2026-12-30: Adam schválil Bot Protection na Challenge a AI Crawlers na Deny. Zapnuto a publikováno týž den,
  AI Assistants zůstává vypnuté. Nasazení `551c5bb` zbývá.

## Zjištění

Spotřeba za 30 dní (ověřeno, dashboard Usage):

| Metrika              | Využito     | Limit      |
| -------------------- | ----------- | ---------- |
| Fast Origin Transfer | 8,99 GB     | 10 GB      |
| CDN Requests         | 787K        | 1M         |
| Function Invocations | 783K        | 1M         |
| Function Duration    | 75,0 GB-Hrs | 100 GB-Hrs |

- Ověřeno: za posledních 12 hodin měla filmoteka 107K požadavků, ostatní projekty dohromady 5.
- Ověřeno: 12 h podle cest: `/person/[id]` 55K, `/movie/[id]` 33K, `/series/[id]` 8,1K, `/library` 7,7K. Cache 0 %.
- Ověřeno: za 24 h prošlo firewallem asi 243K požadavků. Přiznaní boti 56K: meta-externalagent 33K, gptbot 15K,
  semrush 6,6K, meta-webindexer 1,7K.
- Ověřeno: 185K požadavků (76 %) má společné znaky jednoho klienta a hlásí se jako běžný prohlížeč.
  Odhad: jde o scraper přes rezidenční proxy; adresy jsou rozptýlené, nejsilnější mají stovky požadavků.
- Ověřeno: pravidlo „Bot rate limit“ zachytilo za 24 h jen 5,6K požadavků.
- Ověřeno: nasazení `551c5bb` z 18. 11. skončilo na GitHubu chybou „Account is blocked.“ V produkci běží `96ebbe3`
  z 1. 11.: `/robots.txt` vrací 404 a detaily `max-age=0, must-revalidate`.
- Odhad: samotná cache nestačí, protože scraper prochází hlavně unikátní adresy (knihovna má 1 202 stran po 60 filmech).
- Ověřeno v dokumentaci: Bot Protection i AI Bots jsou na všech plánech a ověřené boty (Googlebot) Bot Protection
  pouští [1]. Zablokovaný provoz se nepočítá do CDN Requests ani Fast Data Transfer [2].
- Ověřeno v dokumentaci: Hobby tým, který limit překročí, může být pozastaven, obvykle čeká 30 dní a sám se neobnoví [3].
- Odhad: při tempu z rána 30. 12. (asi 16K požadavků/h, 11,5 kB na požadavek) dojde Fast Origin Transfer za 5–6 hodin.

- Ověřeno po zapnutí (první 2–3 minuty, Firewall Live): přibližně tři čtvrtiny provozu dostaly challenge nebo deny,
  běžný prohlížeč web načte normálně. Asi čtvrtina prochází dál (zhruba 2 požadavky/s) a jsou to znovu detaily
  osob a filmů, takže Bot Protection sám nestačí.
- Ověřeno v dokumentaci: Attack Mode dá challenge všem návštěvníkům, ověřené boty a vlastní crony pouští, je zdarma
  a zablokovaný provoz se nepočítá do limitů [5].
- Ověřeno v dokumentaci: pravidlo jde psát i do kódu, přes `routes` s `has`/`missing` a `mitigate: challenge` ve
  `vercel.json` [6]. Platí až po nasazení a neumí režim Log; ten umí jen vlastní pravidlo v dashboardu (Hobby má 3).
- Odhad: kontrola uvnitř SvelteKitu spotřebu nesníží, protože funkce už je spuštěná a data mezi CDN a funkcí se
  počítají do Fast Origin Transfer [7].
- Ověřeno měřením: první návrh cíleného pravidla v režimu Log scraper nezachytil, druhý ano. Běžného návštěvníka se
  dotkne jen výjimečně, příchodu z Googlu vůbec.
- Odhad: pravidlo ve firewallu je bezpečnější než ve `vercel.json`: platí hned, jde předem změřit přes Log a vypnout
  bez nasazení. U `vercel.json` není ověřeno, jak se `mitigate` chová spolu s výstupem SvelteKit adaptéru.
- Ověřeno v dokumentaci: CDN Requests počítají i odpovědi z cache [7], takže samotná oprava `551c5bb` nestačí.
- Ověřeno: cílené pravidlo zachytilo v režimu Log prakticky všechen zbývající provoz scrapera
  (387 požadavků asi za 3 minuty). Po přepnutí na Challenge prošlo za necelé 2 minuty 11 požadavků, tedy asi 6 za
  minutu proti dřívějším stovkám.
- Ověřeno v Chromu: proklik z knihovny na film se neověřuje, ověření v běžném prohlížeči proběhlo samo asi za
  sekundu.
- Odhad: 6 požadavků za minutu je asi 260K za 30 dní, tedy pod limitem 1M. Usage po zásahu: Fast Origin Transfer
  9,03 GB, CDN Requests 791K; starší dny z okna 30 dní postupně vypadnou.

## Co se nepodařilo ověřit

- Zda denní cron `/api/keep-alive` (8:00 UTC) projde přes Bot Protection. Dokumentace výjimku pro crony uvádí jen
  u Attack Mode; zkontrolovat po nejbližším běhu.
- Proč byl účet 18. 11. zablokovaný a zda blokace nasazení stále trvá.
- Kdo scraper provozuje a zda Bot Protection zachytí všechen jeho provoz.

## Zdroje

1. https://vercel.com/docs/bot-management
2. https://vercel.com/docs/vercel-firewall/vercel-waf/usage-and-pricing
3. https://vercel.com/docs/limits/fair-use-guidelines
4. Vercel dashboard (Usage, Observability, Firewall), stav nasazení na GitHubu a měření živého webu, 2026-12-30
5. https://vercel.com/docs/attack-challenge-mode
6. https://vercel.com/docs/vercel-firewall/vercel-waf/custom-rules
7. https://vercel.com/docs/manage-cdn-usage

## Změny

- 2026-12-30: první verze.
- 2026-12-30: doplněn dopad Bot Protection a možnost Attack Mode.
- 2026-12-30: doplněno řešení ve `vercel.json` a návrh cíleného pravidla.
- 2026-12-30: první návrh cíleného pravidla vyvrácen měřením, nahrazen druhým.
- 2026-12-30: cílené pravidlo zapnuto, doplněn výsledek a přepsán závěr.
