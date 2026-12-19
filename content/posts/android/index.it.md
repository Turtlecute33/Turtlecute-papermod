---
title: "De-Google Android: Guida Completa alla Privacy senza Google"
description: "Come de-googlare Android passo passo: GrapheneOS o LineageOS, store e app open source, Shelter, Tor e permessi per un telefono privato senza Google."
summary: "Come de-googlare Android passo passo: GrapheneOS o LineageOS, store e app open source, Shelter, Tor e permessi per un telefono privato senza Google."
keywords: ["android privacy", "privacy ita", "android privacy italiano", "degoogle", "degoogle android", "android senza google", "app open source android", "privacy phone", "graphene os", "graphene os italiano", "graphene os ita", "degoogle italiano"]
author: "Turtlecute"
date: 2026-03-04
lastmod: 2026-12-19
weight: 1
url: /android
aliases: ["/android.html"]
images: ["/android/cover.webp"]
series: ["Privacy Digitale"]
topics: ["android"]
cover:
  image: "cover.webp"
  relative: true
faq:
  - question: "Cos'è un telefono de-googled e perché dovrei usarlo?"
    answer: "Un telefono de-googled è un dispositivo Android da cui sono stati rimossi i servizi Google. Questo impedisce a Google e ad aziende terze di raccogliere silenziosamente i tuoi dati personali come posizione, contatti e ricerche."
  - question: "Quale sistema operativo Android è il migliore per la privacy?"
    answer: "GrapheneOS resta la scelta migliore sui Pixel supportati. Se il tuo dispositivo non è compatibile, una ROM come LineageOS può essere utile per ridurre la dipendenza da Google, ma non offre lo stesso livello di hardening, verified boot e sicurezza hardware."
  - question: "Come posso installare app senza il Google Play Store?"
    answer: "Puoi usare Obtainium per seguire direttamente le release ufficiali delle app, Droid-ify per il software open source e, su GrapheneOS, il Play Store sandboxed quando serve davvero. Aurora Store oggi è più fragile e va considerato solo come soluzione di ripiego."
  - question: "Google bloccherà le app installate fuori dal Play Store?"
    answer: "Sui telefoni Android certificati da Google la verifica degli sviluppatori è attiva da settembre 2026 in Brasile, Indonesia, Singapore e Thailandia e da gennaio 2027 si estende gradualmente a tutti i paesi e a tutte le fonti di installazione. Le app di sviluppatori non registrati restano installabili attivando nelle opzioni sviluppatore l'impostazione per le app da sviluppatori non verificati ('Allow apps from unverified developers'), con un'attesa di 24 ore la prima volta. GrapheneOS non è certificato da Google, quindi non è interessato."
  - question: "A cosa serve Shelter e come funziona?"
    answer: "Shelter crea un profilo di lavoro isolato sul telefono, permettendo di separare le app fidate da quelle traccianti come social e app bancarie. I due profili funzionano in parallelo ma non condividono dati tra loro."
  - question: "Come posso far passare tutto il traffico del telefono sotto Tor?"
    answer: "Installa Invizible Pro da F-Droid, attiva la modalità VPN e nelle impostazioni di rete abilita 'VPN sempre attiva' e 'blocca connessioni senza VPN'. In questo modo tutto il traffico sarà instradato attraverso Tor."
  - question: "Quali permessi delle app dovrei disabilitare per proteggere la privacy?"
    answer: "Rimuovi tutti i permessi non essenziali, in particolare geolocalizzazione, fotocamera e microfono. Disabilita anche l'accesso a internet per le app che non lo necessitano, come tastiere, calcolatrici e file manager."
  - question: "Ho bisogno di una VPN se uso già Tor con Invizible Pro?"
    answer: "Nel profilo principale con Tor non serve una VPN aggiuntiva. Nel profilo di lavoro con app traccianti, una VPN come Mullvad o Proton può proteggere il traffico dal tuo ISP e filtrare pubblicità e tracker."
howto:
  name: "Come configurare Android per privacy e de-googling"
  description: "Procedura per scegliere il sistema operativo, installare app privacy-friendly, isolare profili, gestire permessi e proteggere il traffico Android."
  totalTime: "PT2H"
  supply:
    - "Telefono Android aggiornato"
    - "Backup dei dati"
  tool:
    - "GrapheneOS"
    - "Shelter"
    - "Obtainium"
    - "Droid-ify"
    - "Invizible Pro"
  steps:
    - name: "Scegliere il sistema operativo"
      text: "Preferisci GrapheneOS su Pixel supportato, oppure valuta Android stock aggiornato o ROM alternative con trade-off chiari."
      url: "/android#sistema-operativo"
    - name: "Configurare il sistema"
      text: "Riduci servizi non necessari, aggiorna il telefono e limita impostazioni invasive."
      url: "/android#modifica-e-setup-del-sistema"
    - name: "Scegliere store e app"
      text: "Installa app da fonti verificabili come Obtainium, Droid-ify o Play Store sandboxed quando serve."
      url: "/android#store-per-il-download-delle-app"
    - name: "Isolare app traccianti"
      text: "Usa Shelter o profili utente per separare app bancarie, social e servizi più invasivi."
      url: "/android#shelter"
    - name: "Gestire permessi e rete"
      text: "Rimuovi permessi non essenziali e proteggi il traffico con Tor o VPN in base al profilo."
      url: "/android#gestione-dei-permessi-delle-app"
---


> **TL;DR**: In questa guida imparerai:
> - Come scegliere tra GrapheneOS, Android stock ben configurato e ROM alternative
> - Quali app privacy-friendly usare per sostituire i servizi Google
> - Come isolare le app traccianti con Shelter e proteggere il traffico dati con Tor
> - Come gestire permessi, VPN e cloud in modo sicuro

## Sintesi

Per rendere Android più privato conviene usare GrapheneOS su Pixel supportato quando possibile, installare meno app, limitare permessi e accesso a internet, separare le app traccianti in profili isolati e scegliere store verificabili. Il de-googling migliora la privacy, ma non sostituisce aggiornamenti, verified boot e buone abitudini operative.

Il tuo smartphone sa tutto di te: dove vai, con chi parli, cosa cerchi. Ogni giorno, le app installate sul tuo Android inviano silenziosamente i tuoi dati personali a Google e a decine di aziende terze. Questa guida ti mostra come riprendere il controllo del tuo telefono, eliminando la dipendenza da Google e costruendo un ambiente mobile realmente privato, senza sacrificare la comodità d'uso quotidiana.

La guida è aperta a miglioramenti e consigli, descriverò la configurazione che trovo con il miglior rapporto usabilità/privacy, nel tempo amplierò le varie sezioni introducendo anche varie alternative per chi magari non si trova bene con una determinata applicazione o servizio. Se volete darmi consigli o contribuire alla guida, potete effettuare una pull request su [GitHub](https://github.com/Turtlecute33/Turtlecute-papermod).

Questa guida parla di Android in generale, ne ho scritta anche una specifica per GrapheneOS, potete trovarla [qui](/graphene/), se siete interessati ad acquistare dispositivi con set-up di privacy su misura contattatemi su [Telegram](https://t.me/turtlecute33)
  

## Quale sistema operativo scegliere {#sistema-operativo}

Nel 2026 la gerarchia pratica, se vi interessa davvero il rapporto privacy/sicurezza, è questa: **GrapheneOS su Pixel supportato** (a inizio 2027 è previsto anche il supporto al Motorola Signature 27) > **Android stock recente e ben configurato** > **ROM alternative con bootloader sbloccato**. LineageOS, CalyxOS e progetti simili possono essere utili per compatibilità, controllo e riduzione dei servizi Google, ma non vanno considerati equivalenti a GrapheneOS sul piano dell'hardening o delle garanzie di sicurezza hardware.

Se possibile consiglio quindi di usare GrapheneOS. Se il vostro dispositivo non è supportato, LineageOS può comunque avere senso, ma dovete accettare trade-off più marcati su verified boot, patch tempestive e protezioni contro gli attacchi fisici.

Questa guida è stata pensata e studiata per offrire un ottimo bilanciamento tra sicurezza e privacy nell'utilizzo del proprio telefono, procedure come il rooting e lo sblocco del bootloader riducono notevolmente la sicurezza del dispositivo e sono per questo fortemente sconsigliate.

Per semplificare i passi per l’installazione di Lineage facciamo un brevissimo riassunto:

1.  Sbloccare il bootloader
2.  Flashare una recovery
3.  Flashare [Lineage OS](https://lineageos.org/)
4.  Se possibile sul vostro dispositivo ri-bloccare il bootloader

Attenzione: la versione base senza Google apps è preferibile per la privacy, ma nel 2026 conviene valutare con lucidità i trade-off. `microG` migliora la compatibilità, ma resta un compromesso. Su GrapheneOS, se vi servono davvero le app che dipendono da Google, è generalmente più solido usare i **sandboxed Google Play Services** nel profilo in cui vi servono, invece di inseguire soluzioni parziali ovunque.
  

A questo punto ci troveremo con un sistema operativo fresco e appena installato!

## Modifica e setup del sistema

Per avere un dispositivo privacy-oriented cominceremo con il modificare i vari settings del sistema operativo, elenchiamo le principali impostazioni ed accorgimenti, anche se questi possono cambiare da dispositivo a dispositivo:

*   Disabilitare bluetooth e posizione ogni volta che non vengono utilizzati
*   Attivare la privacy nel blocco schermo e un metodo di protezione del dispositivo (pin e notifiche nascoste con telefono bloccato)
*   Disabilitare tutti i dati telemetrici
*   Abilitare se disattivata la criptazione del dispositivo
*   Disabilitare i backup
*   Rifiutare ogni volta, se possibile, la condivisione di dati di telemetria e crash in tutte le app installate
*   Ricordarci di disattivare il debug USB ogni volta che lo utilizziamo (disabilitato di default), in quanto espone a grossi rischi di sicurezza

Gestiremo in seguito i permessi delle applicazioni.
  

## Store alternativi al Play Store {#store-per-il-download-delle-app}

Essendo ora separati dal mondo Google dovremo trovare altri store da cui scaricare le applicazioni, le alternative principali sono:

*   [Obtainium](https://obtainium.imranr.dev/): è un app updater più che uno store, ha un comportamento simile ai package manager di Linux. Ottima sicurezza e privacy, permette di scaricare e aggiornare le app direttamente dalle varie release su GitHub o repository F-Droid.
*   [Droid-ify](https://f-droid.org/packages/com.looker.droidify/): client alternativo per F-Droid con una grafica più curata e alcune funzioni aggiuntive. Uno store di applicazioni open-source e molto ben fatto anche se con qualche trade-off di sicurezza.
*   Su **GrapheneOS**, quando vi servono app proprietarie o dipendenti da Google, il metodo più robusto resta il **Play Store sandboxed** installato dal GrapheneOS App Store.
*   [Aurora Store](https://f-droid.org/packages/com.aurora.store/): può ancora essere utile come soluzione di emergenza, ma oggi è meno affidabile rispetto al passato e gli account condivisi anonimi falliscono spesso o vengono limitati.

Occhi aperti se restate su Android stock: Google sta introducendo la **verifica degli sviluppatori** sui telefoni Android certificati. È attiva da settembre 2026 in Brasile, Indonesia, Singapore e Thailandia e da gennaio 2027 si estenderà gradualmente a tutti i paesi e a tutte le fonti di installazione, quindi anche agli APK scaricati da Obtainium o Droid-ify. Le app di sviluppatori non registrati si potranno ancora installare attivando nelle opzioni sviluppatore l'impostazione per le app da sviluppatori non verificati (_Allow apps from unverified developers_), con un'attesa di sicurezza di 24 ore la prima volta. GrapheneOS non è un sistema certificato da Google e questa regola non lo riguarda.

  

## Shelter: isolare le app traccianti {#shelter}

![Schermata dell'app Shelter](shelter.webp)

⚠️ Questo passaggio è opzionale, serve principalmente se siete interessati a creare diversi "contenitori" sul vostro telefono isolati tra di loro. Utilizzare Shelter ha vantaggi e svantaggi e va fatto solo se vi servono davvero i profili di lavoro. Su Android 15+ esiste anche **Private Space**, che per molti casi d'uso è più semplice; su GrapheneOS i **profili utente secondari** restano invece la soluzione più forte per compartimentalizzare.

Ora che abbiamo gli store configurati possiamo procedere al download di [Shelter](https://f-droid.org/packages/net.typeblog.shelter/). L'ultima versione stabile su F-Droid risale a dicembre 2023, ma il progetto è ancora vivo: a settembre 2026 lo sviluppatore ha annunciato che Shelter verrà rinnovato.

Shelter è un'applicazione open source che ci permette di creare un work profile, ovvero un secondo profilo nel telefono che funziona contemporaneamente al primo ma in modo isolato e indipendente  
  
Immaginate un tavolo (il nostro sistema operativo) su cui poggiano due scatole chiuse e sigillate (i nostri due profili), queste due sono completamente indipendenti e separate, ma usano una base comune. Se l'OS del nostro telefono è il primo ad essere sporco e pieno di app traccianti come i Google Play Services, l'utilizzo di Shelter diventa in buona parte inutile. Nel caso in cui non vogliate cambiare ROM, usate almeno questo [Android Debloater](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) che vi permette di disabilitare in pochi e semplici tap le principali app tossiche per la privacy incluse nei maggiori sistemi operativi di default (ATTENZIONE disabilitate le app, non disinstallatele, o rischierete di corrompere il sistema se avete il telefono criptato).  
  
Una volta aperto Shelter si aprirà un menu di configurazione del profilo di lavoro, una volta attivato accederemo all'interfaccia dell'app, che è divisa in 2 sezioni:  

*   **Main**: il profilo principale in cui installeremo solo app open source o senza accesso ad internet.
*   **Shelter**: la sezione in cui isoleremo tutte le applicazioni malevole e traccianti come social, app bancarie o closed source.

I 2 profili sono perfettamente separati e vedremo le app installate in quello principale come normali icone; quelle installate nel profilo di lavoro invece presenteranno un piccolo badge che le distingue dalle altre, esse coesisteranno all'interno dello stesso launcher. Per installare le app nel profilo desiderato ci basterà usare uno di questi 3 metodi:  
  

*   Dall'app Shelter clonare un'app da un profilo ad un altro (o dai settings usare la funzione installa APK).
*   Scaricare le app da uno store installato in quel profilo (ad esempio Droid-ify/Obtainium nel profilo pulito e, se vi serve software proprietario, Play Store o Aurora nel profilo più "sporco").
*   Installare APK scaricati da internet (se possibile utilizzate sempre uno store di app, rende più facile e sicuro scaricare e aggiornare i vari software).

I due sistemi saranno isolati, cosa abbastanza scomoda per la gestione dei contatti, galleria, file, ecc.. in quanto ognuno avrà i suoi. Nelle impostazioni di Shelter è possibile attivare una funzione che permette di far parzialmente parlare i due sistemi per la condivisione dei file. Nonostante questo la gestione del tutto rimarrà un po' scomoda fino a quando non ci farete l'abitudine.

## Gestione del threat model tra i profili

Ora che abbiamo due sistemi completamente diversi e isolati, applicheremo un [threat model](/threat-model/) differente in entrambi. Nel primo (pulito ed open source) punteremo alla massima privacy facendo passare tutto il traffico dati attraverso Tor e DNScrypt, nel secondo (sporco e con elementi traccianti) invece punteremo a ridurre il più possibile il leak dei nostri dati, coscienti di utilizzare comunque applicazioni che probabilmente hanno già i nostri dati personali (andremo quindi a limitare il più possibile pubblicità e trackers).  
  
Come prima cosa ci concentriamo sul main profile e scarichiamo [Invizible Pro](https://f-droid.org/packages/pan.alexander.tordnscrypt.stable/), applicazione che reindirizza tutto il traffico sotto Tor e cripta i DNS.  

Una volta aperta l'applicazione dal menù in alto a destra con i 3 puntini attiviamo la modalità VPN. Rechiamoci quindi nelle impostazioni del telefono nella sezione **Rete → Avanzate/VPN → Invizible Pro**, qui attiviamo la modalità 'VPN sempre attiva' e 'blocca connessioni senza VPN', in questo modo tutto il traffico passerà attraverso Invizible ed eviteremo qualsiasi leak di dati.  
  
Ora che abbiamo impostato correttamente la rete andiamo a modificare alcune impostazioni all'interno di Invizible, nel corso del tempo queste impostazioni vengono occasionalmente spostate, date un'occhiata alle impostazioni dell'app e troverete comunque tutto:

*   In **DNSCrypt settings** abilitiamo require\_dnssec, nolog and nofilter, questo ci permetterà di usare sempre i migliori server DNS possibili.
*   Nella sezione **Fast Settings** abilitiamo 'avvia DNSCrypt all'avvio' e 'avvia TOR all'avvio', in questo modo l'app partirà direttamente al boot in automatico.
*   Nelle impostazioni rechiamoci in **Common Settings** e abilitiamo tutte e 3 le protezioni della sezione **MITM attack detection**, queste proteggeranno il nostro dispositivo quando connessi a Wi-Fi pubblici.
*   Infine rechiamoci nella categoria **Firewall** e disabilitiamo l'accesso ad internet a tutte le applicazioni che non ne hanno bisogno (come per esempio la galleria, la tastiera, i giochi offline, ecc)

A questo punto il main profile è pronto per essere usato, ci possiamo ora dedicare al profilo di lavoro, quello con le applicazioni closed source.  

Qui possiamo adottare due diverse tecniche per la protezione dei dati:

*   Usare una VPN in caso cerchiamo protezione verso il nostro ISP (tramite essa possiamo anche filtrare pubblicità e tracker).
*   Usare NetGuard o qualche tipo di app come RethinkDNS o NextDNS per bloccare l'accesso ad internet alle applicazioni che non lo necessitano ed aggiungere il blocco delle pubblicità e trackers.

Tutte le opzioni sono valide, la decisione dipende principalmente dalla vostra volontà o meno di usare un servizio VPN. In caso vogliate approfondire l'argomento potete dare un occhio anticipatamente alla [sezione apposita.](#cloud)  

{{< cta type="inline" title="Preferisci un setup già pronto?" text="Se non vuoi fare tutto da solo, vendo telefoni con GrapheneOS e configurazione privacy personalizzata sulle tue esigenze." url="https://shop.priorato.org" button="Scopri i Privacy Phone" icon="📱" >}}

## App open source consigliate {#applicazioni}

Ora che abbiamo gli store e le reti ben configurate passiamo a scaricare alcune app fortemente consigliate:

*   [HeliBoard](https://github.com/HeliBorg/HeliBoard): tastiera Android open source esattamente uguale alla Gboard, usare una tastiera offline e che non comunica ciò che scrivete a server online è fondamentale per una buona sicurezza e privacy.
*   [Cromite](https://github.com/uazo/cromite): Un ottimo browser per la navigazione di tutti i giorni, altre alternative sono Brave o Vanadium (quest'ultimo è presente solo su graphene al momento). Se cercate alti livelli di sicurezza EVITATE i browser firefox, su mobile hanno varie funzioni mancanti e una superficie di attacco molto maggiore.
  

A questo punto possiamo procedere al download delle applicazioni facendo attenzione al profilo nel quale le installiamo:

  
*   [Aegis](https://f-droid.org/packages/com.beemdevelopment.aegis/): alternativa open source ed offline a Authy/Google Authenticator
*   [AntennaPod](https://f-droid.org/packages/de.danoeh.antennapod/): lettore di podcast totalmente open source, usa come fonte i principali lettori podcast esistenti
*   [Bitwarden](https://github.com/bitwarden/android/releases): miglior password manager, estremamente sicuro, consente anche il self-hosting
*   [LibreTorrent](https://f-droid.org/packages/org.proninyaroslav.libretorrent/): semplice, comodo e veloce client Torrent per Android
*   [LessPass](https://f-droid.org/packages/com.lesspass.android/): permette di generare password derivate dalla combinazione di sito + nome utente + una password fissa. Nota: il progetto non è più attivamente mantenuto e non permette di ruotare singole password; per la maggior parte degli utenti Bitwarden (sopra) è la scelta migliore
*   [Molly](https://molly.im/): una versione hardened e ripulita dal codice Google di Signal, potrebbe essere una buona idea registrarsi con una SIM comprata senza documenti se legale nel vostro stato
*   [Mercurygram](https://f-droid.org/packages/it.belloworld.mercurygram/): client Telegram open source e senza dipendenza dai Play Services (fork non ufficiale nato da Telegram FOSS, con notifiche tramite UnifiedPush), ma ricorda che **Telegram non offre E2EE di default** nelle chat normali. Per conversazioni sensibili meglio Signal/Molly o SimpleX
*   [PipePipe](https://github.com/InfinityLoop1308/PipePipe): client open source per YouTube (e anche BiliBili e NicoNico), tutti i video di YouTube ma senza Google!
*   [Nextcloud](https://f-droid.org/en/packages/com.nextcloud.client/): client per usare e syncare nextcloud, a mio parere il miglior software per farsi un server multimediale in casa
*   [OpenKeychain](https://f-droid.org/packages/org.sufficientlysecure.keychain/): app per gestire le nostre chiavi PGP o per integrarle nelle applicazioni di messaggistica/e-mail. Nota: non è più sviluppata attivamente, riceve solo correzioni di sicurezza e manutenzione di base
*   [SimpleLogin](https://f-droid.org/packages/io.simplelogin.android.fdroid/): una sorta di proxy e-mail anti-spam, crea delle e-mail esca con cui registrarvi ai siti che automaticamente girano le e-mail ad altri indirizzi da voi scelti, in questo modo non dovrete dare la vostra e-mail a siti esterni. Inoltre potete eliminare o sospendere le e-mail esca quando volete in modo da interrompere la ricezione delle e-mail sul vostro account principale
*   [Simple Crypto Widget](https://f-droid.org/packages/com.brentpanther.bitcoinwidget/): per avere i prezzi aggiornati della vostra criptoval...COFF COFF di Bitcoin sulla vostra home page
*   [Tor Browser](https://www.torproject.org/download/): browser Tor ufficiale con libreria Tor integrata, utile per navigare online senza rivelare l’indirizzo IP. Non garantisce anonimato perfetto, ma è uno degli strumenti più utili per navigare e usare i siti .onion
*   [Voice](https://f-droid.org/packages/de.ph1b.audiobook/): lettore offline e opensource di audiolibri

Per ulteriori applicazioni, browser e servizi privacy friendly consiglio di dare un occhio a [Privacy Guides](https://www.privacyguides.org/en/tools/) o cercare nelle varie categorie su Droid-ify.

## Client e provider email

Il discorso su quale sia il miglior client e provider email è lungo e complesso, in caso volessimo un servizio rapido e comodo ma in cui dobbiamo riporre fiducia consiglio [Proton Mail](https://github.com/ProtonMail/android-mail/releases), tra le varie soluzioni pronte all'uso è sicuramente tra quelle con miglior rapporto usabilità / privacy.
  
Un'opzione molto valida è quella di usare come client (quindi come app su cui riceviamo le mail) [Thunderbird](https://www.thunderbird.net/en-US/) e come provider (quindi come servizio email da collegare all'app) qualche gruppo/collettivo privacy friendly o anarchico come [Riseup](https://riseup.net/) o [Esiliati](https://esiliati.org/). Autistici/Inventati, storico collettivo italiano, ha invece chiuso tutti i suoi servizi a settembre 2026, quindi non è più un'opzione.
  
Molto interessante, all'interno delle impostazioni di Thunderbird, è l'opzione di auto-criptazione delle email: importando una chiave PGP da OpenKeychain (app sopra trattata), è possibile criptare automaticamente le email verso le persone che a loro volta hanno importato una chiave PGP. Se volete capire meglio come funzionano crittografia e protezione delle email, ho scritto una [guida sulla sicurezza email](/email-security/).

A questo punto della guida dovreste aver già installato tutte le vostre applicazioni personali e quelle da me indicate o consigliate, possiamo agire ora sui vari permessi. In caso installiate in futuro altre app, eseguite questa procedura anche per esse.

## Gestione dei permessi delle app

Come primo passo ci rechiamo nelle impostazioni del nostro telefono e andiamo nella sezione Applicazioni → Avanzate → Gestione permessi e qui rimuoviamo ogni permesso superfluo delle applicazioni (ad esempio un'app come WhatsApp ha bisogno dei nostri contatti se vogliamo trovarli, quindi per il corretto funzionamento della stessa conviene lasciarglielo, ma possiamo tranquillamente disabilitare l’accesso ai messaggi in quanto verrà usato solo la prima volta quando faremo il login per velocizzare il primo accesso, dopodiché se lasciato attivo concede a WhatsApp la possibilità di spiare tutti i nostri SMS).  
  
Prestiamo particolare attenzione ai permessi di geolocalizzazione, fotocamera e microfono.  
  
Quando un'app ci chiede un permesso che non è utile o siete consapevoli di usare saltuariamente, concedete il permesso ‘solo per questa volta', in modo che non ne abbia continuo accesso.  
  
Dopo aver modificato tutti i permessi andiamo anche a disabilitare l’accesso ad internet a tutte le applicazioni che non necessitano della rete (per esempio i vari file manager, calcolatrici, agende, note, tastiere, ecc). Possiamo farlo comodamente andando nelle informazioni di un'applicazione → Dati e rete → disabilitiamo ‘Accesso alla rete’.  
  
In caso vogliate essere ulteriormente certi del blocco di internet a queste app, potete usare servizi come i precedentemente trattati NetGuard e Invizible per bloccarle dietro un firewall. Non sottovalutate l’accesso ad internet delle app, molte, nonostante non ne abbiano bisogno per il loro funzionamento, lo usano di continuo per condividere nostri dati.

## Cloud

La migliore soluzione cloud sarebbe il self hosting con Nextcloud (a mio parere la miglior scelta). In caso ciò non sia possibile, oggi **Proton Drive** è diventato molto più maturo rispetto a qualche anno fa ed è la soluzione hosted che consiglierei più spesso. [Mega.nz](https://mega.nz/) può ancora avere senso se cercate comodità e spazio gratuito, ma non la considererei la prima scelta per un setup davvero privacy-oriented.

Se vogliamo invece una sicurezza aggiuntiva possiamo usare un cloud in combinazione con [Cryptomator](https://cryptomator.org/) (programma che cripta i file prima dell’upload in cloud).  
  
## VPN
Il discorso VPN invece è particolare, una VPN cripta il nostro traffico e lo fa passare attraverso un suo nodo mettendosi tra noi e il nostro ISP, dandoci maggiore privacy verso di esso ma obbligandoci a fidarci del servizio VPN stesso.  

Tutte le aziende in questo settore promettono privacy e politiche di no-logging, ma non è possibile verificare queste affermazioni. I servizi a mio parere più interessanti sono:

* Mullvad
* Proton
* IVPN
* [Self-host](/vpn/) 
* Offro il servizio di set-up di VPN custom e su misura, se interessati [contattatemi](https://t.me/turtlecute33)
  
## Conclusioni Finali

Seguendo questa guida avremo ridotto drasticamente la condivisione di dati personali, ciò non garantisce in nessun modo l’anonimato, ma aumenta decisamente la privacy e la sicurezza nell’utilizzo del dispositivo.  
  
Altri ottimi posti per rimanere aggiornati in ambito privacy e degoogle sono vari subreddit:

*   [DEGOOGLE](https://www.reddit.com/r/degoogle/)
*   [PRIVACYTOOLS](https://www.reddit.com/r/privacytools/)
*   [PRIVACY](https://www.reddit.com/r/privacy/)

> "Dire che la privacy è inutile perché non si ha nulla da nascondere è come dire che la libertà di parola è inutile perché non si ha nulla da dire".



{{< cta type="bottom" title="Vuoi proteggere anche la tua identità telefonica?" text="Con una SIM senza KYC puoi avere un numero anonimo, senza documenti. Perfetto per completare il tuo setup de-googled." url="https://shop.priorato.org" button="Scopri le SIM no-KYC" icon="🔒" >}}

---

## Guide Correlate

- **[La Guida Definitiva su GrapheneOS](/graphene)**: il miglior sistema operativo per la privacy mobile, analizzato in ogni dettaglio
- **[Come Creare un Threat Model](/threat-model)**: il primo passo per proteggere la tua privacy è definire le minacce
- **[VPN Self-Hosted con AdBlock](/vpn)**: crea la tua VPN personale con Wireguard e Pi-Hole per bloccare pubblicità e tracker
- **[Tutorial Nodo Tor](/tor)**: contribuisci alla rete Tor e naviga in modo anonimo
