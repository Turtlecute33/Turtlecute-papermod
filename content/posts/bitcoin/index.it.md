---
title: "Privacy Bitcoin: Guida per Usare Bitcoin in Modo Privato"
description: "Guida alla privacy Bitcoin in italiano: nodo personale, acquisto no-KYC, wallet, UTXO, CoinJoin e Lightning per usare Bitcoin senza esporre i tuoi dati."
summary: "Guida alla privacy Bitcoin in italiano: nodo personale, acquisto no-KYC, wallet, UTXO, CoinJoin e Lightning per usare Bitcoin senza esporre i tuoi dati."
keywords: ["privacy bitcoin", "bitcoin privacy italiano", "wallet bitcoin privacy", "nodo bitcoin", "coinjoin", "UTXO", "bitcoin privacy"]
author: "Turtlecute"
date: 2026-01-29
lastmod: 2026-12-19
url: /bitcoin
images: ["/bitcoin/cover.webp"]
series: ["Privacy Bitcoin"]
topics: ["bitcoin"]
cover:
  image: "cover.webp"
  relative: true
faq:
  - question: "Perché è importante avere un nodo Bitcoin personale per la privacy?"
    answer: "Senza un nodo personale, il tuo wallet deve chiedere informazioni a nodi sconosciuti, rivelando i tuoi indirizzi, i saldi e il tuo indirizzo IP. Un full node ti permette di verificare le transazioni in autonomia senza esporre i tuoi dati finanziari."
  - question: "Come posso acquistare Bitcoin senza KYC?"
    answer: "Nel 2026 le opzioni davvero no-KYC restano soprattutto peer-to-peer: Bisq, RoboSats, community locali e alcuni voucher/bot. I servizi centralizzati cambiano spesso policy e limiti, quindi vanno verificati uno per uno prima di considerarli 'privacy-friendly'."
  - question: "Cos'è Wasabi Wallet e perché è consigliato per la privacy?"
    answer: "Wasabi Wallet è un wallet desktop non custodial che integra automaticamente Tor, usa tecniche di client-side filtering per ridurre il tracciamento del wallet e include la funzione CoinJoin. Dal giugno 2024 il coordinatore originale (zkSNACKs) ha chiuso: per fare coinjoin bisogna scegliere un coordinatore di terze parti nelle impostazioni."
  - question: "Cosa sono gli UTXO e perché sono importanti per la privacy?"
    answer: "Gli UTXO (Unspent Transaction Output) sono le singole transazioni ricevute conservate nel wallet. Ogni volta che spendi Bitcoin, il resto generato è ricollegabile al tuo indirizzo precedente, compromettendo la privacy se non gestito correttamente."
  - question: "Come funziona il CoinJoin per proteggere la privacy delle transazioni?"
    answer: "Il CoinJoin combina gli input di più utenti in un'unica transazione, rendendo impossibile determinare quale output appartiene a quale partecipante. Funziona come una scatola nera che spezza il collegamento tra le vecchie e le nuove UTXO."
  - question: "Come si può usare Lightning Network per migliorare la privacy?"
    answer: "Puoi depositare i resti delle transazioni onchain sul tuo wallet Lightning uno alla volta tramite submarine swap, così da sembrare identità diverse sulla blockchain. Poi puoi rimandarli onchain tramite servizi come SwapMarket, preferibilmente via Tor."
  - question: "Perché non bisogna mai riutilizzare lo stesso indirizzo Bitcoin?"
    answer: "Ogni wallet Bitcoin deriva migliaia di indirizzi da un'unica chiave. Usare un indirizzo diverso per ogni transazione fa apparire le operazioni come provenienti da identità separate, impedendo l'analisi on-chain di collegare le transazioni alla stessa persona."
howto:
  name: "Come usare Bitcoin in modo più privato"
  description: "Procedura per proteggere privacy finanziaria con nodo personale, acquisto no-KYC, wallet adeguati, gestione UTXO, CoinJoin e Lightning."
  totalTime: "PT3H"
  supply:
    - "Wallet Bitcoin"
    - "Nodo Bitcoin o accesso a nodo fidato"
    - "Backup del seed"
  tool:
    - "Nodo Bitcoin"
    - "Wallet privacy-oriented"
    - "CoinJoin"
    - "Lightning Network"
  steps:
    - name: "Usare un nodo personale"
      text: "Verifica transazioni e saldi dal tuo nodo per non esporre indirizzi e IP a nodi di terzi."
      url: "/bitcoin#fare-un-nodo-bitcoin"
    - name: "Acquistare senza KYC quando possibile"
      text: "Valuta opzioni peer-to-peer e controlla sempre policy, limiti e rischi del metodo scelto."
      url: "/bitcoin#acquistare-bitcoin"
    - name: "Scegliere wallet adatti"
      text: "Usa wallet non custodial con Tor, coin control e buone pratiche di backup."
      url: "/bitcoin#i-wallet-bitcoin"
    - name: "Gestire UTXO e indirizzi"
      text: "Non riutilizzare indirizzi e separa UTXO con origini o livelli di privacy diversi."
      url: "/bitcoin#le-transazioni"
    - name: "Valutare CoinJoin e Lightning"
      text: "Usa CoinJoin e Lightning solo comprendendo fee, limiti, threat model e rischi operativi."
      url: "/bitcoin#il-coinjoin"
---


> **TL;DR**: In questa guida imparerai:
> - Come installare un nodo Bitcoin per non esporre i tuoi dati finanziari
> - Dove acquistare Bitcoin senza KYC in modo peer-to-peer
> - Come usare wallet privacy-oriented come Wasabi Wallet
> - Come ripulire i tuoi UTXO con CoinJoin e Lightning Network

## Sintesi

Per usare Bitcoin in modo più privato devi evitare KYC quando possibile, non riutilizzare indirizzi, usare un nodo personale, separare gli UTXO, fare attenzione al resto delle transazioni e valutare strumenti come CoinJoin, Lightning e Tor. Bitcoin non è anonimo: la blockchain è pubblica e permanente.

Ogni transazione Bitcoin che fai potrebbe rivelare il tuo saldo, la tua posizione e la tua identità a chiunque analizzi la blockchain. Senza le giuste precauzioni, usare Bitcoin non è molto diverso dall'usare un conto corrente trasparente. Questa guida ti accompagna dalle basi fino alle tecniche avanzate per usare Bitcoin proteggendo realmente la tua privacy finanziaria.

Partiamo quindi con una breve introduzione a Bitcoin, se siete utenti avanzati potete saltare questa prefazione andando direttamente al primo punto della guida.  

Questo progetto mi occupa, anche se con mio grande piacere, una buona fetta del mio tempo, buona lettura!

  
## Prefazione

Bitcoin non è facile da spiegare. Non esiste un paragrafo in grado di trasmettere tutte le sue proprietà cruciali. Ogni breve spiegazione è fuorviante in qualche modo.  
Questo in parte perché nulla come Bitcoin è mai esistito prima, quindi non c’è nulla con cui le persone lo paragonino. I confronti vengono effettuati automaticamente per aiutare a comprendere i concetti, ma sono imprecisi e portano a conclusioni errate.  
  
Quindi come semplificare bitcoin?  
Possiamo provare a spiegarlo identificandolo in un protocollo informatico che ognuno di noi può installare sul proprio computer a casa, come un qualsiasi programma, partecipando così alla rete che è decentralizzata (non c'è un server centrale che controlla bitcoin ma ognuno di noi partecipa attivamente alla rete come in una sorta di democrazia diretta). 

Utilizzando questo software possiamo inviare, ricevere e conservare bitcoin, che sono la moneta che si sposta su questo protocollo, ogni volta che effettuiamo una transazione ogni persona che partecipa al protocollo se la annota e la salva in un file chiamato blockchain, una sorta di 'libro mastro' uguale per ogni persona al quale tutti aggiungono le proprie transazioni quando effettuate.  
  

### Fonti e raccolte di guide per entrare nel mondo Bitcoin

Per capire meglio il funzionamento generale di Bitcoin vi consiglio un paio di fonti in cui potete ottenere tutte le informazioni per cominciare a capire meglio questa tecnologia, tanto complicata da comprendere quanto facile da utilizzare:

*   [Cose da sapere](https://bitcoin.org/it/da-sapere) (dal sito bitcoin.org possiamo guardare alcune delle caratteristiche di Bitcoin)
*   [GitHub di MirSerena](https://github.com/mirserena/risorsebitcoin/) (Questa ragazza ha fatto una raccolta di fonti scritte, audio e video in italiano divise per argomento, partendo da quelle per chi inizia: dateci assolutamente un occhio!)
*   [Insieme di video su bitcoin in italiano](https://pindol.medium.com/premessa-1e5254a52475) (raccolta di tutti, o quasi, i video più interessanti su Bitcoin in italiano, dall'ABC fino ad argomenti più complessi)
  

## Fare un nodo Bitcoin

Il primo argomento di vitale importanza da affrontare è quello dei Full node ([?](https://cryptonomist.ch/2021/07/04/cosa-sono-i-nodi-di-bitcoin/)), esistono diversi modi di implementarli più o meno facili ([Guida di Fillippone](https://github.com/Fillippone/NodoBitcoinforDummies), [Usando RaspiBlitz](https://github.com/raspiblitz/raspiblitz), tramite [Umbrel](https://umbrel.com/)) o scaricando [Bitcoin Core](https://bitcoincore.org/en/download/) sul proprio pc. Quali sono i vantaggi di avere un nodo Bitcoin? In cosa e come migliora la nostra privacy?  
  
Avere un nodo Bitcoin ci permette di partecipare attivamente alla rete ma anche di non dover chiedere a nodi sconosciuti casuali nel network informazioni riguardanti il nostro wallet (senza un nodo andremmo a rivelare di quali indirizzi siamo proprietari, le quantità di bitcoin presenti in ogni indirizzo, l'indirizzo IP e quindi anche la nostra localizzazione).  
  
Per raggiungere l'indipendenza finanziaria completa e partecipare al network è fondamentale avere un nodo bitcoin, in caso non potessimo averne uno per varie motivazioni ci sono wallet (prossimo argomento trattato), che ci permettono per lo meno di arginare parzialmente i problemi lato privacy.

## Acquistare Bitcoin senza KYC {#acquistare-bitcoin}

Esistono vari modi per acquistare Bitcoin proteggendo la vostra privacy, ognuno con i propri pro e contro,  
ovviamente eviteremo exchange centralizzati e servizi KYC, lasciare i propri documenti ad enti terzi non è mai una buona idea (vorrebbe dire esporre totalmente i nostri dati ad un ente terzo il quale potrà eventualmente vendere i nostri dati al miglior offerente o essere hackerato).  
  
**Nota 2026:** questo è uno dei capitoli che cambia più velocemente. Policy, limiti, bonifici accettati e requisiti KYC possono cambiare in pochi mesi. Le soluzioni P2P restano le più stabili lato privacy; i servizi centralizzati vanno invece ricontrollati prima di usarli. La panoramica completa e aggiornata dei metodi la trovate nella guida [Comprare Bitcoin senza KYC](/no-kyc).

Ecco i quattro servizi che preferisco per l'acquisto di Bitcoin:  

*   [Bisq](https://bisq.network/) è un software open-source che permette l'acquisto, la vendita e lo scambio di bitcoin ed altre criptovalute in modo Peer to Peer, si connette automaticamente attraverso Tor ed implementa vari sistemi di sicurezza e protezione degli acquisti.  
      
    
    **PRO**
    
    *   Totalmente decentralizzato e P2P
    *   Buona liquidità per gli scambi
    *   Molti metodi di pagamento accettati
    *   Self-hosted in quanto crea un client locale connesso tramite Tor alla rete Bitcoin
    *   Non essendo web based non avete perdita di privacy attraverso cookie o fingerprinting
    
      
    
    **CONTRO**
    
    *   Molto complicato per una persona alle prime armi
    *   Richiede di mantenere una quantità di BTC su un hot wallet
    *   Dovete fare un piccolo deposito da mantenere come una sorta di "caparra"
    *   Supporta shitcoin
    *   Il 1° maggio 2026 un bug nel protocollo di Bisq 1 ha permesso di rubare circa 11,6 BTC a 10 utenti su scambi con altcoin (gli scambi in fiat non sono stati toccati e la falla è stata corretta): tenete sempre il software aggiornato
  
*   [Bitcoin Market](https://t.me/bitcoinIta_Market) è un gruppo Telegram italiano in cui effettuare acquisto e vendita di Bitcoin in modo P2P, la sicurezza è garantita da un sistema di regole, arbitri e sponsorizzazioni (in caso qualcuno scammi ha 2 persone che fanno da garante e pagano al posto suo). [Regole](https://gist.github.com/lucayepa/3bec3ba83fcc9a576aa79a7f16326be3).  
      
    
    **PRO**
    
    *   Totalmente P2P
    *   Supporta solo bitcoin
    *   Di facile utilizzo una volta capite le regole
    *   Non essendo web based non avete perdita di privacy attraverso cookie o fingerprinting
    *   community molto attiva e aperta
    
      
    
    **CONTRO**
    
    *   FEE non bassissime
    *   Non molto liquido
    *   Riponete un minimo di trust nella piattaforma Telegram
  
*   [RoboSats](https://learn.robosats.org/read/en/) è una piattaforma P2P tor-only focalizzata su scambi piccoli e medi tramite Lightning. Nel 2026 è una delle opzioni più interessanti per comprare senza KYC mantenendo un buon equilibrio tra privacy e semplicità. Trovate tutti i passaggi nella mia [guida a RoboSats](/robosats).  
      
    
    **PRO**
    
    *   Tor-only e no-KYC
    *   Ottima per piccoli trade e DCA manuale
    *   Identità usa e getta e escrow via Lightning
    *   Interfaccia molto più semplice rispetto a Bisq
    
      
    
    **CONTRO**
    
    *   Dipende dalla liquidità disponibile nella vostra valuta e metodo di pagamento
    *   Richiede familiarità con wallet Lightning e hold invoice
    *   Non è ideale per importi molto grandi
    
      
    
  
*   [Bitcoin Voucher Bot](https://t.me/BitcoinVoucherBot?start=8175836873) è nato come bot Telegram per comprare voucher bitcoin con un bonifico, ma oggi è diventato un [marketplace P2P](https://bitcoinvoucher.bot/) su Lightning: lo usate dal bot, dalla web app o via Tor, con un avatar pseudonimo e senza email né documenti. Entrambe le parti versano i sats via Lightning in un escrow multifirma su Liquid, con una cauzione del 10% che perde chi abbandona o prova a fare il furbo; il pagamento fiat (bonifico SEPA, Revolut e altri metodi) avviene direttamente tra voi, fuori dall'app.  
      
    
    **PRO**
    
    *   Di utilizzo molto facile
    *   Nessun documento, nessuna email
    *   Escrow automatico con cauzione: nessuno dei due può scappare con i soldi
    *   Raggiungibile anche via Tor
    *   Supporta Lightning
    
      
    
    **CONTRO**
    
    *   Ordini piccoli: da 10.000 a 500.000 sats ciascuno, almeno per ora
    *   L'escrow passa da Liquid, una sidechain federata: è un compromesso di fiducia in più
    *   Progetto in pieno sviluppo: limiti, commissioni e schermate possono cambiare da una versione all'altra
    
      
    

  
Mi sento di consigliare soprattutto le opzioni P2P sopra citate. Se cercate massima privacy, partite da Bisq o RoboSats; se invece puntate soprattutto alla semplicità, le community locali possono essere più immediate, ma richiedono più fiducia nella controparte.

{{< cta type="inline" title="Vuoi una guida completa sulla privacy Bitcoin?" text="Ho scritto una guida approfondita che ti accompagna passo passo nella protezione della tua privacy finanziaria con Bitcoin." url="https://shop.priorato.org" button="Scopri la Guida Privacy Bitcoin" icon="₿" >}}

## I migliori wallet Bitcoin per la privacy {#i-wallet-bitcoin}

Esistono diverse categorie di wallet, li divideremo per comodità nelle principali:

*   **wallet custodial** (assolutamente da evitare, not your keys not your coin)
*   **wallet non custodial** (quelli che andremo a selezionare nella guida)

che a loro volta si dividono in:

*   **wallet desktop** (i migliori per l'HODL e la custodia dei propri bitcoin)
*   **wallet mobile** (meglio usarli come "il portafoglio con cui andate in giro e non come il conto corrente che conserva tutti i vostri risparmi")

Possiamo notare come il wallet che il più possibile si adatti alle nostre esigenze debba essere obbligatoriamente **non custodial** e desktop, possibilmente usato in combinazione con un [hardware wallet](/hardware-wallet).  
  
Il programma che meglio si adatta alle nostre esigenze privacy oriented è sicuramente [Wasabi wallet](https://wasabiwallet.io/) ([Onion link](http://wasabiukrxmkdgve5kynjztuovbg43uxcbcxn6y2okcrsg7gb6jdmbad.onion)). Se siete utenti un pochino più esperti e sapete collegare un wallet al vostro nodo potete usare anche molti altri wallet famosi come Sparrow, Electrum, ecc.  
  
Le principali features privacy di wasabi sono:  
  

*   Protezione contro il tracciamento degli indirizzi: Wasabi usa filtri client-side e altre tecniche per non dover interrogare un server esterno rivelando banalmente tutti i vostri address.
  
*   Connessione automatica sempre e solo attraverso TOR che è direttamente incluso all'interno del software stesso.
  
*   Indirizzi usa e getta automatici e descrizione degli indirizzi (come spiegheremo nella prossima sezione, per avere una buona privacy è assolutamente obbligatorio usare gli indirizzi sempre e solo una volta, Wasabi wallet automaticamente quando andremo nella sezione 'Ricevi' ci mostrerà un indirizzo nuovo e mai usato con anche una piccola sezione chiamata 'Label' in cui potremo dare una sorta di etichetta all'indirizzo in modo da ricordarci per cosa abbiamo usato o a chi abbiamo inviato quella transazione).

Parlando invece di wallet mobile, una buona alternativa onchain è:  

*   [BlueWallet](https://bluewallet.io/)

Per un uso che protegga davvero la vostra privacy conviene collegarlo a un full node vostro o di una persona fidata; in mancanza di esso il wallet si connetterà a infrastrutture di terzi, cosa che vogliamo assolutamente evitare. In caso vogliate usarlo, collegatevi al vostro nodo e usate Tor dove possibile.

## Le transazioni: UTXO e resto {#le-transazioni}

Il primo consiglio che posso darvi quando effettuate transazioni è quello di aumentare le euristiche coinvolte e fare il possibile per confondere un possibile ente che analizza la blockchain:  
non inserite output di una transazione ovvi e con resti minuscoli (esempio: evitate di inviare una transazione da 0.1 BTC, preferite cifre meno 'umane' come per esempio 0.10127644), variate gli orari di invio delle TX e cambiate le impostazioni della transazione stessa spesso (come per esempio usate a volte la funzione [RBF](https://bitbo.io/glossary/rbf/) e a volte no), in questo modo eviterete il fingerprinting.  
  
Le transazioni bitcoin sono basate sugli **UTXO** (Unspent Transaction Output), la comprensione di quest'ultimi è **fondamentale** per una buona privacy:  
I wallet non sono dei contenitori che hanno all'interno semplicemente i vostri bitcoin (come un normale portafoglio con le banconote), ma contengono le vostre monete divise per ogni singola transazione ricevuta (UTXO) ovvero separa metaforicamente il portafoglio in piccole tasche ed ognuna di queste contiene una transazione che avete ricevuto in passato; quando andremo ad inviare i nostri bitcoin, il wallet, o noi manualmente, potremo spendere una (o più in caso non bastino) vecchia transazione ricevuta ed in caso questa sia maggiore dell'importo che vogliamo inviare riceveremo un resto, spieghiamo meglio questa meccanica attraverso questa immagine:  
  

 ![Schema UTXO e transazioni](tx.webp)

Alice vorrebbe inviare 4 btc a Bob e possiede 3 UTXO: 1 btc, 2 btc e 5 btc; il miglior modo che ha Alice per pagare Bob è usare il suo UTXO da 5 btc, che però eccede la quantità che Alice vorrebbe inviare, automaticamente il wallet e il protocollo Bitcoin gestiscono la cosa inviando i 5 btc a Bob, ma immediatamente 1 btc torna indietro come resto, in modo che Bob riceva la quantità corretta di btc e Alice ottenga indietro la parte in eccesso.  
  

Il resto di una transazione bitcoin viene accreditato su un altro indirizzo appartenente sempre al nostro wallet, infatti, per chi non lo sapesse, i Wallet bitcoin derivano da un'unica chiave centinaia di migliaia di indirizzi, in questo modo ognuno di noi con un solo portafoglio può sempre usare per ogni transazione un indirizzo diverso, questa cosa è **ESTREMAMENTE IMPORTANTE E FONDAMENTALE** in quanto ci fa apparire a livello di analisi on-chain come identità separate (i vari address pur appartenendo allo stesso wallet non sono ricollegabili alla stessa identità analizzando la blockchain).  
  
Il resto di una transazione (La parte di un UTXO che ci viene rimandata indietro nell'immagine precedente) è una sorta di 'Scoria tossica' per la nostra privacy in quanto è direttamente ricollegabile utilizzando l'analisi della blockchain al nostro precedente indirizzo da cui era partita la transazione e permette ad un utente malevolo esterno di analizzare lo storico delle transazioni passate e future che coinvolgeranno questo resto, collegandole ad un'unica identità.  
  
Come fare quindi per 'ripulire' questi resti? Ci sono due modi principali e li analizzeremo a breve nelle sezioni successive della guida.

## Il CoinJoin {#il-coinjoin}

In sostanza, un CoinJoin comporta la combinazione di input da diversi utenti in una singola transazione. Prima di spiegare il come (e il perché), diamo un'occhiata alla struttura di una transazione normale. Le transazioni Bitcoin sono costituite da input e output. Quando un utente vuole effettuare una transazione, prende i suoi UTXO come input, specifica gli output e firma gli input. È importante sottolineare che ciascun input viene firmato in modo indipendente, e gli utenti possono impostare output multipli (destinati a diversi indirizzi).  
  

![Grafico esempio analisi transazioni](tx-analysis.png)

  
  
Se analizziamo una transazione composta da quattro input (0,2 BTC ciascuno) e due output (0,7 BTC e 0,09 BTC), possiamo fare alcune supposizioni. La prima è che stiamo guardando lo svolgimento di un pagamento: il mittente sta inviando uno degli output a qualcuno, e restituendo il resto a sé stesso. Dato che ha usato quattro input, l'output più grande è probabilmente per il ricevente. Nota che mancano 0,01 BTC negli output, corrispondenti alla commissione pagata ai miner. È anche possibile che il mittente voglia creare una UTXO grande riunendo diverse più piccole, quindi consolida gli input più piccoli per ottenere il risultato desiderato di 0,7 BTC. Un'altra supposizione che possiamo fare si basa sul fatto che ogni input viene firmato in modo indipendente. Questa transazione potrebbe avere fino a quattro partecipanti diversi che firmano gli input, e qui troviamo il principio che rende efficaci i CoinJoin.  
  

### Come funziona il coinjoin

L'idea è che più parti si coordinano per creare una transazione, fornendo ciascuna gli input e gli output desiderati. Dato che tutti gli input vengono combinati, diventa impossibile dire con certezza quale output appartiene a quale utente. Considera il diagramma riportato sotto:  
  
  

![Grafico esempio coinjoin](coinjoin-example.png)

  
  
Qui, abbiamo quattro partecipanti che vogliono spezzare il collegamento tra transazioni. Si coordinano tra loro (o tramite un coordinatore dedicato) per annunciare gli input e gli output che vogliono includere.  
  
Il coordinatore prenderà tutte le informazioni, le userà per creare una transazione, e farà firmare ogni partecipante prima di trasmetterla al network. Quando gli utenti hanno firmato, la transazione non può essere modificata senza diventare invalida. Quindi, non c'è il rischio che il coordinatore scappi con i soldi.  
  
La transazione funziona come una sorta di scatola nera per mischiare monete. Ricorda che di fatto distruggiamo UTXO per crearne di nuove. L'unico collegamento tra le vecchie e le nuove UTXO che abbiamo è la transazione stessa, ma, ovviamente, non possiamo distinguere tra i partecipanti. Nella migliore delle ipotesi, possiamo dire che un partecipante ha fornito uno degli input e potrebbe forse essere il nuovo proprietario di un risultante output. Ma anche questo non è affatto garantito. Chi può dire, analizzando la transazione descritta sopra, che ci sono quattro partecipanti? Si tratta di una persona che invia i propri fondi a quattro suoi indirizzi? Due persone che effettuano due acquisti separati e restituiscono 0,2 BTC ciascuno nei propri indirizzi? Quattro persone che inviano a nuovi partecipanti, o rinviano indietro a sé stessi? Non possiamo esserne sicuri.  
  
  

![Transazione coinjoin vista da un block explorer](coinjoin1-2.webp)

> Come appare un coinjoin visto da un block explorer (blockstream)

Possiamo sfruttare quindi il coinjoin (già integrato all'interno del wallet consigliato precedentemente) per andare a ripulire tutti i nostri resti. Attenzione però: il 1° giugno 2024 zkSNACKs, l'azienda che gestiva il coordinatore predefinito di Wasabi, ha chiuso il servizio. Il wallet funziona ancora ed è mantenuto, ma per fare coinjoin dovete scegliere un coordinatore di terze parti e inserirne l'indirizzo nelle impostazioni (Coordinator URI). In alternativa potete usare [JoinMarket](/joinmarket), che non dipende da nessun coordinatore centrale. Se comunque non riuscissimo a usare il coinjoin per il nostro caso specifico, possiamo provare a ri-guadagnare privacy utilizzando Lightning Network (da ora abbreviato in LN) come spiegato nella prossima sezione.  

## Lightning Network per la privacy {#lightning-network}

In questo paragrafo non andremo direttamente a spiegare cosa è e come funziona LN in quanto sarebbe davvero troppo lungo e complicato, analizzeremo invece come utilizzarlo praticamente per migliorare la nostra privacy.  
  
L'ideale sarebbe avere un nodo LN, in caso questo non sia possibile potremo usare un wallet compatibile con LN, ecco una piccola selezione di quelli che ritengo migliori:

*   [Phoenix](https://phoenix.acinq.co/) probabilmente il miglior wallet pronto all'uso per quanto riguarda la privacy, il grosso 'contro' è l'alto costo che si trattiene l'azienda che lo ha creato come fee di utilizzo (vedi le [fee di Phoenix](https://phoenix.acinq.co/faq#what-are-the-fees)).
*   La vecchia app di **Breez**, che consigliavo qui, è uscita dagli store. Se ci avete ancora dei fondi, Breez ha pubblicato un [tool di recupero](https://github.com/breez/breez-mobile-recovery) (ancora sperimentale) che ripristina il backup da Google Drive, iCloud o file e sposta i sats su un indirizzo Bitcoin.

Per guadagnare un minimo di privacy sui nostri resti accumulati nei nostri indirizzi possiamo depositarli sul nostro wallet LN con delle transazioni onchain  
  
**!ATTENZIONE!** È fondamentale che prima di tutto usiate tor o vpn quando utilizzate il wallet LN, inoltre inviate i resti uno alla volta, in modo da non collegare tutti i vari resti alla vostra identità (quando depositate fondi sul wallet LN con una transazione onchain il wallet utilizzerà i submarine swap e vi genererà un indirizzo diverso per ogni transazione di deposito, inviando un resto alla volta sembrerete identità diverse sulla blockchain).  
  
Una volta ricevuti i vari fondi sul wallet possiamo ri-mandarli on chain tramite siti come [SwapMarket](https://swapmarket.github.io/) (un mercato di provider di swap compatibili con Boltz, sempre non custodial) sempre in piccole transazioni diverse e sempre con importi che non sembrino umani (come spiegato prima).

## Conclusione

Riassumendo la guida possiamo ripassare i punti fondamentali:  
Se possibile facciamo girare un full node BTC e LN in casa nostra ed utilizziamo Wasabi come nostro wallet desktop, i mobile wallet se potete evitateli o per lo meno teneteli scollegati a livello di transazioni blockchain dal vostro portafoglio di HODL, usate sempre Tor (Wasabi lo integra automaticamente) e state attenti a come effettuate le transazioni, ogni indirizzo va usato una volta sola, effettuate transazioni diverse tra loro che non sembrino 'umane' ed inoltre fate il possibile per evitare resti, in caso non ci riusciate ripuliteli con coinjoin o LN.  
  
Spero che la guida vi sia piaciuta e che vi abbia aiutato!

{{< cta type="bottom" title="Proteggi privacy digitale e finanziaria insieme" text="Con il bundle scontato ottieni sia la Guida Privacy Digitale che la Guida Privacy Bitcoin ad un prezzo ridotto." url="https://shop.priorato.org" button="Scopri il Bundle Scontato" icon="🎯" >}}

---

## Guide Correlate

- **[Come Usare JoinMarket per Fare CoinJoin](/joinmarket)**: Approfondisci il coinjoin con il software più potente e personalizzabile
- **[Come Utilizzare RoboSats](/robosats)**: Acquista e vendi Bitcoin P2P senza KYC in modo anonimo
- **[Generare un Seed Bitcoin con i Dadi](/seed)**: Crea le tue chiavi private in modo veramente casuale e sicuro
- **[Come Creare un Threat Model](/threat-model)**: Definisci il tuo modello di minaccia prima di proteggere i tuoi bitcoin
