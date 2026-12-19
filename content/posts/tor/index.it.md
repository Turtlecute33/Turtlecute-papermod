---
title: "Nodo Tor: Come Creare un Relay su VPS o in Casa"
description: "Come creare un nodo Tor (guard, middle, exit o bridge) su VPS o in casa: requisiti, installazione dal repository ufficiale, torrc, Nyx e Tor Metrics."
summary: "Come creare un nodo Tor (guard, middle, exit o bridge) su VPS o in casa: requisiti, installazione dal repository ufficiale, torrc, Nyx e Tor Metrics."
keywords: ["nodo tor", "tor relay", "come creare un nodo tor", "middle relay", "exit relay", "tor bridge", "torrc", "tor vps", "tor italiano", "guida tor"]
author: "Turtlecute"
date: 2026-01-07
lastmod: 2026-12-19
url: /tor
images: ["/tor/torino.webp"]
series: ["Sicurezza"]
topics: ["self-hosting"]
cover:
  image: "torino.webp"
  relative: true
faq:
  - question: "Cos'è un nodo Tor e a cosa serve?"
    answer: "Un nodo Tor è un server volontario che instrada il traffico della rete Tor attraverso strati di crittografia. Più nodi esistono, più la rete è veloce, sicura e resistente alla censura."
  - question: "Che differenza c'è tra guard, middle, exit relay e bridge?"
    answer: "Guard e middle relay sono il primo e il secondo nodo del circuito e non fanno uscire traffico verso Internet. L'exit relay è l'ultimo nodo: il traffico esce con il suo IP, quindi riceve le segnalazioni di abuso. Il bridge è un relay che non compare nella lista pubblica e aiuta chi vive in paesi dove Tor è bloccato."
  - question: "È meglio installare un nodo Tor in casa o su una VPS?"
    answer: "Un nodo casalingo offre maggiore controllo e decentralizzazione, ma espone il fatto che si gestisce un nodo Tor e alcuni servizi potrebbero bloccare il vostro IP: per questo da casa il Tor Project suggerisce un bridge. Una VPS offre più banda e facilità di configurazione, ma costa di più. Un exit relay va sempre su VPS: il Tor Project sconsiglia di farlo girare da casa."
  - question: "Quali sono i requisiti minimi per un nodo Tor?"
    answer: "Secondo il Tor Project un relay richiede almeno 10 Mbit/s di banda (16 consigliati) e 100 GB di traffico in uscita al mese, anche se è meglio averne 2 TB o più. Un middle relay sotto i 40 Mbit/s vuole almeno 512 MB di RAM (1 GB se più veloce), per un exit relay se ne consigliano almeno 1,5 GB. A un bridge basta almeno 1 Mbit/s."
  - question: "Come posso verificare che il mio nodo Tor funzioni correttamente?"
    answer: "Nei log (journalctl -xeu tor@default) deve comparire il messaggio che conferma che l'ORPort è raggiungibile dall'esterno. Dopo circa tre ore il relay compare su Relay Search di metrics.torproject.org, e con nyx potete seguirne le statistiche in tempo reale."
  - question: "Su quali sistemi operativi si può installare un nodo Tor?"
    answer: "Questa guida usa Debian e Ubuntu con il repository ufficiale del Tor Project, che supporta le architetture amd64 e arm64. Per gli altri sistemi operativi il Tor Project mette a disposizione guide specifiche."
  - question: "Come si configura la banda del nodo Tor?"
    answer: "Nel file /etc/tor/torrc si imposta la banda settimanale con il parametro AccountingMax. Ad esempio, con 1 TB mensile si può impostare 250 GB a settimana. Le unità accettate sono MB, GB e TB."
howto:
  name: "Come configurare un nodo Tor relay"
  description: "Procedura per valutare i rischi, scegliere il tipo di relay, installare Tor dal repository ufficiale, configurare il torrc e verificare che il relay sia visibile sulla rete."
  totalTime: "PT1H"
  supply:
    - "Server VPS o macchina locale"
    - "Connessione con banda stabile"
  tool:
    - "SSH"
    - "Tor"
    - "Nyx"
  steps:
    - name: "Valutare rischi e tipo di relay"
      text: "Decidi se usare una VPS o la rete di casa e scegli tra guard/middle relay, exit relay o bridge in base al tuo threat model."
      url: "/tor#set"
    - name: "Installare Tor"
      text: "Aggiungi il repository ufficiale del Tor Project, installa Tor e attiva gli aggiornamenti automatici."
      url: "/tor#app"
    - name: "Configurare torrc"
      text: "Imposta nickname, contatto, porte, banda e ruolo del relay nel file /etc/tor/torrc."
      url: "/tor#torrc"
    - name: "Verificare il funzionamento"
      text: "Riavvia Tor, controlla i log, monitora il relay con Nyx e cercalo su Tor Metrics dopo circa tre ore."
      url: "/tor#email"
    - name: "Mantenere il relay"
      text: "Tieni il sistema aggiornato, fai un backup delle chiavi del relay e attiva le notifiche di Tor Weather."
      url: "/tor#manutenzione"
---


> **TL;DR**: In questa guida imparerai:
> - Cos'è un nodo Tor e che differenza c'è tra guard, middle, exit relay e bridge
> - Come valutare i rischi tra nodo casalingo e VPS a noleggio
> - Come installare Tor dai pacchetti ufficiali del Tor Project e configurare il torrc
> - Come verificare e mantenere nel tempo il tuo relay

## Sintesi

Un nodo Tor è un server volontario che inoltra traffico nella rete Tor. Per contribuire in modo prudente conviene iniziare con un middle relay su VPS o macchina dedicata (oppure con un bridge, se avete solo la connessione di casa), configurare limiti di banda realistici, mantenere il sistema aggiornato e verificare il relay tramite log, Nyx e Tor Metrics.

La rete Tor è uno dei pilastri fondamentali della privacy online, usata da giornalisti, attivisti e chiunque voglia proteggersi dalla sorveglianza. Ma Tor funziona solo grazie ai volontari che mettono a disposizione i propri nodi. Più nodi esistono, più la rete è veloce, sicura e resistente alla censura. Questa guida ti mostra come contribuire attivamente alla rete Tor installando il tuo nodo relay in pochi passi.

Questa vuole essere una guida completa per lanciare un nodo a supporto
della rete Tor. Prima di iniziare spieghiamo in breve cos\'è questo
protocollo:

La rete Tor, acronimo di \"The Onion Router\", è una rete di
comunicazione anonima progettata per aumentare la privacy e la sicurezza
degli utenti su Internet. Il suo nome deriva dal concetto di \"onion\",
poiché il suo funzionamento si basa su diversi strati di crittografia,
simili agli strati di una cipolla.

Il principale obiettivo di Tor è rendere difficile il tracciamento delle
attività online degli utenti, proteggendo la loro identità e la loro
posizione. La rete funziona instradando il traffico Internet attraverso
una serie di server volontari, noti come \"nodi Tor\", gestiti da
volontari distribuiti in tutto il mondo. Ogni nodo Tor rimuove uno
strato di crittografia e conosce solo il nodo da cui riceve i dati e
quello a cui li passa: nessun nodo vede tutto il percorso, ed è per
questo che è difficile risalire all\'origine del traffico.

Grazie a questo approccio stratificato, Tor fornisce un grado
significativo di anonimato agli utenti, ma è importante notare che non
offre una sicurezza totale e può essere vulnerabile ad attacchi in alcuni
scenari. Nonostante ciò, la rete Tor è ampiamente utilizzata da
giornalisti, attivisti per i diritti umani e utenti che cercano di
preservare la loro privacy online.

Per ulteriori informazioni consiglio caldamente l'ascolto di questa
puntata:
[![Ascolta la puntata su Spotify](spotify.png)](https://open.spotify.com/episode/2pc9gy07lJkhajX83ZaVDy)
[![Ascolta la puntata su Apple Podcasts](apple.png)](https://podcasts.apple.com/us/podcast/il-priorato-del-bitcoin/id1668567418)



## Obiettivo {#os style="color: white;"}

L\'obiettivo finale di questa guida sarà quello di hostare un nodo Tor
(in locale o su una VPS) valutando i vari benefici e rischi. Alla fine
di questa guida starai ufficialmente aiutando il network dando anche tu
il tuo contributo rendendolo più sicuro e resistente ad attacchi.

In passato questa guida offriva anche uno script automatizzato scritto da me, che installava e configurava il nodo al posto vostro. Oggi non ha più senso mantenerlo: un assistente AI come [Claude Code](/claude-code) vi scrive o adatta uno script per il vostro sistema in pochi minuti. Diciamo però che l'AI amplifica chi sa cosa sta facendo, e se non capite i passaggi non potete controllare quello che vi propone. Per questo qui trovate solo la procedura manuale, spiegata passo per passo.

Prima di procedere però con l\'installazione vera e propria, vediamo
quali tipi di nodo esistono e analizziamo i rischi e benefici di
installarne uno su una propria rete domestica oppure su un server a
noleggio.

## Tipi di nodo Tor: guard, middle, exit e bridge {#tipi-di-relay style="color: white;"}

Un circuito Tor passa di solito da tre nodi: il guard (il primo, quello a cui si collega l\'utente), il middle (quello in mezzo) e l\'exit (quello da cui il traffico esce verso il sito di destinazione). Chi usa un bridge entra nella rete da lì invece che da un guard.

-   **Guard e middle relay** sono i nodi \"non exit\" e si configurano allo stesso modo. Un middle diventa guard da solo, quando la rete lo giudica stabile e abbastanza veloce (almeno 2 MB/s in upload e in download). Raramente ricevono segnalazioni di abuso, ma il loro IP finisce nella lista pubblica dei relay e alcuni servizi (banche online, piattaforme di streaming) lo bloccano. È il tipo che consiglio a chi inizia.
-   **Exit relay** è l\'ultimo nodo, quindi i siti visitati vedono il suo IP al posto di quello dell\'utente. Per questo riceve le segnalazioni di abuso (ad esempio le notifiche DMCA per il download di materiale protetto) ed è il nodo più impegnativo da gestire: va su una VPS dedicata, mai da casa.
-   **Bridge** è un relay che non compare nella lista pubblica, così governi e provider fanno più fatica a bloccarlo. Serve a chi vive in paesi dove Tor è censurato e, con i pluggable transport come obfs4, nasconde anche il fatto che si sta usando Tor. Richiede poca banda (il Tor Project consiglia almeno 1 Mbit/s), di solito non riceve segnalazioni di abuso ed è l\'opzione migliore se avete solo la connessione di casa.

## Nodo Tor in casa o su VPS: valutazione dei rischi {#set style="color: white;"}

L\'installazione di un nodo Tor, che sia su una rete domestica o su un
server a noleggio online, richiede una valutazione attenta delle
esigenze individuali (cioè del vostro [threat model](/threat-model)). Nel contesto di una rete domestica, uno dei
principali vantaggi risiede nel completo controllo dell\'infrastruttura,
permettendo la personalizzazione delle configurazioni in base alle
proprie necessità. Inoltre, l\'esecuzione di un nodo Tor in ambito
domestico può risultare più economica, specialmente se si dispone già
dell\'hardware necessario.\
\
Tuttavia, sono presenti alcuni svantaggi da prendere in considerazione.
Le connessioni domestiche spesso presentano limiti di larghezza di
banda, influenzando la velocità complessiva del nodo Tor (e il Tor
Project chiede che un relay regga almeno 7000 connessioni
contemporanee, cosa che può mettere in crisi molti router di casa). Inoltre, la
connessione a Internet potrebbe non garantire sempre un livello di
affidabilità ottimale, e l\'assegnazione di indirizzi IP dinamici da
parte dei provider potrebbe rendere il nodo meno stabile nel tempo. Un
ultimo svantaggio da notare è che lanciando un nodo nella propria rete
domestica si ammette pubblicamente di avere un nodo tor in casa, cosa
che per alcuni amanti della privacy può comportare un noioso problema
da affrontare.\
\
D\'altra parte, l\'utilizzo di un server a noleggio online offre
vantaggi come una larghezza di banda elevata, maggiore affidabilità e la
possibilità di avere un indirizzo IP statico. Tuttavia, questa opzione
comporta costi mensili più elevati e potrebbe limitare il controllo
diretto sull\'hardware rispetto a una soluzione domestica.\
\
Va inoltre considerato che la gestione remota di un server a noleggio
potrebbe richiedere la conformità alle leggi e alle politiche del paese
in cui il server è ospitato. In conclusione, la scelta tra un nodo Tor
su rete domestica e su server a noleggio online dipende da vari fattori,
tra cui il livello desiderato di controllo locale, il budget
disponibile, la larghezza di banda necessaria e la conformità alle leggi
locali.\
\
Per riassumere: un nodo casalingo fornisce una maggiore sicurezza e
decentralizzazione al network, i principali svantaggi sono che si leaka
il fatto che si sta runnando un nodo tor presso il proprio domicilio e
si potrebbe avere qualche difficoltà in più a gestire i vari permessi
della rete locale. Quando invece si parla di server a noleggio online
(più avanti nella guida ve ne consiglierò alcuni) la configurazione sarà
più facile e veloce a fronte però di costi più alti e un minor controllo
diretto sull\'hardware.\
\
Se il nodo lo fate in casa e avete un solo IP pubblico, valutate un
bridge al posto di un middle relay: il Tor Project lo suggerisce proprio
per evitare che i servizi che bloccano gli IP dei relay Tor blocchino
anche la vostra navigazione normale.\
\
**Attenzione!** Un exit relay va messo solo su VPS. Il Tor Project
sconsiglia esplicitamente di farlo girare da casa, perché il traffico
di sconosciuti uscirebbe su Internet con l\'IP di casa vostra.

{{< cta type="inline" title="Vuoi proteggere anche la tua identità digitale?" text="Tor è un pezzo del puzzle. La Guida Privacy Digitale ti spiega come mettere insieme tutti gli strumenti per una protezione completa." url="https://shop.priorato.org" button="Scopri la Guida Privacy Digitale" icon="🛡️" >}}

## Requisiti e scelta della VPS per un nodo Tor {#store style="color: white;"}

Quando ci si appresta a noleggiare una Virtual Private Server (VPS) per
ospitare un nodo Tor, è fondamentale porre attenzione a diversi
parametri al fine di garantire un\'esperienza affidabile e sicura:\
\
In primo luogo, la larghezza di banda fornita dalla VPS gioca un ruolo
cruciale, influenzando direttamente la velocità e la stabilità del nodo.
Una larghezza di banda adeguata è essenziale per gestire in modo
efficiente il traffico sulla rete Tor.\
\
La località del server rappresenta un ulteriore aspetto da valutare
attentamente. La scelta di una posizione geografica strategica può
migliorare le prestazioni complessive del nodo, riducendo la latenza per
gli utenti che si connettono attraverso di esso. Ha anche importanti
ripercussioni in quanto in base alla giurisdizione cambiano anche le
leggi informatiche a cui deve sottostare il vostro provider.\
\
La politica sulla privacy del fornitore di VPS è altrettanto critica.
Verificare che il provider rispetti la privacy degli utenti e non
registri o monitori attività sensibili è essenziale per mantenere un
nodo utile alla rete.\
Inoltre, è consigliabile optare per una VPS con un indirizzo IP statico
(quasi tutte lo forniscono), poiché ciò contribuirà a garantire la
stabilità del nodo Tor nel lungo periodo.\
\
Infine, esaminare le opzioni di sicurezza fornite dal provider, come
firewall e crittografia, rappresenta un aspetto fondamentale per
proteggere il nodo Tor da potenziali minacce esterne.\
\
Attraverso una valutazione accurata di questi parametri, è possibile
selezionare una VPS che soddisfi i requisiti necessari per ospitare in
modo affidabile e sicuro un nodo Tor.\
\
Ecco un elenco di quelle a mio parere migliori per hostare un nodo:

-   [VPSbG](https://www.vpsbg.eu/aff/1e5d9e) a mio parere il miglior
    rapporto tra potenza, banda, privacy, usabilità e metodi di
    pagamento accettati. Non il più economico ma quello che offre la
    miglior esperienza d\'uso. Server in Bulgaria e accettano sia middle
    che exit node (per l\'exit seguite le indicazioni nella sezione sul
    torrc).
-   [UDN](https://www.urdn.com.ua/index.html) ovvero Ukrainian Data
    Network offre VPS in maniera davvero super privacy: nessun KYC,
    potete ordinare anche da un modulo web senza lasciare email (oppure
    scrivendo agli admin via email o XMPP) e pagare in bitcoin o Monero.
    VPS a buon prezzo, non molto potenti (si parte da 512 MB di RAM) ma
    con molta banda a disposizione (20 TiB al mese). Accettano anche gli
    exit node, basta avvisarli prima.
-   [Trabia](https://www.trabia.com/) è un VPS provider in Moldavia, ha
    ottimi prezzi, vps non molto potenti ma banda ILLIMITATA, una vera
    rarità a questi prezzi. Lato privacy bene ma non benissimo,
    accettano bitcoin ma vi chiedono di inserire un po\' di dati
    personali. Per esperienza personale i dati possono essere tutti
    falsi ma devono risultare credibili (mettete un indirizzo e luogo
    veri, nomi e cognomi credibili, ecc).

Come requisiti per dei nodi Tor conviene avere:

-   Middle relay: almeno 1 core, 512 MB di RAM e una connessione da
    almeno 10 Mbit/s (il Tor Project ne consiglia 16). Il minimo
    richiesto è 100 GB di traffico in uscita al mese, ma per un nodo
    davvero utile puntate ad almeno 2 TB (meglio ancora 5 TB o banda
    illimitata). Per relay molto veloci (sopra i 40 Mbit/s) serve
    almeno 1 GB di RAM.
-   Exit relay: stessi requisiti del middle relay, ma con almeno 1,5 GB
    di RAM (2 GB per relay molto veloci) e sempre su VPS, mai da casa.
-   Bridge: basta almeno 1 Mbit/s in upload e in download, quindi va
    bene anche una normale connessione di casa.

Dopo aver acquistato un eventuale VPS possiamo passare direttamente alla
configurazione!

## Installare Tor dal repository ufficiale {#app style="color: white;"}

Questa procedura è scritta per Debian e Ubuntu, se volete usare un altro
tipo di OS sul [sito del Tor Project](https://community.torproject.org/relay/setup/)
ci sono guide per ogni sistema. I comandi qui sotto sono pensati per
l\'utente root (come succede su molte VPS): se usate un utente normale,
aggiungete `sudo` all\'inizio di ogni riga.\
\
**Nota:** non stiamo compilando Tor da sorgente locale. Il percorso qui sotto usa i **pacchetti ufficiali** del Tor Project, che nel 2026 restano la scelta più sensata per avere aggiornamenti e manutenzione ordinata su Debian/Ubuntu.

Come prerequisito serve un pc Debian based pronto all\'uso e con shell
aperta. Il repository del Tor Project supporta solo le architetture
`amd64` e `arm64`: controllate la vostra con il comando
`dpkg --print-architecture`.

Prima di tutto aggiornate il sistema:

```bash
apt update && apt upgrade -y
```

Ora installiamo Tor aggiungendo il repository ufficiale e la sua chiave PGP:

1. Installate le dipendenze (`gnupg` serve per importare la chiave PGP):

   ```bash
   apt install apt-transport-https gnupg
   ```

2. Controllate il nome in codice della vostra distribuzione e
   appuntatevelo (esempi: trixie, bookworm, noble, jammy). Se il comando
   non esiste, trovate lo stesso nome alla voce `VERSION_CODENAME` del
   file `/etc/os-release`:

   ```bash
   lsb_release -c
   ```

3. Create un nuovo file nella cartella /etc/apt/sources.list.d/
   chiamato tor.sources (per farlo usate il comando:
   `nano /etc/apt/sources.list.d/tor.sources`) ed inserite le righe
   sottostanti ricordandovi di sostituire `<DISTRIBUTION>` con il nome
   che vi eravate appuntati poco fa:

   ```text
   Types: deb deb-src
   URIs: https://deb.torproject.org/torproject.org/
   Suites: <DISTRIBUTION>
   Components: main
   Signed-By: /usr/share/keyrings/deb.torproject.org-keyring.gpg
   ```

4. Aggiungete la chiave PGP del repository con questo comando:

   ```bash
   wget -qO- https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | gpg --dearmor | tee /usr/share/keyrings/deb.torproject.org-keyring.gpg >/dev/null
   ```

5. Aggiornate i repository e installate Tor:

   ```bash
   apt update
   apt install tor deb.torproject.org-keyring
   ```

### Aggiornamenti automatici

Installare gli aggiornamenti di sicurezza appena escono è una delle cose
più importanti per tenere al sicuro un relay. Non è un passo
obbligatorio ma è molto, molto, mooooooolto consigliato: senza, dovrete
accedere al nodo ogni 1/2 mesi ed aggiornarlo manualmente. Installate i
pacchetti necessari:

```bash
apt install unattended-upgrades apt-listchanges
```

Poi sostituite tutto il contenuto del file
`/etc/apt/apt.conf.d/50unattended-upgrades` con queste righe, se usate
Debian:

```text
Unattended-Upgrade::Origins-Pattern {
    "origin=Debian,codename=${distro_codename},label=Debian-Security";
    "origin=TorProject";
};
Unattended-Upgrade::Package-Blacklist {
};
```

oppure con queste, se usate Ubuntu:

```text
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}-security";
    "TorProject:${distro_codename}";
};
Unattended-Upgrade::Package-Blacklist {
};
```

Infine inserite queste righe nel file `/etc/apt/apt.conf.d/20auto-upgrades`:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::AutocleanInterval "5";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::Verbose "1";
```

e controllate che tutto funzioni con una prova a vuoto, che mostra cosa
verrebbe aggiornato senza toccare nulla:

```bash
unattended-upgrade --debug --dry-run
```

Trovate la stessa procedura, con le opzioni per il riavvio automatico,
nella [guida ufficiale](https://community.torproject.org/relay/setup/guard/debian-ubuntu/updates/).

### Firewall

Se sul server avete un firewall attivo, aprite in entrata la porta TCP
che userete come ORPort (443 negli esempi qui sotto) e lasciate libere
tutte le connessioni in uscita, perché il relay deve poter raggiungere
gli altri nodi. Con ufw, ad esempio:

```bash
ufw allow 443/tcp
```

Per un bridge dovete aprire sia l\'ORPort sia la porta di obfs4.

## Configurare il torrc per ogni tipo di relay {#torrc style="color: white;"}

A questo punto andiamo a modificare il file di configurazione di Tor con
il comando `nano /etc/tor/torrc` e, in base al tipo di nodo che volete,
copiate una delle configurazioni sottostanti.\
\
**Attenzione!!** Dopo avere copia incollato la configurazione ci sono
dei parametri da modificare, saranno elencati più avanti dopo la sezione
con gli esempi qua sotto.

### Guard o middle relay

```text
Nickname $nickname
ContactInfo $contact_info
AccountingRule sum
AccountingStart week 1 10:00
AccountingMax $bandwidth
ORPort 443
ExitRelay 0
SocksPort 0
```

### Exit relay

Questa configurazione usa la *reduced exit policy* del Tor Project, che
fa uscire il traffico solo verso le porte dei servizi più comuni (web,
email, SSH, chat e simili) e riduce di molto le segnalazioni di abuso.

```text
Nickname $nickname
ContactInfo $contact_info
AccountingRule sum
AccountingStart week 1 10:00
AccountingMax $bandwidth
ORPort 443
ExitRelay 1
SocksPort 0
ExitPolicy accept *:20-21     # FTP
ExitPolicy accept *:22        # SSH
ExitPolicy accept *:23        # Telnet
ExitPolicy accept *:43        # WHOIS
ExitPolicy accept *:53        # DNS
ExitPolicy accept *:79        # finger
ExitPolicy accept *:80-81     # HTTP
ExitPolicy accept *:88        # kerberos
ExitPolicy accept *:110       # POP3
ExitPolicy accept *:143       # IMAP
ExitPolicy accept *:194       # IRC
ExitPolicy accept *:220       # IMAP3
ExitPolicy accept *:389       # LDAP
ExitPolicy accept *:443       # HTTPS
ExitPolicy accept *:464       # kpasswd
ExitPolicy accept *:465       # URD for SSM (more often: an alternative SUBMISSION port, see 587)
ExitPolicy accept *:531       # IRC/AIM
ExitPolicy accept *:543-544   # Kerberos
ExitPolicy accept *:554       # RTSP
ExitPolicy accept *:563       # NNTP over SSL
ExitPolicy accept *:587       # SUBMISSION (authenticated clients [MUA's like Thunderbird] send mail over STARTTLS SMTP here)
ExitPolicy accept *:636       # LDAP over SSL
ExitPolicy accept *:706       # SILC
ExitPolicy accept *:749       # kerberos
ExitPolicy accept *:853       # DNS over TLS
ExitPolicy accept *:873       # rsync
ExitPolicy accept *:902-904   # VMware
ExitPolicy accept *:981       # Remote HTTPS management for firewall
ExitPolicy accept *:989-990   # FTP over SSL
ExitPolicy accept *:991       # Netnews Administration System
ExitPolicy accept *:992       # TELNETS
ExitPolicy accept *:993       # IMAP over SSL
ExitPolicy accept *:994       # IRCS
ExitPolicy accept *:995       # POP3 over SSL
ExitPolicy accept *:1194      # OpenVPN
ExitPolicy accept *:1220      # QT Server Admin
ExitPolicy accept *:1293      # PKT-KRB-IPSec
ExitPolicy accept *:1500      # VLSI License Manager
ExitPolicy accept *:1533      # Sametime
ExitPolicy accept *:1677      # GroupWise
ExitPolicy accept *:1723      # PPTP
ExitPolicy accept *:1755      # RTSP
ExitPolicy accept *:1863      # MSNP
ExitPolicy accept *:2082      # Infowave Mobility Server
ExitPolicy accept *:2083      # Secure Radius Service (radsec)
ExitPolicy accept *:2086-2087 # GNUnet, ELI
ExitPolicy accept *:2095-2096 # NBX
ExitPolicy accept *:2102-2104 # Zephyr
ExitPolicy accept *:3128      # SQUID
ExitPolicy accept *:3389      # MS WBT
ExitPolicy accept *:3690      # SVN
ExitPolicy accept *:4321      # RWHOIS
ExitPolicy accept *:4643      # Virtuozzo
ExitPolicy accept *:5050      # MMCC
ExitPolicy accept *:5190      # ICQ
ExitPolicy accept *:5222-5223 # XMPP, XMPP over SSL
ExitPolicy accept *:5228      # Android Market
ExitPolicy accept *:5900      # VNC
ExitPolicy accept *:6660-6669 # IRC
ExitPolicy accept *:6679      # IRC SSL
ExitPolicy accept *:6697      # IRC SSL
ExitPolicy accept *:8000      # iRDMI
ExitPolicy accept *:8008      # HTTP alternate
ExitPolicy accept *:8074      # Gadu-Gadu
ExitPolicy accept *:8080      # HTTP Proxies
ExitPolicy accept *:8082      # HTTPS Electrum Bitcoin port
ExitPolicy accept *:8087-8088 # Simplify Media SPP Protocol, Radan HTTP
ExitPolicy accept *:8232-8233 # Zcash
ExitPolicy accept *:8332-8333 # Bitcoin
ExitPolicy accept *:8443      # PCsync HTTPS
ExitPolicy accept *:8888      # HTTP Proxies, NewsEDGE
ExitPolicy accept *:9418      # git
ExitPolicy accept *:9999      # distinct
ExitPolicy accept *:10000     # Network Data Management Protocol
ExitPolicy accept *:11371     # OpenPGP hkp (http keyserver protocol)
ExitPolicy accept *:19294     # Google Voice TCP
ExitPolicy accept *:19638     # Ensim control panel
ExitPolicy accept *:50002     # Electrum Bitcoin SSL
ExitPolicy accept *:64738     # Mumble
ExitPolicy reject *:*
```

Prima di attivare un exit relay il Tor Project consiglia anche di:

-   impostare per l\'IP del server un reverse DNS (record PTR) che
    contenga qualcosa come \"tor-exit\" e, se il provider lo permette,
    indicare anche nel WHOIS che si tratta di un exit Tor;
-   installare sul server un resolver DNS locale con cache e
    validazione DNSSEC, come Unbound, invece di appoggiarsi ai grandi
    resolver pubblici (Google, Cloudflare, Quad9 e simili);
-   aggiungere la riga `IPv6Exit 1` al torrc, se il server ha un IPv6
    funzionante.

Trovate tutti i dettagli nella [guida ufficiale per gli exit relay](https://community.torproject.org/relay/setup/exit/).

### Bridge (obfs4)

Per un bridge serve anche obfs4proxy, il programma che maschera il
traffico in modo che non sembri Tor:

```bash
apt install obfs4proxy
```

Poi sostituite il contenuto del torrc con questo:

```text
BridgeRelay 1
ORPort $porta_or
ServerTransportPlugin obfs4 exec /usr/bin/obfs4proxy
ServerTransportListenAddr obfs4 0.0.0.0:$porta_obfs4
ExtORPort auto
ContactInfo $contact_info
Nickname $nickname
```

Al posto di `$porta_or` e `$porta_obfs4` scegliete due porte diverse,
entrambe raggiungibili dall\'esterno, ed evitate la 9001 (è associata a
Tor e i censori la cercano). Per la porta di obfs4 sceglietene una sopra
la 1024: sotto servono dei passaggi in più con systemd, spiegati nella
[guida ufficiale per i bridge](https://community.torproject.org/relay/setup/bridge/debian-ubuntu/).
La riga `ExtORPort auto` lasciatela così com\'è.

### I parametri da personalizzare

Nelle configurazioni sono presenti alcuni campi che vanno modificati
personalmente:

1.  **\$Nickname:**\
    In questa sezione dobbiamo digitare il nome che vogliamo dare al
    nostro nodo Tor. Evitate nomi troppo lunghi e non usate spazi, gli
    unici caratteri consentiti sono lettere, numeri e underscore.\
    esempio: \"Nickname TORtaruga\".
2.  **\$contact_info:**\
    Questa sezione serve per dare al Tor Project un contatto con cui
    scrivervi in caso di problemi gravi sul vostro nodo. Attenzione,
    state esponendo un\'email online collegata ad un nodo Tor. Il Tor
    Project oggi chiede un contatto funzionante, che leggete davvero: se
    non riescono a raggiungervi, il relay può essere escluso dalla rete.
    Usate un\'email (o un alias) dedicata al nodo, scritta in modo strano
    così che i bot online non la riconoscano come email.\
    esempio: \"\[turtlecute\]\[@\]\[horsefucker\].\[org\]\".
3.  **\$Bandwidth** (solo guard/middle ed exit):\
    In questo campo dovremo esprimere la banda settimanale concessa al
    nodo. Le unità di misura usabili sono (MB / GB / TB), se avete 1 TB
    di banda disponibile sul vostro nodo potreste scrivere nel campo
    banda (che si intende come settimanale) 250 GB (che per 4 settimane
    fa 1 TB al mese). Rispettate il formato numero, spazio, unità
    di misura.\
    esempi: \"700 GB\", \"2 TB\",\"1200 GB\", ecc..

Fatto, il nostro caro nodino Tor è pronto!

## Verifiche post installazione: log e Nyx {#email style="color: white;"}

Bravissimo eroe!\
Hai ufficialmente creato un nodo Tor! Prima di eseguire
tutti i controlli del caso iniziamo riavviando il servizio Tor sul
nostro pc (ogni volta che modifichiamo il file /etc/tor/torrc dobbiamo
riavviare il servizio per applicare le modifiche):\
\
` systemctl restart tor@default `\
\
Fatto questo il nodo sarà ufficialmente attivo. Per controllare che
tutto sia andato bene, e in caso di problemi, puoi usare il comando:\
\
` journalctl -xeu tor@default `\
\
per andare ad analizzare i log, cosa non proprio facile, ma utile per
identificare il problema: (nel 90%) dei casi è un errore dentro al file
/etc/tor/torrc . Se invece è tutto a posto, dopo qualche minuto nei log
compariranno queste righe, che confermano che il nodo è raggiungibile
dall\'esterno:

```text
Self-testing indicates your ORPort is reachable from the outside. Excellent.
Publishing server descriptor.
```

Ultimo ma non per importanza se volete monitorare il vostro nodo con
un\'interfaccia simile ad htop potete installare nyx con il comando:\
\
` apt install nyx `\
\
lanciandolo con il comando nyx potrete monitorare le statistiche con una
grafica simile a questa:

![Schermata di Nyx per monitoraggio Tor](nyx.webp)

## Test di funzionamento su Tor Metrics {#cloud style="color: white;"}

La verifica finale di funzionamento è verificare se [sul sito
ufficiale](https://metrics.torproject.org/rs.html) del Tor Project
con tutti i relay potete trovare **dopo circa tre ore** anche il vostro
nodo inserendo nella ricerca il nome o una parte di esso del vostro
relay. Per un bridge potete cercare il nickname oppure l\'hashed
fingerprint che trovate nei log.

![Schermata dei relay Tor su metrics.torproject.org](screen.webp)

Se viene mostrato correttamente avete ufficialmente un nodo tor attivo!

## Manutenzione del relay {#manutenzione style="color: white;"}

Una volta partito, un relay chiede poco lavoro, ma alcune cose vanno
fatte.

-   Tenete Tor e il sistema aggiornati: con gli aggiornamenti automatici
    siete a posto, altrimenti aggiornate a mano ogni 1/2 mesi. Un relay
    non deve mai tornare a una versione di Tor non più supportata,
    perché la rete lo rifiuta in automatico.
-   Fate un backup delle chiavi che identificano il relay, che su
    Debian e Ubuntu stanno in `/var/lib/tor/keys`. Se il disco si rompe
    potete ripristinare il nodo senza ripartire da zero con la sua
    reputazione. Occhi aperti però: conservatele in un posto davvero
    sicuro, perché chi le ruba può impersonare il vostro relay.
-   Iscrivetevi a [Tor Weather](https://weather.torproject.org/), il
    servizio del Tor Project che vi avvisa via email se il relay va
    offline, e alla mailing list
    [tor-announce](https://lists.torproject.org/mailman3/postorius/lists/tor-announce.lists.torproject.org/),
    dove arrivano gli avvisi sulle nuove versioni e sugli aggiornamenti
    di sicurezza.
-   Abbiate pazienza con il traffico, che per un nuovo relay cresce
    piano nelle prime settimane. Il Tor Project spiega le varie fasi
    nell\'articolo sul [ciclo di vita di un nuovo relay](https://blog.torproject.org/lifecycle-new-relay/).
-   Se gestite più di un relay dovete dichiararli come una famiglia con
    l\'opzione `FamilyId` (la vecchia `MyFamily` è stata rimossa), così
    un utente non li userà mai due volte nello stesso circuito. Le
    istruzioni sono nella [pagina ufficiale sulle family ID](https://community.torproject.org/relay/setup/post-install/family-ids/).

## Conclusioni {#conc style="color: white;"}

Avete finito! Il vostro nodo è attivo e siete riusciti nella vostra
leggendaria impresa!\
Grazie mille per la lettura! Se questa guida ti è piaciuta condividila
sui vari social network e con amici, e se vuoi un supporto più diretto
dai un'occhiata ai servizi nello shop qua sotto.


se hai fatto un nodo tor sei una brava tartaruga 🐢

{{< cta type="bottom" title="Completa il tuo setup di privacy" text="Hai un nodo Tor, ora ti serve un telefono sicuro. Vendo Pixel con GrapheneOS e SIM senza KYC per proteggere la tua identità." url="https://shop.priorato.org" button="Vai allo Shop" icon="🔒" >}}

---

## Guide Correlate

- **[VPN Self-Hosted con WireGuard](/vpn)**: Crea la tua VPN privata con ad-blocking integrato
- **[Come Creare un Threat Model](/threat-model)**: Il primo passo per proteggere la tua privacy
- **[Privacy su Bitcoin](/bitcoin)**: Guida completa all'utilizzo privato di Bitcoin
- **[La Guida Definitiva su GrapheneOS](/graphene)**: Il miglior sistema operativo per la privacy mobile
