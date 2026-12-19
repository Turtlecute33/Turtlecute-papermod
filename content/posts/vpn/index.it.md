---
title: "VPN Self-Hosted: WireGuard, Pi-hole e Unbound su VPS"
description: "Crea la tua VPN privata su VPS con WireGuard, Pi-hole e Unbound: blocca ads e tracker senza fidarti di provider commerciali. Guida completa in italiano."
summary: "Crea la tua VPN privata su VPS con WireGuard, Pi-hole e Unbound: blocca ads e tracker senza fidarti di provider commerciali. Guida completa in italiano."
keywords: ["vpn self hosted", "creare una vpn personale", "wireguard", "pi-hole", "unbound dns", "vpn ita", "wireguard ita", "vpn privacy"]
author: "Turtlecute"
date: 2026-01-15
lastmod: 2026-12-19
url: /vpn
images: ["/vpn/vpn.webp"]
series: ["Privacy Digitale", "Sicurezza"]
topics: ["self-hosting"]
cover:
  image: "vpn.webp"
  relative: true
faq:
  - question: "Perché creare una VPN self-hosted invece di usare una VPN commerciale?"
    answer: "Le VPN commerciali spesso guadagnano vendendo i tuoi dati. Con una VPN self-hosted hai il pieno controllo della connessione, puoi aggiungere filtri per ads e tracker e scegliere il paese del server."
  - question: "Di quali componenti ho bisogno per questo setup?"
    answer: "Servono tre componenti: Wireguard come server VPN per cifrare il traffico, Pi-Hole per bloccare pubblicità e tracker a livello DNS, e Unbound come DNS resolver locale per non dipendere da terze parti."
  - question: "Quanto costa mantenere una VPN self-hosted?"
    answer: "Il costo dipende dal provider VPS scelto e cambia spesso. In genere un setup entry-level parte da pochi euro al mese, ma conviene sempre controllare listino, banda inclusa e policy attuali prima di acquistare."
  - question: "Quale sistema operativo devo installare sul server VPS?"
    answer: "Si consiglia Debian 13 o Ubuntu 24.04 LTS (o versioni successive). Lo script di WireGuard richiede almeno Debian 12 o Ubuntu 22.04, Pi-hole supporta entrambe le distribuzioni e su Debian 13 fail2ban funziona senza ritocchi."
  - question: "Come posso collegare i miei dispositivi alla VPN?"
    answer: "Installa l'app WireGuard sul dispositivo, genera la configurazione sulla VPS con lo script e scansiona il QR code dal telefono. Su PC Linux, salva il file .conf in /etc/wireguard e usa wg-quick per attivare la connessione. Come DNS del client va usato 10.66.66.1, l'indirizzo di Pi-Hole dentro la VPN."
  - question: "Come si apre il pannello di Pi-Hole in modo sicuro?"
    answer: "Con la VPN attiva, all'indirizzo http://10.66.66.1/admin. La guida limita il pannello alla rete della VPN con l'opzione webserver.acl di Pi-Hole, così non è raggiungibile dall'IP pubblico e la password non viaggia in chiaro su Internet."
  - question: "Come verifico che la VPN e il blocco ads funzionino correttamente?"
    answer: "Visita vpntesting.com per controllare che il tuo IP corrisponda a quello del server VPN. Poi testa l'adblocker su adblock.turtlecute.org: un punteggio nella zona verde (dal 61% in su) indica che il blocco funziona."
  - question: "Una VPN self-hosted mi rende completamente anonimo?"
    answer: "No. L'IP in uscita è usato solo da te, quindi è più facile da tracciare rispetto a una VPN condivisa. Inoltre il provider VPS può vedere il tuo IP reale, quindi è importante sceglierlo con attenzione."
howto:
  name: "Come creare una VPN self-hosted con Wireguard, Pi-Hole e Unbound"
  description: "Procedura per scegliere una VPS, installare Wireguard, aggiungere blocco DNS con Pi-Hole e usare Unbound come resolver locale."
  totalTime: "PT1H30M"
  supply:
    - "Server VPS Debian o Ubuntu"
    - "Dominio o indirizzo IP pubblico"
  tool:
    - "SSH"
    - "Wireguard"
    - "Pi-Hole"
    - "Unbound"
  steps:
    - name: "Scegliere il provider VPS"
      text: "Valuta giurisdizione, costi, banda inclusa, metodi di pagamento e policy del provider prima di acquistare il server."
      url: "/vpn#scelta-dellhosting-provider"
    - name: "Connettersi al server con SSH"
      text: "Accedi alla VPS via SSH, aggiorna il sistema e prepara l'ambiente di installazione."
      url: "/vpn#connessione-al-server-vps-con-ssh"
    - name: "Installare WireGuard, Pi-Hole e Unbound"
      text: "Installa WireGuard con lo script usando 10.66.66.1 come DNS dei client, poi Pi-Hole e Unbound, e limita il pannello di Pi-Hole alla rete della VPN."
      url: "/vpn#setup-della-vpn"
    - name: "Collegare i dispositivi"
      text: "Genera i profili client sulla VPS e importali nell'app WireGuard con il QR code o il file .conf, controllando DNS ed Endpoint."
      url: "/vpn#esportazione-delle-configurazioni"
    - name: "Configurare le blocklist di Pi-Hole"
      text: "Con la VPN attiva apri il pannello su http://10.66.66.1/admin, aggiungi le liste e aggiorna Gravity."
      url: "/vpn#configurazione-pihole-e-adlists"
    - name: "Testare la VPN e il blocco ads"
      text: "Verifica IP pubblico, leak DNS e blocco pubblicità con i siti di test."
      url: "/vpn#test-di-funzionamento"
---


> **TL;DR**: In questa guida imparerai:
> - Come scegliere un hosting provider attento alla privacy
> - Come installare e configurare WireGuard come server VPN
> - Come aggiungere Pi-Hole per bloccare ads e tracker a livello DNS
> - Come configurare Unbound per risolvere i DNS in autonomia senza terze parti

## Sintesi

Una VPN self-hosted con Wireguard, Pi-Hole e Unbound cifra il traffico tra i tuoi dispositivi e una VPS, blocca molte richieste verso ads e tracker a livello DNS e risolve i domini senza dipendere da un resolver commerciale. Non rende anonimi: sposta la fiducia dal provider VPN al provider VPS.

Le VPN commerciali promettono privacy, ma spesso il loro modello di business si basa proprio sulla raccolta dei tuoi dati. L'alternativa? Costruirti la tua VPN personale. Con WireGuard, Pi-Hole e Unbound puoi avere una connessione cifrata, un blocco ads/tracker integrato e una risoluzione DNS completamente autonoma, il tutto sotto il tuo controllo. Ecco come fare.

Questa vuole essere una guida completa per effettuare il setup di una propria VPN utilizzando Wireguard e che filtra link pubblicitari e tracker grazie ad un filtro di AdBlocking fatto con Pi-Hole.

La guida è aperta a miglioramenti e consigli, descriverò la configurazione che trovo con il miglior rapporto usabilità/privacy, non sono un esperto di reti e la guida qua presente non vi permetterà di essere magicamente anonimi e irrintracciabili.  
  
Se volete darmi consigli, contribuire alla guida o effettuare traduzioni, potete effettuare una pull request su [GitHub](https://github.com/Turtlecute33/Turtlecute-papermod).  

  

## Obiettivo

L'obiettivo finale di questa guida sarà quello di self-hostarci una VPN con un filtro per ads e tracker in maniera totalmente autonoma. Questa procedura comporta dei vantaggi e svantaggi rispetto all'utilizzo di una normale VPN commerciale:

### pro

*   Non doversi fidare di un provider VPN il cui modello di business, purtroppo, spesso è vendere i nostri dati personali
*   Possibilità di inserire filtri per pubblicità e trackers; alcune VPN offrono questo servizio, ma spesso di qualità molto precaria
*   Personalizzazione dell'esperienza: volete una VPN più veloce? Dei filtri pubblicitari specifici? Vorreste condividerla con tutta la famiglia? Con una vostra VPN potete gestirvi nel modo che preferite
*   Possibilità di scegliere la nazione e quindi anche la sede legale dei server da noleggiare (e sfruttare le migliori nazioni per privacy informatica)

### contro

*   Meno anon set sull'indirizzo IP: a meno che voi non condividiate la vostra vpn con molti familiari e amici, sarete gli unici ad utilizzare l'indirizzo IP in uscita della VPN; questo è uno svantaggio in quanto anche se esso non è direttamente collegato a voi è comunque un codice univoco che solo voi sfruttate ed usate. È quindi non ottimo per la privacy in quanto rende più facile tracciarvi
*   Anche se non regalate dati ad un fornitore VPN, nella maggior parte dei casi farete il set-up di questo sistema su una VPS (server a noleggio), sposterete quindi il vostro trust da un fornitore commerciale di questo servizio ad uno che noleggia server (che vedrà il vostro indirizzo IP quando utilizzate la VPN). È quindi fondamentale scegliere correttamente il provider di server o eseguire questo setup su una macchina connessa ad una rete internet non intestata a voi

## Scelta dell'hosting provider

Con hosting provider s'intende l'azienda che vi fornirà il server su cui fare il set-up presente in questa guida. È fondamentale trovare un hosting con una sede legale che tutela la vostra privacy (stati interessanti possono essere quelli fuori dalle grandi alleanze di sorveglianza come i 5 eyes e i 14 eyes, o che hanno buone politiche sui dati informatici. Buoni esempi sono Islanda, Svizzera, ecc), che sembra essere affidabile (non ha fatto leak di dati per piccolezze o sembra lottare per dare meno dati possibili alle autorità) e che richieda meno dati personali possibili per utilizzare il proprio servizio (pagamenti in bitcoin, dominio tor, login senza conferme telefoniche, ecc).  

In questa guida vi consiglierò un paio di hosting provider, spesso quelli piccoli o con politiche di privacy interessanti sono più costosi delle grosse hosting company. È importante guardare anche che servizi ci vengono offerti per scegliere il server più adatto alle nostre necessità (potenza, capacità e velocità di banda, ecc).  

*   [VPSbG](https://www.vpsbg.eu/aff/1e5d9e): provider storico che spesso offre un buon equilibrio tra banda, semplicità e pagamenti.
*   [1984 Hosting](https://1984.hosting/): interessante se date peso alla giurisdizione islandese e a un catalogo di servizi piuttosto ampio.
*   [Njalla](https://njal.la/): opzione nota in ambito privacy, utile se vi interessa pagare in bitcoin e ridurre al minimo i dati condivisi.

**Importante:** prezzi, CPU, traffico incluso e policy possono cambiare spesso. Prima di comprare verificate sempre i listini e controllate che il provider consenta davvero il tipo di traffico che volete generare.

Esistono tanti altri servizi di VPS con differenti costi e trade-off dal punto di vista di privacy, sicurezza, costi ecc.. Potete tranquillamente fare un paio di ricerche online e non utilizzare obbligatoriamente quelli da me sopra citati.  
Una volta scelto il servizio di hosting consiglio caldamente di proseguire acquistando una macchina con sopra una distribuzione debian based (Debian 13 o Ubuntu 24.04 LTS, o versioni più recenti) e settando una password di accesso complessa.

{{< cta type="inline" title="Proteggi tutta la tua vita digitale" text="Una VPN è solo un pezzo del puzzle. La Guida Privacy Digitale copre tutto: dispositivi, comunicazioni, dati e identità online." url="https://shop.priorato.org" button="Scopri la Guida Privacy Digitale" icon="🛡️" >}}

## Connessione al server VPS con SSH

Come molti sapranno, per connettersi a server remoti, solitamente si utilizza SSH: un protocollo integrato nel terminale di linux con cui collegarsi a server o pc distanti. Per connetterci alla nostra VPS apriamo un terminale su un qualsiasi nostro pc e diamo il comando:  
  
`ssh [nome utente]@[indirizzo ip]`  
  
un esempio potrebbe essere: ssh root@192.34.33.25 (root è solitamente il nome utente mentre il numero seguente è l'indirizzo IP del server, solitamente è possibile trovarlo nelle informazioni della macchina da voi acquistata sul sito di hosting). Una volta dato il comando basterà inserire la password precedentemente impostata per fare l'accesso al server.  
  
Una volta connessi in SSH possiamo dare il comando:  
  
`sudo apt update && sudo apt upgrade -y`  
  
in modo da aggiornare tutti i pacchetti del nostro sistema operativo.  
In questa guida andremo a seguire un setup per la sicurezza del nostro server semplice e minimale (in modo che si adatti a tutti gli utenti), se volete usare setup più avanzati vi consiglio di effettuare il login sul proprio server utilizzando una chiave pubblica ssh (trovate come fare nella sezione su SSH della [guida al Linux hardening](/linux-hardening#autenticazione)).  
  
Andiamo infine a dare il comando:  
  
`sudo apt install fail2ban`  
  
per andare ad installare questo leggerissimo software che permette di limitare l'accesso in caso di troppe password errate sul nostro server (e quindi migliorare leggermente la sicurezza di esso).

Occhi aperti se avete scelto Debian 12: lì fail2ban cerca i log di SSH nel file `/var/log/auth.log`, che di default non esiste più, e il servizio non parte. Su Debian 13 e su Ubuntu funziona subito dopo l'installazione.

## Setup della VPN

Ora che abbiamo effettuato tutte le procedure preliminari per rendere più sicura e aggiornata la nostra VPS possiamo procedere al vero setup, andiamo ad installare WireGuard con i seguenti comandi:  

Questo script è una soluzione di convenienza mantenuta da terzi: prima di eseguirlo, verificate sempre che il repository sia ancora attivo e coerente con il setup che volete realizzare.

```bash
curl -O https://raw.githubusercontent.com/angristan/wireguard-install/master/wireguard-install.sh
chmod +x wireguard-install.sh
./wireguard-install.sh
```

Lo script vi farà alcune domande: per quasi tutte va bene il valore proposto, compreso l'indirizzo del server dentro la VPN (10.66.66.1), che ci servirà più avanti. Segnatevi la porta di WireGuard, perché di default lo script ne sceglie una casuale (tra 49152 e 65535). Quando vi chiede quali DNS devono usare i client scegliete "Custom", scrivete 10.66.66.1 come primo DNS e lasciate vuoto il secondo: così i dispositivi useranno il Pi-Hole che installiamo tra poco. Alla fine lo script crea il primo client e vi mostra il suo QR code.

a questo punto andiamo anche ad installare pi-hole (il software che useremo come filtro pubblicità, tracker e analytics):

`curl -sSL https://install.pi-hole.net | bash`

durante l'installazione scegliete come interfaccia di rete "wg0", usate l'opzione custom dns (non così importante, la andiamo comunque a sovrascrivere dopo) e completate il wizard. Al termine dell'installazione, impostiamo la password per accedere all'interfaccia web:

`pihole setpassword`

Salvatevi la password scelta, ci servirà in seguito.

Andiamo ora ad installare unbound, un software per avere un DNS resolver locale veloce (per fare una semplificazione ci servirà per avere il nostro setup finale completo, efficiente e veloce).

`sudo apt install unbound`

ed andiamo a configurarlo con:

`nano /etc/unbound/unbound.conf.d/pi-hole.conf`

Incollate questa configurazione all'interno del file:

```yaml
server:
    verbosity: 0
    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes
    do-ip6: yes
    prefer-ip6: no
    harden-glue: yes
    harden-dnssec-stripped: yes
    use-caps-for-id: no
    edns-buffer-size: 1232
    prefetch: yes
    prefetch-key: yes
    minimal-responses: yes
    cache-min-ttl: 300
    cache-max-ttl: 86400
    serve-expired: yes
    msg-cache-size: 50m
    rrset-cache-size: 100m
    num-threads: 1
    so-reuseport: yes
    so-rcvbuf: 4m
    so-sndbuf: 4m
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
    private-address: fd00::/8
    private-address: fe80::/10
```

andiamo quindi a riavviare unbound:

`sudo systemctl restart unbound`

Se usate Debian c'è un passaggio in più, richiesto dalla documentazione ufficiale di Pi-hole: il servizio `unbound-resolvconf` può riscrivere il file `/etc/resolv.conf` del server puntando a unbound senza la porta 5335, e la risoluzione DNS della VPS smette di funzionare come dovrebbe. Controllate se è attivo con:

`systemctl is-active unbound-resolvconf.service`

Se la risposta è `active`, disattivatelo e ripulite la sua configurazione:

```bash
sudo systemctl disable --now unbound-resolvconf.service
sudo sed -Ei 's/^unbound_conf=/#unbound_conf=/' /etc/resolvconf.conf
sudo rm /etc/unbound/unbound.conf.d/resolvconf_resolvers.conf
sudo systemctl restart unbound
```

a questo punto abbiamo correttamente preparato il dns locale. Andiamo a configurare Pi-hole per usare unbound come DNS upstream. In Pi-hole v6 la configurazione si gestisce tramite il file `/etc/pihole/pihole.toml`, l'interfaccia web oppure la CLI. Il modo più semplice è usare la CLI di FTL:

```bash
sudo pihole-FTL --config dns.upstreams '["127.0.0.1#5335"]'
sudo pihole-FTL --config dns.listeningMode 'LOCAL'
sudo pihole-FTL --config dns.dnssec 'false'
sudo pihole-FTL --config webserver.acl '+127.0.0.1,+[::1],+10.66.66.0/24'
sudo systemctl restart pihole-FTL
```

Questi comandi dicono a Pi-hole di usare unbound (porta 5335) come unico DNS upstream e di rispondere solo ai dispositivi delle reti collegate direttamente al server (come quella della VPN), così non diventa un DNS aperto a tutto Internet. Il DNSSEC lo lasciamo spento su Pi-hole perché la validazione la fa già unbound. Se preferite potete impostare lo stesso valore anche dalla web UI (**Settings → DNS**), ma in Pi-hole v6 i vecchi comandi `pihole -a` della versione 5 non esistono più.

La riga con `webserver.acl` è una questione di sicurezza. Il pannello web di Pi-hole di default risponde anche sull'IP pubblico della VPS, in semplice HTTP: chiunque potrebbe provare a indovinare la password, e la vostra viaggerebbe in chiaro ogni volta che fate il login. Con questa regola il pannello accetta solo il server stesso e i dispositivi collegati alla VPN (la rete 10.66.66.0/24 creata dallo script). Se durante l'installazione di WireGuard avete cambiato l'indirizzo del server, adattate la rete di conseguenza.

## Esportazione delle configurazioni

Andiamo ora ad attivare la configurazione sui nostri dispositivi. Iniziamo dai telefoni:  
  
Installiamo sul nostro dispositivo l'applicazione [WireGuard](https://www.wireguard.com/install/), una volta fatto apriamo il terminale della nostra VPS e diamo il comando:  
  
`bash wireguard-install.sh`  
  
selezioniamo "Add a new client" e diamo un nome a scelta (in alternativa potete usare direttamente `./wireguard-install.sh client add nome`). Ora ci verrà mostrato un QRcode, con la nostra app mobile di WireGuard andiamo a scannerizzarlo, dopo averlo fatto ci dovrebbe mostrare una schermata del genere:  

![Configurazione del client WireGuard nell'app mobile, con i campi DNS servers ed Endpoint](wireguard.webp)

  
Nella sezione "DNS servers" deve esserci 10.66.66.1, cioè il Pi-Hole raggiunto dentro la VPN (se durante l'installazione avete lasciato il DNS proposto dallo script, correggetelo qui a mano). Verifichiamo poi che nella sezione "Endpoint" sia presente l'indirizzo IP pubblico della VPS seguito da ":" e dal numero della porta che vi siete segnati durante l'installazione (ad esempio ":51820"), fatto questo ci basterà salvare e attivare la VPN!  
  
Per i pc la procedura è simile, ci basterà installare WireGuard, generare la configurazione sulla VPS (usate il comando spiegato sopra, nella procedura android), per poi copiarla nel pc:

*   Su Windows, la configurazione è da inserire nell'interfaccia grafica di WireGuard
*   Su Linux, la configurazione è da salvare in un file con estensione .conf nella cartella /etc/wireguard (ad esempio, vpn.conf), per poi attivare la VPN col comando da terminale:  
      
    `sudo wg-quick up {nome del file .conf}`  
      
    mentre per spegnerla:  
      
    `sudo wg-quick down {nome del file .conf}`

  
anche su pc, prestiamo attenzione ad avere 10.66.66.1 come DNS e l'indirizzo IP pubblico del nostro server nell'Endpoint.

## Configurazione PiHole e AdLists

La parte a riga di comando è ormai finita, ce l'hai fatta guerriero! 🎉
A livello teorico in questo momento è già tutto funzionante, andiamo però ad aggiungere dei filtri per la pubblicità!
Con la VPN attiva sul dispositivo che state usando, aprite un browser qualsiasi e nella barra di ricerca digitate:

`http://10.66.66.1/admin`

È l'indirizzo del server dentro la VPN: la pagina passa nel tunnel cifrato di WireGuard, mentre dall'IP pubblico il pannello rifiuta l'accesso, grazie alla regola `webserver.acl` impostata prima.

A questo punto dovreste vedere la pagina di login di Pi-Hole (il nostro sistema di filtro pubblicità, tracker e analytics). Usate la password che avete impostato con `pihole setpassword`. Una volta effettuato l'accesso, andiamo nella sezione **Group Management → Lists** (nel menu laterale) ed aggiungiamo delle liste di vari domain da bloccare. Di questo argomento si può discorrere ore, il concetto di base è che se aggiungiamo decine di fonti a caso bloccheremo tantissimo...troppo, andando quindi a far smettere di funzionare molti siti web o funzioni di applicazioni su nostri dispositivi. Conviene usare poche liste, aggiornate e tendenzialmente fatte da persone di cui ci fidiamo almeno parzialmente. Vi lascio qua sotto alcune delle principali e più famose, in caso vogliate ampliare la sezione vi lascio l'onere di farlo in autonomia in quanto in base alle configurazioni ci potrebbero essere diversi pro o contro.

```text
https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
https://adaway.org/hosts.txt
https://v.firebog.net/hosts/AdguardDNS.txt
https://v.firebog.net/hosts/Easyprivacy.txt
```

Una volta inserite le varie blocklist, andate su **Tools → Update Gravity** e avviate l'aggiornamento per attivare le liste. In caso di problemi con alcuni siti (io per esempio in passato con alcune liste avevo avuto problemi con i link "t.co" di twitter) basterà aggiungere il sito nella sezione **Group Management → Domains** come dominio consentito (Allow) in modo da escluderlo dai siti da bloccare. Ogni volta che modificate le liste andate poi a fare Update Gravity per renderle effettive.

## Test di funzionamento

Ora che abbiamo pronta e attiva la nostra VPN andiamo a testare che funzioni tutto correttamente. Prima di tutto su un qualsiasi browser visitiamo il sito [VPN testing](https://vpntesting.com/) e avviamo un test. Verificate che tutti gli indirizzi IP e localizzazioni che vi vengono mostrate a schermo non siano quelle del vostro paese di origine ma del server VPN.  
  
Se tutto è corretto procediamo al test, non della VPN stessa, ma dell' adblocker, visitando il sito [AdBlock test](https://adblock.turtlecute.org/). Se il punteggio finale è nella zona verde (dal 61% in su) vuol dire che tutto funziona correttamente (aggiungendo più o meno blacklist a Pi-Hole i risultati di questo test potrebbero variare). Prestate attenzione a disattivare temporaneamente eventuali estensioni di AdBlock del vostro browser per non avere risultati falsati. Anche il browser che utilizzate potrebbe influire sui risultati del test.  
  
Se entrambe le prove vengono passate correttamente sei un vero drago e sei riuscito a seguire perfettamente questa guida!! 🐉

## Conclusioni

Questo è uno dei tanti set-up possibili per crearsi un server VPN. Come ogni tipo di configurazione è possibile eseguire modifiche per adattare il servizio ai propri trade-off. Quello presentato in questa guida è, a mio parere, un buon bilanciamento tra sicurezza, funzionalità e privacy. Se hai proposte di miglioramento, hai trovato errori puoi aiutarmi e far sentire la tua voce sul [repository github](https://github.com/Turtlecute33/Turtlecute-papermod).

{{< cta type="bottom" title="Ti serve anche un telefono sicuro?" text="Vendo Pixel con GrapheneOS pre-installato e SIM senza KYC. Il complemento perfetto alla tua VPN self-hosted." url="https://shop.priorato.org" button="Vai allo Shop" icon="📱" >}}

---

## Guide Correlate

- **[Nodo Tor: Setup Completo](/tor)**: Contribuisci alla rete Tor installando il tuo relay
- **[Come Creare un Threat Model](/threat-model)**: Il primo passo per proteggere la tua privacy
- **[Privacy su Android](/android)**: Configurazione completa per un telefono de-googled
- **[La Guida Definitiva su GrapheneOS](/graphene)**: Il miglior sistema operativo per la privacy mobile
