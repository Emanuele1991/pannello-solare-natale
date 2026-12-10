# 🎄☀️ Pannello solare natalizio

Web app per orientare e inclinare i pannellini solari delle luci di Natale e
raccogliere più luce possibile, così le luci restano accese più a lungo la notte.

**Apri l'app:** https://emanuele1991.github.io/pannello-solare-natale/

## Cosa fa

- Usa il **GPS** per calcolare il percorso del sole nella tua posizione.
- Calcola la **direzione** (di solito Sud) e l'**inclinazione** che raccolgono più energia
  in tutta la giornata, per oggi, per i prossimi 30 giorni o per il giorno più corto dell'anno.
- Con l'iPhone **appoggiato sul pannello** usa i sensori di movimento e la bussola per dirti
  in tempo reale se l'inclinazione e la direzione sono giuste.
- **Modalità live a schermo intero**: colori grandi (rosso / arancione / verde), bip come il
  sensore di parcheggio (acuti = alza, gravi = abbassa) e voce che dice "Perfetto" quando
  l'inclinazione è corretta. Utile perché da dietro il pannello lo schermo non si vede.

## Come si usa

1. Apri il link in **Safari** sull'iPhone.
2. Premi **"Consenti posizione e sensori"** e rispondi *Consenti* a entrambe le richieste.
3. Togli il silenzioso per sentire bip e voce.
4. Premi **"🔊 Modalità live a schermo intero"**.
5. Appoggia l'iPhone sul pannello, schermo in su, con la **parte alta del telefono verso il
   bordo più alto** del pannello, e regolalo finché lo schermo diventa verde.

Consiglio: togli la cover magnetica e tieniti lontano da oggetti metallici, disturbano la bussola.

## Note tecniche

- Un solo file, `index.html`, senza dipendenze esterne né server.
- Serve HTTPS: Safari blocca GPS e sensori sulle pagine non sicure.
- Posizione del sole calcolata con l'algoritmo semplificato NOAA; irraggiamento stimato con un
  modello a cielo sereno (diretta + diffusa isotropa + riflessa dal terreno).
- La bussola dell'iPhone usa il nord magnetico: in Italia la differenza dal nord geografico è
  di pochi gradi e incide meno dell'1% sull'energia raccolta. Si può correggere nelle impostazioni
  avanzate della pagina.
