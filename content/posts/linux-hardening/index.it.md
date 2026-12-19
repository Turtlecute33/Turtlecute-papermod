---
title: "Linux Hardening: Guida Completa alla Sicurezza"
description: "Guida completa al Linux hardening in italiano: scelta della distro sicura, cifratura disco LUKS, firewall, kernel hardening, sandboxing Flatpak e Secure Boot."
summary: "Guida completa al Linux hardening in italiano: scelta della distro sicura, cifratura disco LUKS, firewall, kernel hardening, sandboxing Flatpak e Secure Boot."
keywords: ["linux hardening", "linux sicurezza", "hardening linux italiano", "linux security", "sicurezza linux guida", "linux distro privacy", "fedora hardening", "secureblue", "debian sicurezza", "qubes os", "qubes os sicurezza", "linux firewall", "cifratura disco linux", "LUKS cifratura", "flatpak sicurezza", "kernel hardening", "secure boot linux", "linux desktop sicuro", "hardening kernel linux", "wayland sicurezza"]
author: "Turtlecute"
date: 2026-03-10
lastmod: 2026-12-19
url: /linux-hardening
images: ["/linux-hardening/cover.webp"]
series: ["Privacy Digitale", "Sicurezza"]
topics: ["privacy-security"]
cover:
  image: "cover.webp"
  relative: true
faq:
  - question: "Qual è la distribuzione Linux più sicura?"
    answer: "Non esiste una risposta universale. Fedora Workstation e le sue varianti Atomic offrono un ottimo equilibrio tra sicurezza, aggiornamenti e usabilità. secureblue è un'opzione ancora più hardened basata su Fedora Atomic. Debian è la base più solida e a bassa manutenzione se preferite la stabilità. Per l'isolamento estremo tramite compartimentazione c'è Qubes OS, mentre per l'anonimato Whonix resta il riferimento."
  - question: "Linux è più sicuro di Windows o macOS?"
    answer: "Linux offre più controllo e trasparenza, ma non è automaticamente più sicuro. Senza hardening, un sistema Linux desktop può essere meno protetto di un Windows 11 o macOS aggiornato. La sicurezza dipende dalla configurazione e dalle abitudini dell'utente."
  - question: "Devo usare una rolling release per sicurezza?"
    answer: "Tendenzialmente sì. Le rolling release ricevono patch di sicurezza più velocemente perché aggiornano i pacchetti alla versione upstream invece di fare backport. Fedora e openSUSE Tumbleweed sono buone scelte con questo approccio."
  - question: "Il full disk encryption rallenta il computer?"
    answer: "L'impatto sulle prestazioni con hardware moderno è trascurabile (1-3%). I processori recenti hanno istruzioni AES hardware che rendono la cifratura quasi trasparente. È uno dei setup di sicurezza più importanti e con il minor trade-off."
  - question: "Cosa cambia tra Flatpak e Firejail per il sandboxing?"
    answer: "Flatpak isola le applicazioni con namespace e permessi granulari, ed è la soluzione consigliata per la maggior parte degli utenti. Firejail è utile per le app non disponibili come Flatpak, ma è un binario SUID con una superficie d'attacco più ampia. Usate Flatpak dove possibile."
  - question: "Come faccio a verificare che il mio Linux sia hardened?"
    answer: "Usate Lynis (sudo lynis audit system) per un audit completo. Verificate manualmente che il firewall sia attivo, SELinux/AppArmor sia in enforcing, i parametri kernel siano applicati (cat /proc/cmdline) e che non ci siano servizi non necessari in ascolto (ss -tulnp)."
howto:
  name: "Come fare hardening di un sistema Linux desktop"
  description: "Procedura per scegliere una distribuzione sicura, cifrare il disco, configurare rete, kernel, sandboxing, Secure Boot, servizi e verifiche di sicurezza."
  totalTime: "PT3H"
  supply:
    - "Computer compatibile con Linux"
    - "Distribuzione Linux aggiornata"
    - "Backup dei dati"
  tool:
    - "LUKS"
    - "Firewall"
    - "Flatpak"
    - "Lynis"
  steps:
    - name: "Scegliere la distribuzione"
      text: "Preferisci distribuzioni aggiornate, con SELinux o AppArmor, buoni rollback e supporto Wayland."
      url: "/linux-hardening#scelta-distro"
    - name: "Installare con cifratura disco"
      text: "Abilita LUKS, configura swap sicuro e scegli username e hostname non identificanti."
      url: "/linux-hardening#installazione"
    - name: "Configurare rete e firewall"
      text: "Imposta firewall, DNS sicuro, randomizzazione MAC e sincronizzazione oraria affidabile."
      url: "/linux-hardening#rete"
    - name: "Applicare hardening kernel"
      text: "Configura sysctl, parametri di boot, moduli kernel e mitigazioni di memoria."
      url: "/linux-hardening#kernel"
    - name: "Isolare le applicazioni"
      text: "Preferisci Flatpak, configura permessi granulari e valuta Firejail o MAC solo dove necessario."
      url: "/linux-hardening#sandboxing"
    - name: "Verificare il setup"
      text: "Controlla firewall, servizi, parametri kernel, sandbox e audit con tool dedicati."
      url: "/linux-hardening#verifica"
---

> **TL;DR**: In questa guida imparerai:
> - Come scegliere la distribuzione Linux giusta per le tue esigenze di sicurezza e privacy
> - Come configurare cifratura disco, firewall e hardening del kernel fin dall'installazione
> - Come isolare le applicazioni con Flatpak, Firejail e sandboxing avanzato
> - Come verificare che il tuo sistema sia effettivamente protetto con test pratici

## Sintesi

Il Linux hardening consiste nel ridurre superficie d'attacco e impatto di una compromissione: distro aggiornata, cifratura disco, firewall, DNS sicuro, kernel hardening, sandboxing delle app, Secure Boot, controllo dei servizi e audit periodici. Linux non è sicuro automaticamente: diventa più robusto quando queste misure sono configurate in modo coerente.

Il mondo Linux è spesso dipinto come un paradiso di sicurezza: basta installare una distro qualsiasi e magicamente sei al sicuro da tutto. La realtà è un po' diversa. Un sistema Linux desktop, senza le giuste configurazioni, può essere sorprendentemente vulnerabile. La buona notizia? Con le conoscenze giuste e un po' di pazienza potete trasformare il vostro setup in una vera fortezza.

Questa guida vi accompagnerà passo dopo passo: dalla scelta della distribuzione giusta fino alla configurazione di ogni aspetto di sicurezza. Non sarà una passeggiata, ma alla fine avrete un sistema di cui potrete fidarvi davvero.

Ricordate che la sicurezza è un processo, non un prodotto. Non esiste il setup perfetto, ma esiste il setup *giusto per voi*, e per trovarlo il punto di partenza è il vostro [threat model](/threat-model). Ogni sezione di questa guida presenta pro e contro, così potete decidere cosa ha senso nel vostro caso specifico.

La guida è aperta a miglioramenti e consigli. Se volete contribuire, segnalare errori o proporre aggiunte, fate una pull request su [GitHub](https://github.com/Turtlecute33/Turtlecute-papermod).

![I layer di sicurezza che configureremo in questa guida: dalla sicurezza fisica fino al sandboxing delle applicazioni](defense-layers.svg)

## Perché usare Linux per la sicurezza? {#perche-linux style="color: white;"}

Prima di tutto: perché dovreste usare Linux? Non per partito preso, ma per ragioni concrete.

### Trasparenza e controllo

Linux è open source. Questo significa che il codice sorgente è visibile, verificabile e modificabile da chiunque. Quando Microsoft o Apple dicono "non raccogliamo i tuoi dati", dovete fidarvi sulla parola. Con Linux, potete verificare. Non è una garanzia assoluta (nessuno legge milioni di righe di codice per hobby), ma la possibilità di audit è un vantaggio enorme.

Il controllo è totale: decidete voi cosa gira sul vostro sistema, quali servizi sono attivi, cosa comunica con l'esterno. Nessun aggiornamento forzato, nessuna telemetria nascosta, nessun bloatware preinstallato.

### I limiti da conoscere

Occhi aperti: Linux desktop non è automaticamente più sicuro di Windows o macOS. Anzi, in alcuni aspetti è *meno* protetto out of the box:

- **Sandboxing delle applicazioni**: macOS e Windows hanno meccanismi di isolamento delle app molto più maturi. Su Linux desktop tradizionale, un'applicazione ha accesso quasi completo al vostro sistema
- **Secure Boot**: l'implementazione su Linux è ancora in fase di maturazione rispetto a Windows
- **Driver e firmware**: il supporto hardware può essere più limitato, e driver non ufficiali possono introdurre vulnerabilità
- **Superficie d'attacco del desktop**: X11 (il vecchio protocollo grafico, ormai rimpiazzato da Wayland sulla maggior parte delle distro) era un colabrodo dal punto di vista della sicurezza, dato che qualsiasi finestra poteva registrare lo schermo, catturare input e iniettare comandi in altre finestre

Detto questo, Linux vi dà gli strumenti per risolvere tutti questi problemi. È solo che dovete configurarli voi. Ed è esattamente quello che faremo in questa guida.

## Scelta della distribuzione Linux sicura {#scelta-distro style="color: white;"}

La scelta della distribuzione è il fondamento di tutto. Una scelta sbagliata qui può rendere inutile tutto il lavoro successivo. Vediamo i criteri che contano davvero.

### Rolling release vs fixed release

Questo è un punto su cui c'è molta confusione. Molti pensano che le distribuzioni "stabili" (come Debian stable) siano più sicure perché cambiano meno. In realtà è spesso il contrario.

Le distribuzioni fixed release (come Debian) congelano le versioni dei pacchetti e applicano solo patch di sicurezza tramite backport. Il problema? Non tutte le fix di sicurezza ricevono un CVE (un identificativo ufficiale), e quindi non vengono mai portate nella distribuzione. Inoltre, il processo di backporting può esso stesso introdurre bug, e in generale ogni modifica che la distro fa al codice originale è un rischio in più. Debian stessa ne ha avuto la prova con il famoso caso DSA-1571: una modifica fatta solo da Debian al pacchetto OpenSSL rese prevedibili le chiavi crittografiche generate dal sistema.

Le distribuzioni rolling o semi-rolling (come Fedora, openSUSE Tumbleweed, Arch) aggiornano i pacchetti alla versione upstream. Questo significa che ricevete le fix di sicurezza come le ha scritte lo sviluppatore originale, senza modifiche intermedie.

![Confronto tra il modello rolling release e fixed release: le rolling ricevono patch continue, le fixed hanno finestre di vulnerabilità tra un backport e l'altro](rolling-vs-fixed.svg)

**Il mio consiglio**: se avete paura degli aggiornamenti frequenti, scegliete una distribuzione che offra meccanismi di rollback (come Fedora con dnf history o openSUSE con Btrfs snapshots). Così avete il meglio di entrambi i mondi: pacchetti aggiornati e la possibilità di tornare indietro se qualcosa si rompe.

### Desktop environment: perché GNOME

I due desktop environment che consiglio dal punto di vista della sicurezza sono **GNOME** e **KDE Plasma**, e il motivo principale è che entrambi supportano pienamente **Wayland**.

La buona notizia è che ormai la maggior parte delle distribuzioni principali (Fedora, Ubuntu, openSUSE, ecc.) usa Wayland come protocollo grafico di default. Wayland è il successore di X11 e risolve uno dei problemi di sicurezza più gravi del desktop Linux: con il vecchio X11, qualsiasi finestra poteva registrare lo schermo, catturare i tasti premuti e iniettare input in altre finestre, rendendo praticamente inutile qualsiasi tentativo di sandboxing.

Con Wayland le applicazioni sono isolate tra loro a livello grafico. Sia GNOME che KDE Plasma implementano un sistema di permessi per i protocolli privilegiati (come la cattura dello schermo): le app devono chiedere il permesso e l'utente deve autorizzarle esplicitamente.

**GNOME** è la scelta più minimale e opinionata: meno opzioni di configurazione ma un'esperienza coerente e ben integrata con le tecnologie di sicurezza. È il default su Fedora Workstation e Ubuntu.

**KDE Plasma** è l'alternativa per chi preferisce un desktop più personalizzabile e ricco di funzionalità. Il supporto Wayland in KDE Plasma è ormai maturo e stabile, ed è il default su Fedora KDE Plasma Desktop (diventata un'edizione ufficiale di Fedora) e openSUSE. Se vi piace avere il controllo totale sull'aspetto e il comportamento del vostro desktop, KDE è un'ottima scelta senza compromessi di sicurezza.

**!ATTENZIONE!** Se per qualche motivo state ancora usando un desktop environment con X11 (alcune distro meno aggiornate o configurazioni custom), molte delle protezioni descritte in questa guida (specialmente il sandboxing) saranno significativamente meno efficaci. Verificate di star usando Wayland con il comando `echo $XDG_SESSION_TYPE` (deve restituire `wayland`).

### Distribuzioni consigliate

Dopo aver analizzato decine di distribuzioni, ecco quelle che consiglio in base a diversi profili di utente.

#### Fedora Workstation: la scelta bilanciata

Fedora è una distribuzione semi-rolling: il kernel e i pacchetti chiave vengono aggiornati frequentemente, mentre GNOME segue il ciclo di release ufficiale. Ogni versione è supportata per circa un anno, con nuove release ogni sei mesi.

**Perché Fedora:**
- Approccio "upstream first": le patch sono minime e sensate
- Tra le prime ad adottare tecnologie moderne (Wayland, PipeWire)
- Il package manager `dnf` supporta rollback e undo delle operazioni
- SELinux attivo e in modalità enforcing di default
- Community enorme e documentazione eccellente

**Contro:**
- Richiede una reinstallazione (o upgrade) ogni 6-12 mesi per restare supportati
- Alcuni pacchetti proprietari richiedono repository aggiuntivi (RPM Fusion)

#### Debian: la base solida sempre pronta all'uso

Se Fedora è l'equilibrio, Debian è la solidità. È il sistema "noioso" nel senso migliore del termine: lo installate, funziona, e continua a funzionare per anni con manutenzione minima. È la base sicura e sempre pronta all'uso da consigliare a chi vuole un desktop affidabile senza doverci mettere mano di continuo.

**Perché Debian:**
- Stabilità leggendaria: i pacchetti vengono testati a fondo prima di entrare in stable, le sorprese sono rare
- Il Security Team di Debian è tra i più reattivi nel rilasciare aggiornamenti per le vulnerabilità tracciate
- Manutenzione ridotta al minimo: niente reinstallazioni frequenti, niente aggiornamenti che rompono il sistema dall'oggi al domani
- AppArmor attivo di default e una delle community più grandi e documentate del mondo Linux
- È la base di moltissimi altri progetti (Ubuntu, Whonix, Tails), quindi profili di sicurezza e guide abbondano

**Contro:**
- Come spiegato nella sezione [rolling vs fixed](#scelta-distro), il modello a pacchetti congelati significa che alcune fix di sicurezza senza CVE non arrivano mai in stable
- I pacchetti sono più vecchi: se vi serve l'ultima versione di un software dovrete affidarvi ai backport o ai Flatpak

Per smussare il ritardo sulle fix upstream, installate le applicazioni più esposte (browser su tutti) via Flatpak: così restano aggiornate indipendentemente dal ciclo di Debian, mentre il sistema base vi dà la stabilità che cercate.

#### Fedora Atomic Desktops: il futuro immutabile

Le varianti Atomic di Fedora (Silverblue per GNOME, Kinoite per KDE) usano un approccio immutabile: il sistema base è in sola lettura e gli aggiornamenti vengono scaricati come immagini complete prima di essere applicati.

Questo significa che un aggiornamento non può fallire a metà lasciandovi con un sistema rotto. Se qualcosa va storto, un singolo riavvio vi riporta allo stato precedente. Le applicazioni si installano principalmente via Flatpak (sandboxate) o container (Toolbox/Distrobox).

**Contro:**
- Flusso di lavoro diverso dal Linux tradizionale (richiede adattamento)
- Alcuni software non disponibili come Flatpak richiedono workaround
- La dipendenza da GRUB impedisce l'uso di Unified Kernel Images (limitando il Secure Boot avanzato)

#### secureblue: hardening automatico

secureblue è basato su Fedora Atomic e aggiunge un layer di hardening significativo:

- **Trivalent**: un browser basato su Chromium, ispirato a Vanadium di [GrapheneOS](/graphene) e con le sue patch utili su desktop
- **Hardened Malloc**: l'allocatore di memoria di GrapheneOS applicato a tutto il sistema
- Configurazioni di sicurezza del kernel pre-applicate
- Blacklist di moduli kernel non necessari

È la distribuzione che vi consiglio se volete il massimo della sicurezza con il minimo sforzo di configurazione manuale. L'unico trade-off è che dovete fidarvi di un progetto aggiuntivo oltre a Fedora.

#### openSUSE Aeon: rolling e immutabile

L'alternativa rolling release nel mondo immutabile. Usa Btrfs con snapshot transazionali: gli aggiornamenti vengono applicati a uno snapshot e attivati solo al riavvio, con la possibilità di tornare indietro in qualsiasi momento.

Ha un set di pacchetti base minimale (riduce la superficie d'attacco) e il sistema è montato in sola lettura.

#### Qubes OS: sicurezza per compartimentazione

Qubes OS parte da un presupposto diverso da tutte le altre: invece di indurire un singolo sistema, isola ogni attività in macchine virtuali separate (chiamate "qube") grazie all'hypervisor Xen. Il browser per la banca, il lavoro, le attività personali e i download non fidati girano in compartimenti distinti che non possono vedersi tra loro.

Se un qube viene compromesso, il danno resta confinato lì dentro: il malware non può raggiungere gli altri compartimenti né il sistema sottostante. I qube usa e getta (disposable) si distruggono alla chiusura, ideali per aprire un allegato sospetto senza rischi. È la base sicura "pronta all'uso" per chi mette l'isolamento davanti a tutto: arriva già con template configurati e l'integrazione Whonix per instradare interi qube attraverso Tor.

**Perché Qubes:**
- Compartimentazione per design: l'isolamento non è un'aggiunta, è il cuore del sistema
- Template pronti all'uso (Fedora, Debian) che aggiornate una volta sola per tutti i qube derivati
- Integrazione nativa con Whonix per il traffico via Tor
- È il sistema raccomandato a chi ha le esigenze di sicurezza più estreme

**Contro:**
- Requisiti hardware importanti: servono molta RAM (il minimo ufficiale è 6 GB, ma 16 GB, quelli consigliati, sono a mio parere il minimo ragionevole) e una CPU con virtualizzazione
- Curva di apprendimento ripida: il modello a qube richiede un cambio di mentalità
- Il supporto hardware (specialmente GPU e periferiche particolari) può dare problemi

#### Whonix: per l'anonimato

Se il vostro obiettivo è l'anonimato (non solo la privacy), Whonix è il riferimento. Funziona come due macchine virtuali: una Workstation dove lavorate e un Gateway che instrada tutto il traffico attraverso [Tor](/tor).

Anche se un malware compromette la Workstation, non può scoprire il vostro vero indirizzo IP perché tutto il networking passa dal Gateway. Include anche keystroke anonymization, boot clock randomization e parametri kernel hardened.

![Schema dell'architettura Whonix: la VM Workstation comunica solo con la VM Gateway, che instrada tutto il traffico attraverso la rete Tor](whonix-architecture.svg)

**Contro:**
- Basato su Debian (pacchetti più vecchi)
- Richiede virtualizzazione (prestazioni ridotte)
- Non adatto come sistema operativo principale

![Diagramma di scelta della distribuzione Linux in base al livello di esperienza e alle priorità di sicurezza](distro-flowchart.svg)

### Distribuzioni da evitare

Alcune distribuzioni sono spesso consigliate per motivi sbagliati:

- **Kali Linux, BlackArch, Parrot OS**: sono strumenti per penetration testing, *non* sistemi sicuri per uso quotidiano. Hanno tool offensivi preinstallati e una configurazione pensata per chi fa test di sicurezza. Usarli come desktop quotidiano è come guidare un'ambulanza per andare a fare la spesa
- **Distribuzioni con kernel Linux-libre**: rimuovono le mitigazioni di sicurezza per il microcode proprietario e sopprimono gli avvisi di vulnerabilità CPU. Per motivi ideologici sacrificano la vostra sicurezza concreta
- **Manjaro**: tiene indietro i pacchetti rispetto ad Arch senza un vero vantaggio di stabilità, creando una finestra di vulnerabilità inutile

## Installazione sicura di Linux con cifratura disco {#installazione style="color: white;"}

Ok, avete scelto la vostra distribuzione. Ora vediamo come installarla nel modo corretto fin dall'inizio. Alcune di queste configurazioni non possono essere fatte dopo, quindi occhi aperti e attenzione al massimo!

### Cifratura completa del disco (LUKS)

È fondamentale abilitare la cifratura completa del disco durante l'installazione. Con LUKS (Linux Unified Key Setup) tutti i dati sul vostro disco vengono cifrati: se qualcuno ruba il vostro laptop, senza la password non potrà leggere nulla.

**!ATTENZIONE!** Se non abilitate la cifratura durante l'installazione, la strada più sicura sarà fare il backup di tutti i dati e reinstallare da zero. Esiste anche una procedura per cifrare un disco già in uso (`cryptsetup reencrypt --encrypt`), ma è delicata e la documentazione stessa impone un backup affidabile prima di lanciarla.

Durante l'installazione, quando arrivate al partizionamento:

1. Scegliete l'opzione di cifratura del disco (su Fedora si chiama "Encrypt my data")
2. Impostate una passphrase lunga e complessa (questa è la chiave del vostro regno)
3. Se configurate LUKS a mano, potete valutare l'opzione `--integrity` di cryptsetup per avere cifratura autenticata (gli installer grafici di solito non la offrono)

Per chi vuole il massimo: la cifratura autenticata verifica che i dati non siano stati manomessi, non solo che siano illeggibili. È un layer di protezione aggiuntivo contro attacchi fisici sofisticati, ma sappiate che la documentazione di cryptsetup la definisce ancora sperimentale.

![Schema del funzionamento di LUKS: il disco fisico contiene dati cifrati, il LUKS header gestisce le chiavi, e solo con la passphrase corretta si sblocca il volume](luks-layers.svg)

### Swap cifrato

Lo swap è un'area del disco usata come memoria aggiuntiva quando la RAM è piena. Il problema? Può contenere dati sensibili (password, chiavi di cifratura, documenti aperti) in chiaro.

Le opzioni sono due:

- **Swap cifrato**: configuratelo durante il partizionamento insieme a LUKS
- **ZRAM**: usa la RAM compressa invece del disco. Fedora lo usa di default ed è l'opzione preferibile, più veloce e nessun dato sensibile finisce su disco

### Partizionamento con opzioni di mount sicure

Questa è una rifinitura opzionale, non un requisito: se siete all'inizio potete saltarla senza sensi di colpa. L'idea è semplice: dite al sistema che certe cartelle non devono mai contenere programmi eseguibili o dispositivi, così se un attaccante riuscisse a scrivere un file malevolo lì dentro non riuscirebbe comunque a lanciarlo. Per chi vuole questo layer in più, ecco le opzioni di mount restrittive da applicare su alcune partizioni:

| Partizione | Opzioni | Effetto |
|-----------|---------|---------|
| `/boot` | `nodev,noexec,nosuid` | Impedisce esecuzione di codice nella partizione di boot |
| `/boot/efi` | `nodev,noexec,nosuid` | Protegge la partizione EFI |
| `/var` | `nodev,nosuid` | Limita i permessi sulla partizione dei dati variabili |

> **Attenzione!** Non aggiungete `noexec` a `/home` o `/root` perché romperebbe Flatpak e Snap. Allo stesso modo, evitate `noexec` su `/var/tmp` se usate Arch (le build AUR fallirebbero).

Queste opzioni non sono infallibili (`noexec` è relativamente facile da aggirare), ma aggiungono un layer di difesa in profondità che può bloccare attacchi automatizzati.

### Username e hostname generici

Un dettaglio che molti trascurano: il vostro username e hostname vengono trasmessi in vari modi sulla rete e possono essere usati per identificarvi.

- Usate un username generico come `user` invece del vostro nome
- Impostate l'hostname a `localhost`:

```bash
sudo hostnamectl hostname "localhost"
```

## Hardening post-installazione: aggiornamenti e configurazione base {#post-installazione style="color: white;"}

Installazione completata, disco cifrato, partizioni configurate. Ora inizia il vero lavoro di hardening.

### Aggiornamenti e microcode

Prima di tutto, aggiornate il sistema:

```bash
# Fedora
sudo dnf upgrade --refresh

# Debian/Ubuntu
sudo apt update && sudo apt upgrade -y

# Arch
sudo pacman -Syu
```

Poi assicuratevi di avere il microcode della CPU installato. Il microcode è firmware che corregge bug e vulnerabilità direttamente nel processore. Senza di esso, siete vulnerabili a tutta una serie di attacchi hardware (Spectre, Meltdown e compagnia).

```bash
# Fedora (incluso di default)
# Verificate con:
rpm -qa | grep -iE 'microcode|ucode'

# Debian
sudo apt install intel-microcode   # per CPU Intel
sudo apt install amd64-microcode   # per CPU AMD

# Arch
sudo pacman -S intel-ucode   # per CPU Intel
sudo pacman -S amd-ucode     # per CPU AMD
```

### Aggiornamenti firmware

Molti dispositivi hanno firmware aggiornabile che può contenere fix di sicurezza. Usate `fwupd`:

```bash
sudo fwupdmgr refresh
sudo fwupdmgr update
```

Da `fwupd` passano anche gli aggiornamenti dei certificati del Secure Boot. Nel 2026 sono scaduti i certificati Microsoft del 2011 con cui è firmato il bootloader (shim) di quasi tutte le distro: il PC continua ad avviarsi, ma le versioni future di shim firmate solo con i certificati nuovi del 2023 non partiranno con il Secure Boot attivo se il firmware non li ha ricevuti.

### Disabilitare la telemetria

Alcune distribuzioni raccolgono dati anonimi sull'uso. Anche se le intenzioni sono buone, meno dati condividete e meglio è:

```bash
# Fedora: disabilita il conteggio installazioni
# (scrive un override in /etc/dnf/repos.override.d/, i file dei repository restano intatti;
# se dnf risponde "Unknown argument", prima installate dnf5-plugins)
sudo dnf config-manager setopt '*.countme=0'

# Fedora Atomic (Silverblue, Kinoite, secureblue): il conteggio è un timer a parte
sudo systemctl mask --now rpm-ostree-countme.timer

# openSUSE: svuota l'identificativo anonimo
sudo truncate -s 0 /var/lib/zypp/AnonymousUniqueId
```

### Configurare umask restrittivo

L'umask controlla i permessi di default dei nuovi file. Il valore di default (`022`) crea file leggibili da tutti gli utenti del sistema. Con `077`, solo il vostro utente può leggere i file che create:

```bash
# Aggiungete a /etc/profile o /etc/bash.bashrc
umask 077
```

> **Attenzione!** Su openSUSE questo può rompere Snapper. Su Ubuntu, i file dei repository in `/etc/apt/sources.list.d/` devono avere permessi 644, non 600. Verificate dopo l'applicazione.

## Hardening della rete: firewall, DNS e MAC randomization {#rete style="color: white;"}

La rete è uno dei vettori di attacco più comuni. Vediamo come blindarla.

### MAC address randomization

Il MAC address è un identificativo unico della vostra scheda di rete. Ogni volta che vi connettete a un WiFi, il router lo vede e può tracciare la vostra presenza. Randomizzandolo, ogni connessione appare come un dispositivo diverso.

Create il file `/etc/NetworkManager/conf.d/00-macrandomize.conf`:

```ini
[device]
wifi.scan-rand-mac-address=yes

[connection]
wifi.cloned-mac-address=random
ethernet.cloned-mac-address=random
```

Poi riavviate NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

Onestà sui compromessi: la randomizzazione del MAC è ottima per la privacy nelle reti pubbliche, ma in qualche scenario può creare grattacapi. Alcuni portali captive (la pagina di login del WiFi di hotel e aeroporti) si confondono se il MAC cambia di continuo; alcune reti aziendali o universitarie autorizzano i dispositivi proprio in base al MAC e potrebbero non farvi entrare; e a casa, se il router assegna l'IP basandosi sul MAC, ve lo vedrete cambiare a ogni connessione. Se incontrate uno di questi problemi su una rete specifica, dalle impostazioni di quella singola rete in NetworkManager potete fissare un MAC stabile solo lì, lasciando la randomizzazione attiva ovunque altro.

### Firewall

Un firewall è assolutamente obbligatorio. La configurazione che consiglio è restrittiva: blocca tutto il traffico in ingresso tranne quello esplicitamente autorizzato.

#### Fedora/openSUSE (firewalld)

```bash
# Imposta la zona di default a "drop" (blocca tutto)
sudo firewall-cmd --set-default-zone=drop

# Permetti ICMPv6 (necessario per il funzionamento di IPv6)
sudo firewall-cmd --add-protocol=ipv6-icmp --permanent

# Permetti DHCPv6 (necessario per ottenere l'indirizzo IPv6)
sudo firewall-cmd --add-service=dhcpv6-client --permanent

# Applica le regole
sudo firewall-cmd --reload
```

#### Debian/Ubuntu (ufw)

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
```

`ufw` è più semplice di firewalld ma meno flessibile, perché non supporta le zone. Per un desktop è comunque più che sufficiente.

![Schema del funzionamento del firewall in zona drop: tutto il traffico in ingresso viene bloccato, solo le connessioni in uscita sono permesse](firewall-zones.svg)

**Ricordate che** un firewall software non può proteggere contro malware che gira con privilegi elevati sul vostro sistema. È un layer di difesa, non una soluzione completa.

### DNSSEC

Il DNS tradizionale è in chiaro e non autenticato: chiunque nel percorso tra voi e il server DNS può vedere le vostre query e potenzialmente modificare le risposte. DNSSEC aggiunge una firma crittografica alle risposte DNS.

Come attivarlo dipende da chi gestisce il DNS sulla vostra distro. La maggior parte dei desktop moderni (Fedora, Ubuntu e Arch configurato con systemd) usa `systemd-resolved`, e in quel caso bastano poche righe. Per controllare se è il vostro caso: `systemctl status systemd-resolved`.

**Con systemd-resolved** (Fedora, Ubuntu, Arch):

```bash
# Editate /etc/systemd/resolved.conf
# Sotto la sezione [Resolve] impostate:
DNSSEC=yes

# Riavviate il servizio
sudo systemctl restart systemd-resolved
```

> **Attenzione!** Con `DNSSEC=yes`, se il server DNS che state usando non supporta DNSSEC tutte le risoluzioni falliscono e i siti smettono di aprirsi (può capitare con il DNS di qualche Wi-Fi pubblico). In quel caso usate `DNSSEC=allow-downgrade`, che funziona ovunque ma permette a un attaccante di forzare la disattivazione della verifica.

**Senza systemd-resolved** (capita su Debian e su alcune installazioni KDE, dove a gestire la rete è il solo NetworkManager): la strada più pulita è affidare la validazione DNSSEC a un resolver locale come `unbound` (lo usiamo anche nella [guida alla VPN self-hosted](/vpn)), che controlla le firme al posto vostro. È un filo di lavoro in più, ma il risultato di sicurezza è lo stesso.

In ogni caso, assicuratevi di usare un DNS provider che supporti DNSSEC. Per un layer aggiuntivo di privacy, considerate poi DNS-over-TLS o DNS-over-HTTPS.

### Sincronizzazione oraria sicura

NTP, il protocollo standard per la sincronizzazione dell'ora, trasmette in chiaro e senza autenticazione. Un attaccante potrebbe manipolare l'ora del vostro sistema, compromettendo certificati TLS e log.

La soluzione è **Network Time Security (NTS)** con chronyd:

```bash
# Installate chrony (se non già presente)
# Fedora: già incluso
# Debian/Ubuntu:
sudo apt install chrony
```

Editate `/etc/chrony.conf` (su Debian e Ubuntu è `/etc/chrony/chrony.conf`), commentate con `#` le righe `pool` o `server` già presenti e usate server NTS. Un buon riferimento è la configurazione di GrapheneOS:

```text
server time.cloudflare.com iburst nts
server ntppool1.time.nl iburst nts
server nts.netnod.se iburst nts
server ptbtime1.ptb.de iburst nts
server time.dfm.dk iburst nts
server time.cifelli.xyz iburst nts
minsources 3
authselectmode require
```

Il parametro `minsources 3` richiede che almeno 3 sorgenti indipendenti concordino sull'ora, rendendo molto più difficile un attacco. `authselectmode require` fa sì che chrony usi solo le sorgenti autenticate con NTS.

Abilitate il filtro seccomp più restrittivo per chrony (su Debian e Ubuntu è già attivo di default, con `DAEMON_OPTS="-F 1"` in `/etc/default/chrony`):

```bash
# Fedora/Arch: editate /etc/sysconfig/chronyd (Fedora parte da "-F 2", meno restrittivo)
OPTIONS="-F 1"

# Poi riavviate
sudo systemctl restart chronyd
```

Se dopo il riavvio chronyd si chiude da solo (lo vedete con `systemctl status chronyd`), tornate a `-F 2`.

## Hardening del kernel Linux: sysctl, boot e moduli {#kernel style="color: white;"}

Il kernel è il cuore del sistema operativo. Indurirlo significa ridurre drasticamente la superficie d'attacco disponibile a un eventuale malware.

### Parametri sysctl

I parametri sysctl sono delle manopole che regolano il comportamento del kernel mentre il sistema è in funzione: pensateli come le impostazioni di sicurezza del motore del vostro sistema operativo. C'è una buona notizia per chi non vuole impazzire con le differenze tra distribuzioni: questi parametri sono identici ovunque (Fedora, Debian, Arch, openSUSE), perché il kernel è lo stesso e cambia solo il package manager. I comandi di questa sezione valgono quindi per tutte le distro.

Create un file `/etc/sysctl.d/99-hardening.conf` con le configurazioni qui sotto. Le ho divise per categoria così capite a colpo d'occhio cosa fa ciascun gruppo:

```ini
# Protezione rete
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.icmp_echo_ignore_all = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_timestamps = 0

# Protezione kernel
kernel.sysrq = 0
kernel.core_uses_pid = 1
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.perf_event_paranoid = 3
kernel.yama.ptrace_scope = 2
kernel.unprivileged_bpf_disabled = 1
net.core.bpf_jit_harden = 2

# Protezione memoria
vm.mmap_rnd_bits = 32
vm.mmap_rnd_compat_bits = 16
vm.swappiness = 1

# ASLR massimo
kernel.randomize_va_space = 2
```

Applicate con:

```bash
sudo sysctl --system
```

Un paio di avvisi onesti, così non vi spaventate se qualcosa cambia comportamento:

- `net.ipv4.icmp_echo_ignore_all = 1` rende il vostro PC invisibile al comando `ping`. Ottimo per non farsi notare su una rete pubblica, ma se per esempio monitorate i dispositivi di casa proprio col ping, smetteranno di rispondere. In quel caso rimettete `0`.
- `kernel.kptr_restrict = 2` e `kernel.dmesg_restrict = 1` nascondono informazioni interne del kernel. In rarissimi casi qualche tool di debug si lamenta, ma per un uso desktop normale non ve ne accorgerete.
- `kernel.unprivileged_bpf_disabled = 1` può dare fastidio a chi sviluppa software che usa eBPF. Se non sapete cosa sia, non vi riguarda e potete lasciarlo così.

Diciamo che questi parametri coprono le basi. Per una configurazione più completa, potete fare riferimento alla [configurazione sysctl di Kicksecure](https://github.com/Kicksecure/security-misc/tree/master/usr/lib/sysctl.d), mantenuta e aggiornata dal progetto.

{{< cta type="inline" title="Sei già a metà del percorso" text="Hai scelto la distro, cifrato il disco e stai configurando il kernel. Il tuo sistema è già più sicuro del 90% dei desktop là fuori. Ma il PC è solo un pezzo del puzzle. La Guida Privacy Digitale copre tutto il resto: comunicazioni, identità online, dispositivi mobili e abitudini digitali." url="https://shop.priorato.org" button="Completa il Percorso Privacy" icon="🛡️" >}}

### Parametri di boot del kernel

Saliamo di un gradino. Mentre i sysctl si applicano a sistema già avviato, questi parametri vengono letti dal bootloader nel momento dell'accensione e attivano mitigazioni hardware più profonde. È la parte più avanzata della guida: i benefici sono reali, ma alcuni di questi parametri costano in prestazioni, quindi leggete le note prima di copiarli alla cieca. Se siete alle prime armi e volete andare sul sicuro, potete tranquillamente saltare questa sezione e tornarci più avanti: cifratura, firewall e sysctl coprono già la grande maggioranza dei rischi reali.

Dove si mettono questi parametri dipende dal bootloader che usate, non tanto dalla distribuzione in sé:

- **GRUB** (Fedora classica, Debian, Ubuntu, openSUSE e Arch installato con GRUB): si editano in `/etc/default/grub`
- **systemd-boot** (Arch e altre configurazioni moderne): si editano nel file della voce di boot dentro `/boot/loader/entries/`
- **rpm-ostree** (Fedora Atomic, Silverblue, Kinoite): si usa il comando `rpm-ostree kargs`, senza mai toccare GRUB a mano

#### Mitigazioni CPU

```text
mitigations=auto,nosmt spectre_v2=on spectre_bhi=on spec_store_bypass_disable=on tsx=off kvm.nx_huge_pages=force nosmt=force l1d_flush=on spec_rstack_overflow=safe-ret gather_data_sampling=force reg_file_data_sampling=on
```

**!ATTENZIONE!** Disabilitare SMT (Simultaneous Multi-Threading / Hyper-Threading) ha un impatto significativo sulle prestazioni. Se lavorate con carichi intensivi (compilazione, video editing, gaming), potreste voler rimuovere `nosmt=force` accettando un rischio leggermente maggiore.

#### Protezione memoria e kernel

```text
slab_nomerge init_on_alloc=1 init_on_free=1 pti=on vsyscall=none page_alloc.shuffle=1 randomize_kstack_offset=on debugfs=off oops=panic quiet loglevel=0
```

Questi parametri:
- `slab_nomerge`: impedisce il merging delle cache slab (riduce l'efficacia degli heap exploit)
- `init_on_alloc=1 init_on_free=1`: azzera la memoria quando viene allocata e liberata (previene leak di dati)
- `pti=on`: isola le page table del kernel da quelle dell'utente (mitigazione Meltdown)
- `vsyscall=none`: disabilita le vsyscall legacy (vettore di attacco noto)
- `debugfs=off`: disabilita il filesystem di debug (riduce la superficie d'attacco)
- `oops=panic`: al primo errore grave del kernel il sistema si ferma invece di andare avanti, e così può fermare alcuni tentativi di exploit. Con un driver difettoso, però, il PC può bloccarsi all'improvviso (Kicksecure infatti lo lascia disattivato di default): se avete crash inspiegabili, toglietelo per primo

#### Mitigazioni DMA

```text
intel_iommu=on amd_iommu=force_isolation efi=disable_early_pci_dma iommu=force iommu.passthrough=0 iommu.strict=1
```

Questi proteggono contro attacchi DMA da dispositivi hardware (come Thunderbolt o PCIe). Ricordate che non offrono una protezione completa: un attacco durante l'early boot può comunque compromettere il kernel prima che l'IOMMU sia attivo.

#### Come applicare su Fedora (GRUB)

```bash
# Editate /etc/default/grub
# Aggiungete i parametri a GRUB_CMDLINE_LINUX
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Su **Debian e Ubuntu** il procedimento è lo stesso (parametri in `GRUB_CMDLINE_LINUX` dentro `/etc/default/grub`), ma per rigenerare la configurazione si usa `sudo update-grub`.

#### Come applicare su Fedora Atomic (rpm-ostree)

```bash
rpm-ostree kargs --append="slab_nomerge" --append="init_on_alloc=1" --append="init_on_free=1" --append="pti=on"
# Aggiungete ogni parametro singolarmente
```

### Blacklist dei moduli kernel

Molti moduli kernel vengono caricati automaticamente ma non sono necessari per il vostro hardware. Ogni modulo caricato è codice in più che gira con i massimi privilegi, una potenziale superficie d'attacco.

Create un file `/etc/modprobe.d/blacklist.conf`. Un buon punto di partenza è la [blacklist di secureblue](https://github.com/secureblue/secureblue/blob/live/files/system/usr/lib/modprobe.d/secureblue.conf).

I moduli più importanti da disabilitare se non li usate:

```bash
# Filesystem non necessari
install cramfs /bin/false
install freevxfs /bin/false
install hfs /bin/false
install hfsplus /bin/false
install jffs2 /bin/false
install udf /bin/false

# Protocolli di rete non necessari
install dccp /bin/false
install sctp /bin/false
install rds /bin/false
install tipc /bin/false

# Bluetooth (commentate se lo usate)
install bluetooth /bin/false
install btusb /bin/false

# Thunderbolt (commentate se lo usate)
install thunderbolt /bin/false

# Webcam (commentate se la usate)
install uvcvideo /bin/false
```

> **Attenzione!** Prima di disabilitare `hfsplus`, verificate il filesystem della vostra partizione EFI. Se è HFS+, disabilitarlo impedirebbe il boot. Verificate con `df -T /boot/efi`.

### Hardened Memory Allocator

L'allocatore di memoria di default (glibc malloc) non ha protezioni avanzate contro gli exploit basati sulla corruzione della memoria. **hardened_malloc** di GrapheneOS è un'alternativa che aggiunge guardie, randomizzazione e controlli di integrità.

```bash
# Fedora: dal repository Copr di secureblue
sudo dnf copr enable secureblue/packages
sudo dnf install hardened_malloc

# Arch: da AUR
yay -S hardened_malloc
```

Per attivarlo globalmente, aggiungete a `/etc/ld.so.preload`:

```text
/usr/lib64/libhardened_malloc.so
```

Oppure per applicazione singola:

```bash
LD_PRELOAD=/usr/lib64/libhardened_malloc.so firefox
```

Il compromesso da conoscere: hardened_malloc fa lavorare il sistema in modo più rigoroso, e questo ha due conseguenze. La prima è un piccolo costo in prestazioni e memoria, di solito impercettibile su un desktop. La seconda, più importante, è che alcune applicazioni che gestiscono la memoria in modo poco pulito possono crashare quando le forzate con hardened_malloc globale: capita spesso con i giochi, con alcune app Electron e con certi software proprietari. Per questo il mio consiglio è di non attivarlo subito a tappeto via `/etc/ld.so.preload`, ma di provarlo prima sulle singole applicazioni più esposte (il browser su tutte) con `LD_PRELOAD`, ed estenderlo a tutto il sistema solo se resta stabile.

Una nota sulle distro: su Debian/Ubuntu e openSUSE non esiste un pacchetto ufficiale comodo, quindi dovrete compilarlo dai sorgenti del [repository ufficiale](https://github.com/GrapheneOS/hardened_malloc). Se vi sembra troppo lavoro, è un'ottima ragione in più per guardare a secureblue, che lo porta già configurato e testato.

### Kernel alternativi

Per chi vuole spingersi oltre, esistono kernel con patch di hardening aggiuntive:

- **linux-hardened** (Arch Linux): include patch di sicurezza, disabilita i user namespaces non privilegiati di default (può rompere Podman/LXC/Flatpak, verificate la compatibilità)
- **grsecurity**: il gold standard dell'hardening kernel, ma è proprietario e richiede un abbonamento a pagamento

## Sandboxing delle applicazioni: Flatpak, Firejail e SELinux {#sandboxing style="color: white;"}

Su un desktop Linux tradizionale, ogni applicazione ha accesso a quasi tutto: i vostri file, la rete, le periferiche, le altre applicazioni in esecuzione. Il sandboxing limita questi accessi al minimo necessario.

### Flatpak: l'opzione consigliata

Flatpak è il sistema di distribuzione di app più maturo per il sandboxing su Linux desktop. Ogni app gira in un sandbox con permessi espliciti.

Il problema? Molte app Flatpak richiedono permessi troppo ampi di default. Ecco come restringerli.

![Confronto tra un'app tradizionale con accesso completo al sistema e un'app Flatpak sandboxed con solo i permessi esplicitamente concessi](flatpak-sandbox.svg)

#### Restrizione globale dei permessi

Qui ci sono due strade: una da riga di comando, potente ma drastica, e una grafica più gentile (Flatseal, che vedremo tra poco). Se siete alle prime armi vi consiglio di saltare il blocco qui sotto e gestire i permessi con Flatseal: ottenete gran parte del beneficio senza il rischio di ritrovarvi metà delle app che non si avviano più. Per chi invece vuole il massimo controllo, ecco come applicare prima una policy restrittiva a tutte le app e poi concedere i permessi specifici dove servono:

```bash
sudo flatpak override --system \
  --nosocket=x11 --nosocket=fallback-x11 \
  --nosocket=pulseaudio --nosocket=session-bus \
  --nosocket=system-bus --unshare=network \
  --unshare=ipc --nofilesystem=host:reset \
  --nodevice=input --nodevice=shm --nodevice=all \
  --no-talk-name=org.freedesktop.Flatpak \
  --no-talk-name=org.freedesktop.systemd1 \
  --no-talk-name=ca.desrt.dconf \
  --no-talk-name=org.gnome.Shell.Extensions
```

Poi fate lo stesso per l'installazione utente:

```bash
flatpak override --user \
  --nosocket=x11 --nosocket=fallback-x11 \
  --nosocket=pulseaudio --nosocket=session-bus \
  --nosocket=system-bus --unshare=network \
  --unshare=ipc --nofilesystem=host:reset \
  --nodevice=input --nodevice=shm --nodevice=all \
  --no-talk-name=org.freedesktop.Flatpak \
  --no-talk-name=org.freedesktop.systemd1 \
  --no-talk-name=ca.desrt.dconf \
  --no-talk-name=org.gnome.Shell.Extensions
```

#### Permessi critici da capire

Ecco cosa significano i permessi più pericolosi:

| Permesso | Rischio |
|----------|---------|
| `--socket=session-bus` / `--socket=system-bus` | Permette escape dal sandbox via D-Bus |
| `--talk-name=org.freedesktop.Flatpak` | Permette escape dal sandbox via D-Bus di Flatpak |
| `--talk-name=org.freedesktop.systemd1` | Permette di caricare servizi systemd arbitrari |
| `--talk-name=ca.desrt.dconf` | Permette di modificare keybinding (esecuzione comandi) |
| `--device=all` | Accesso a tutti i dispositivi (webcam, microfono, ecc.) |
| `--filesystem=host` | Accesso a tutto il filesystem |
| `--share=network` | Accesso alla rete |

**La strategia è**: revocate tutto prima, poi testate se l'app funziona. Se non funziona, concedete un permesso alla volta fino a trovare il minimo necessario.

#### Flatseal: gestione visuale dei permessi

Per gestire i permessi senza impazzire con la riga di comando, installate Flatseal:

```bash
flatpak install flathub com.github.tchx84.Flatseal

flatpak --user override com.github.tchx84.Flatseal \
  --filesystem=/var/lib/flatpak/app:ro \
  --filesystem=xdg-data/flatpak/app:ro \
  --filesystem=xdg-data/flatpak/overrides:create
```

Flatseal vi mostrerà tutti i permessi di ogni app Flatpak con un'interfaccia grafica chiara e semplice.

**!ATTENZIONE!** Quando un aggiornamento chiede permessi nuovi, `flatpak update` ve li elenca ("New ... permissions") e aspetta la vostra conferma, mentre GNOME Software non installa da solo questi aggiornamenti. Il problema nasce con gli script o i timer che lanciano `flatpak update -y`: l'opzione `-y` accetta tutto, permessi nuovi compresi, senza chiedervi nulla. Aggiornate spesso (il browser soprattutto), ma fatelo voi e leggete l'elenco dei permessi prima di confermare.

### Firejail: per le app native

Per le applicazioni installate dai repository della distribuzione (non Flatpak), Firejail può fornire sandboxing basato su namespace e seccomp:

```bash
# Installazione
sudo apt install firejail    # Debian/Ubuntu
sudo dnf install firejail    # Fedora
sudo pacman -S firejail      # Arch

# Attivazione automatica per tutte le app con profilo
sudo firecfg
```

`firecfg` crea dei symlink che fanno passare automaticamente le applicazioni attraverso Firejail quando le lanciate dal menu.

**Limiti di Firejail:**
- È un binario SUID molto grande, con una superficie d'attacco significativa (privilegi elevati)
- Il sandboxing è bypassabile se lanciate l'app direttamente da `/usr/bin/nome_app` invece che dal menu
- Il vantaggio principale rispetto a Flatpak: può confinare finestre X11 usando Xpra/Xephyr

A mio parere, se potete usare Flatpak, preferitelo. Usate Firejail solo per le app che non sono disponibili come Flatpak.

### Mandatory Access Control (MAC)

I sistemi MAC come SELinux e AppArmor aggiungono un layer di controllo degli accessi che va oltre i permessi Unix tradizionali. Anche se un'applicazione gira come root, il MAC può impedirle di accedere a risorse non autorizzate dalla policy.

- **Fedora**: SELinux è attivo e in enforcing mode di default. Non disabilitatelo
- **Debian/Ubuntu**: AppArmor è attivo di default, con profili per diversi servizi
- **openSUSE**: potete scegliere tra SELinux e AppArmor durante l'installazione
- **Arch**: dovete installare e configurare AppArmor manualmente

Ricordate che sulle distribuzioni desktop tradizionali, il MAC confina solo alcuni demoni di sistema, non tutte le applicazioni. È un layer di difesa importante ma non completo.

## Secure Boot e sicurezza fisica del sistema {#sicurezza-fisica style="color: white;"}

Tutto l'hardening software del mondo non serve a nulla se qualcuno può accedere fisicamente alla vostra macchina e manometterla.

### Secure Boot con chiavi personalizzate

Mettiamo le mani avanti: questa è la sezione più avanzata e più dipendente dalla distribuzione di tutta la guida, ed è anche l'unica in cui un errore può, nel peggiore dei casi, impedire l'avvio del computer. Non è un passaggio obbligatorio per avere un sistema sicuro: la cifratura del disco e gli altri layer pesano molto di più. Affrontatela solo se siete a vostro agio col firmware UEFI e avete capito bene cosa state facendo.

Il Secure Boot standard verifica che il bootloader e il kernel siano firmati da chiavi fidate (di solito Microsoft). Il problema? Le chiavi Microsoft hanno una superficie d'attacco enorme perché firmano driver e bootloader di terze parti.

![Confronto tra Secure Boot standard con chiavi Microsoft e Secure Boot custom con UKI: la versione custom verifica l'intera catena di boot](secure-boot-chain.svg)

Su **Arch Linux**, con **sbctl** potete iscrivere le vostre chiavi personali:

1. Entrate nel firmware UEFI e mettete il Secure Boot in "setup mode"
2. Avviate Linux e installate sbctl
3. Generate e iscrivete le vostre chiavi:

```bash
# Installazione (Arch)
sudo pacman -S sbctl

# Generazione chiavi
sudo sbctl create-keys

# Iscrizione chiavi (-m tiene anche i certificati Microsoft)
sudo sbctl enroll-keys -m

# Firma del kernel e bootloader
sudo sbctl sign -s /boot/vmlinuz-linux
sudo sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
```

L'opzione `-m` tiene nel firmware anche i certificati Microsoft. Toglierla sarebbe più restrittivo, ma la documentazione di sbctl la raccomanda: alcune periferiche (per esempio certe schede video) hanno firmware firmato da Microsoft e, senza quei certificati, il PC potrebbe non avviarsi più.

Su Fedora la procedura richiede percorsi e packaging diversi: verificate la documentazione aggiornata della vostra distribuzione prima di seguire passaggi equivalenti.

**!ATTENZIONE!** Questa procedura può brickare alcune implementazioni UEFI non conformi. Fate ricerche sul vostro hardware specifico prima di procedere. Preparate un metodo di riprogrammazione dell'EEPROM come fallback.

### Unified Kernel Image (UKI)

Un UKI combina kernel, initramfs e microcode in una singola immagine firmata. Questo impedisce la manomissione dell'initramfs (un vettore di attacco che il Secure Boot standard non copre).

La configurazione è specifica per ogni distribuzione e bootloader. Su Fedora con systemd-boot e dracut, il processo coinvolge:

1. Configurare dracut per generare UKI
2. Firmare l'UKI con le chiavi sbctl
3. Agganciare le chiavi di cifratura ai PCR del TPM (minimo PCR 7, ideale PCR 0,1,2,3,5,7,14)

**Nota**: gli UKI non funzionano bene con Fedora Silverblue/Kinoite al momento. È una limitazione nota.

### Protezioni post-setup

- **Password UEFI**: impostate una password supervisor/administrator nel firmware UEFI per impedire modifiche alle impostazioni di boot
- **Disabilitare il boot da USB**: impedisce a qualcuno di avviare un sistema live dal vostro hardware
- **USBGuard**: protegge contro attacchi BadUSB e Rubber Ducky controllando quali dispositivi USB vengono autorizzati

```bash
sudo dnf install usbguard    # Fedora
sudo apt install usbguard    # Debian/Ubuntu

# Genera una policy basata sui dispositivi attualmente collegati
sudo usbguard generate-policy | sudo tee /etc/usbguard/rules.conf > /dev/null
sudo systemctl enable --now usbguard
```

> **Attenzione!** Generate la policy con tastiera e mouse collegati. Per i dispositivi senza numero di serie la regola vale solo per la porta USB in cui si trovano: se li spostate in un'altra porta verranno bloccati. Su un PC fisso con tastiera USB tenete a portata di mano un'altra via d'accesso (per esempio SSH) finché non avete verificato che tutto funzioni.

### Disabilitare l'auto-mount dei media

L'auto-mount di chiavette USB e altri media rimovibili è un vettore di attacco classico. Su GNOME:

```bash
# Create le cartelle e, se manca (succede su Debian e Ubuntu), il profilo dconf
sudo mkdir -p /etc/dconf/profile /etc/dconf/db/local.d/locks
[ -f /etc/dconf/profile/user ] || printf 'user-db:user\nsystem-db:local\n' | sudo tee /etc/dconf/profile/user

echo '[org/gnome/desktop/media-handling]
automount=false
automount-open=false' | sudo tee /etc/dconf/db/local.d/automount-disable

echo 'org/gnome/desktop/media-handling/automount
org/gnome/desktop/media-handling/automount-open' | sudo tee /etc/dconf/db/local.d/locks/automount-disable

sudo dconf update
```

Su **KDE Plasma** non serve dconf: in Impostazioni di sistema andate in **Dischi e fotocamere > Montaggio automatico dispositivo** e togliete le spunte "All'accesso" e "Al collegamento".

## Hardening SSH, autenticazione e accesso {#autenticazione style="color: white;"}

### SSH hardening

Se avete SSH attivo (magari per accesso remoto al vostro desktop), è fondamentale configurarlo correttamente. Per ogni opzione sshd usa il **primo** valore che legge, e su Fedora, Debian e Ubuntu i file in `/etc/ssh/sshd_config.d/` vengono letti prima di `/etc/ssh/sshd_config` (Fedora, per esempio, attiva lì `X11Forwarding yes`). Per questo conviene mettere le vostre regole in un file con un numero basso, come `/etc/ssh/sshd_config.d/10-hardening.conf` (se la cartella non esiste, usate direttamente `/etc/ssh/sshd_config`):

```text
# Disabilita login come root
PermitRootLogin no

# Solo autenticazione con chiave pubblica
PasswordAuthentication no
PubkeyAuthentication yes

# Limita i tentativi di login
MaxAuthTries 3

# Disabilita forwarding non necessario
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no

# Timeout per sessioni inattive
ClientAliveInterval 300
ClientAliveCountMax 2

# Limita gli utenti che possono connettersi
AllowUsers il_vostro_username
```

> **ATTENZIONE!!** Se vi collegate da remoto, prima di riavviare sshd assicuratevi che la vostra chiave pubblica sia già in `~/.ssh/authorized_keys` sul PC (con `PasswordAuthentication no` le password non funzionano più) e tenete aperta la sessione attuale finché un nuovo login non va a buon fine. Altrimenti rischiate di chiudervi fuori.

Dopo le modifiche, controllate la sintassi e riavviate (su Debian e Ubuntu il servizio si chiama `ssh`):

```bash
sudo sshd -t
sudo systemctl restart sshd
```

Consiglio caldamente di usare **solo chiavi SSH** per l'autenticazione (disabilitando completamente le password). Per generare una coppia di chiavi (sul computer da cui vi collegate) e copiarla sul PC da raggiungere:

```bash
ssh-keygen -t ed25519 -a 100
ssh-copy-id utente@indirizzo_del_pc
```

### Autenticazione a due fattori con FIDO2

Per il login locale e sudo, potete aggiungere un secondo fattore usando una chiave FIDO2 (come YubiKey):

```bash
# Installazione
sudo dnf install pam-u2f pamu2fcfg      # Fedora
sudo apt install libpam-u2f pamu2fcfg   # Debian/Ubuntu

# Registrazione della chiave
mkdir -p ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys
```

> **Attenzione!** Quando configurate pam-u2f, usate sempre valori hardcoded per `origin` e `appid` come descritto nella documentazione ArchWiki. Non usate i default `pam://$HOSTNAME` perché se cambiate l'hostname il login smetterà di funzionare.

### PAM hardening (Fedora/RHEL)

Su distribuzioni Red Hat, `authselect` semplifica il hardening di PAM:

```bash
# Sostituite "nome_profilo" con il profilo in uso, che vedete con: authselect current
# (sulle installazioni nuove di Fedora di solito è "local")
sudo authselect select nome_profilo with-faillock without-nullok with-pamaccess
```

Questo abilita:
- **faillock**: blocca l'account dopo troppi tentativi falliti
- **without-nullok**: impedisce login con password vuota
- **with-pamaccess**: abilita il controllo accessi tramite `/etc/security/access.conf`

### Gestione utenti e privilegi

Alcune regole base che spesso vengono ignorate:

- **Non usate root direttamente**: usate sempre `sudo` per i comandi privilegiati
- **Limitate il gruppo sudo/wheel**: solo gli utenti che ne hanno davvero bisogno
- **Password policy**: impostate una lunghezza minima e una complessità ragionevole
- **Controllate gli account**: rimuovete o disabilitate account non utilizzati

```bash
# Verifica utenti con shell di login
grep -v '/nologin\|/false' /etc/passwd

# Blocca un account non utilizzato
sudo usermod -L nome_utente

# Verifica chi è nel gruppo sudo/wheel
getent group sudo    # Debian/Ubuntu
getent group wheel   # Fedora/Arch
```

## Ridurre la superficie d'attacco: disabilitare servizi non necessari {#servizi style="color: white;"}

Ogni servizio in esecuzione è una potenziale porta d'ingresso. Il principio è semplice: se non lo usate, spegnetelo.

```bash
# Elenca tutti i servizi attivi
systemctl list-units --type=service --state=running

# Disabilita un servizio non necessario
sudo systemctl disable --now nome_servizio
```

Servizi comunemente non necessari su un desktop:

| Servizio | Funzione | Quando disabilitare |
|----------|----------|---------------------|
| `cups` | Stampa | Se non avete stampanti |
| `avahi-daemon` | Scoperta servizi di rete (mDNS) | Se non usate Bonjour/zeroconf |
| `bluetooth` | Bluetooth | Se non usate dispositivi Bluetooth |
| `sshd` | Server SSH | Se nessuno si connette al vostro PC da remoto |
| `rpcbind` | RPC/NFS | Se non usate condivisioni NFS |

Per verificare quali porte sono in ascolto:

```bash
sudo ss -tulnp
```

Se vedete servizi in ascolto che non riconoscete, investigate prima di disabilitarli.

{{< cta type="inline" title="Il tuo PC è una fortezza. E il telefono?" text="Hai appena investito ore a blindare il tuo sistema Linux con sandboxing, MAC e permessi granulari. Ora pensa al dispositivo che porti con te ovunque, che ha accesso a microfono, fotocamera, GPS e contatti. Un Pixel con GrapheneOS applica la stessa filosofia di hardening che hai imparato qui, ma al dispositivo più personale che possiedi." url="https://shop.priorato.org" button="Scopri i Privacy Phone" icon="📱" >}}

## Wayland vs X11: sicurezza del display server {#wayland style="color: white;"}

Come accennato prima, ormai Wayland è il protocollo grafico di default sulla maggior parte delle distribuzioni moderne. Questo è un enorme passo avanti per la sicurezza, perché il vecchio X11 non aveva alcun concetto di isolamento tra le finestre.

Detto questo, potreste avere ancora **XWayland** attivo sul vostro sistema. XWayland è un layer di compatibilità che permette alle vecchie applicazioni X11 di girare sotto Wayland. Il problema è che reintroduce parte dei difetti di sicurezza di X11: le app che girano su XWayland possono potenzialmente catturare input e schermo delle altre app XWayland (anche se non di quelle Wayland native).

Per verificare se XWayland è attivo:

```bash
# Se restituisce risultati, XWayland è in uso
xlsclients 2>/dev/null
```

Per la maggior parte degli utenti, la situazione attuale è già buona: le app principali (browser, file manager, terminali, editor) supportano tutte Wayland nativo. Le poche app che ancora richiedono XWayland sono generalmente quelle più vecchie o specifiche.

Se volete il massimo della sicurezza e siete sicuri che tutte le vostre app girino su Wayland nativo, potete disabilitare completamente XWayland su GNOME. Prima controllate come si chiama il servizio di GNOME Shell sul vostro sistema:

```bash
systemctl --user list-units 'org.gnome.Shell@*'
```

Da GNOME 50 in poi di solito è `org.gnome.Shell@user.service`. Create il file `/etc/systemd/user/org.gnome.Shell@user.service.d/override.conf` (se l'output vi mostra un nome diverso da `user`, usate quello):

```ini
[Service]
ExecStart=
ExecStart=/usr/bin/gnome-shell --mode=%i --no-x11
```

Su GNOME 49 e precedenti il servizio si chiama `org.gnome.Shell@wayland.service`: il file va in `/etc/systemd/user/org.gnome.Shell@wayland.service.d/override.conf` e l'ultima riga diventa `ExecStart=/usr/bin/gnome-shell --no-x11`.

> **Attenzione!** Se dopo il riavvio GNOME non parte più, aprite una console testuale con Ctrl+Alt+F3, fate login e cancellate il file `override.conf` che avete creato.

Le app Electron (VS Code, Discord, Slack, ecc.) da Electron 38 in poi girano in Wayland nativo da sole; per quelle basate su versioni più vecchie potete forzarlo con il flag `--ozone-platform=wayland`.

## Logging e auditing: monitorare la sicurezza del sistema {#logging style="color: white;"}

Un sistema sicuro deve anche essere osservabile. Se qualcosa va storto, i log sono la vostra unica fonte di informazione per capire cosa è successo.

### Configurazione journald

Systemd journal è il sistema di logging predefinito. Assicuratevi che sia configurato per persistere i log tra i riavvii:

```bash
# Verificate che la directory esista
sudo mkdir -p /var/log/journal

# Editate /etc/systemd/journald.conf
# Impostate:
Storage=persistent
Compress=yes
```

### Auditd

Per un auditing più dettagliato delle operazioni di sistema, installate e configurate auditd:

```bash
sudo dnf install audit        # Fedora
sudo apt install auditd       # Debian/Ubuntu

sudo systemctl enable --now auditd
```

Regole di audit utili per un desktop:

```bash
# Monitora modifiche ai file di autenticazione
sudo auditctl -w /etc/passwd -p wa -k identity
sudo auditctl -w /etc/shadow -p wa -k identity
sudo auditctl -w /etc/group -p wa -k identity
sudo auditctl -w /etc/sudoers -p wa -k sudoers

# Monitora le esecuzioni di comandi privilegiati
sudo auditctl -w /usr/bin/sudo -p x -k privileged
sudo auditctl -w /usr/bin/su -p x -k privileged
```

Per rendere le regole persistenti, aggiungetele a `/etc/audit/rules.d/hardening.rules` senza la parte `sudo auditctl` (per esempio `-w /etc/passwd -p wa -k identity`) e caricatele con `sudo augenrules --load`.

## Verifica del setup: test e audit di sicurezza {#verifica style="color: white;"}

Non fidatevi mai di un setup che non avete testato. Ecco come verificare che tutto funzioni.

### Checklist di verifica

Dopo aver applicato le configurazioni di questa guida, verificate ogni componente:

**1. Cifratura disco**
```bash
# Verificate che LUKS sia attivo
sudo cryptsetup status /dev/mapper/nome_volume
# Deve mostrare "active" e i dettagli di cifratura
```

**2. Firewall**
```bash
# Fedora
sudo firewall-cmd --list-all
# La zona di default deve essere "drop"

# Debian/Ubuntu
sudo ufw status verbose
# Deve mostrare "deny (incoming)"
```

**3. Parametri kernel**
```bash
# Verificate i parametri di boot
cat /proc/cmdline
# Dovete vedere i parametri che avete aggiunto

# Verificate i sysctl
sudo sysctl kernel.kptr_restrict
# Deve restituire 2
sudo sysctl kernel.dmesg_restrict
# Deve restituire 1
```

**4. SELinux/AppArmor**
```bash
# SELinux (Fedora)
getenforce
# Deve restituire "Enforcing"

# AppArmor (Debian/Ubuntu/openSUSE)
sudo aa-status
# Mostra i profili caricati e attivi
```

**5. Permessi Flatpak**
```bash
# Verificate gli override globali
flatpak override --show
# Deve mostrare le restrizioni che avete applicato
```

**6. SSH**
```bash
# Testate la configurazione SSH
sudo sshd -t
# Non deve dare errori

# Verificate i valori davvero in uso (non solo quelli scritti nel file)
sudo sshd -T | grep -iE 'permitrootlogin|passwordauthentication|x11forwarding'
# Devono risultare tutti "no"
```

**7. Servizi in ascolto**
```bash
sudo ss -tulnp
# Verificate che non ci siano servizi inaspettati in ascolto
```

**8. MAC address**
```bash
# Controllate che il MAC sia randomizzato
ip link show
# Il MAC dovrebbe cambiare ad ogni connessione
```

### Tool di audit automatizzati

Per una verifica più approfondita, potete usare:

```bash
# Lynis: audit di sicurezza completo
sudo dnf install lynis    # Fedora
sudo apt install lynis    # Debian/Ubuntu

sudo lynis audit system
```

Lynis vi darà un punteggio di sicurezza e una lista dettagliata di suggerimenti per migliorare ulteriormente il vostro setup.

## Conclusioni {#conclusioni style="color: white;"}

Ce l'avete fatta, bravissimi eroi! 🛡️

Avete trasformato un'installazione Linux standard in un sistema hardened con:

- **Cifratura disco** per proteggere i dati a riposo
- **Firewall restrittivo** per controllare il traffico di rete
- **Kernel hardened** con parametri di sicurezza avanzati
- **Sandboxing** per isolare le applicazioni
- **MAC** per controllare gli accessi a livello di sistema
- **Secure Boot personalizzato** per proteggere il processo di avvio
- **Logging e auditing** per monitorare il sistema

Ricordate: la sicurezza non è un traguardo, è un percorso. Mantenete il sistema aggiornato, controllate periodicamente i log, rivedete le configurazioni quando aggiungete nuovo software. E soprattutto, non smettete mai di imparare.

Grazie mille per la lettura! Se questa guida vi è stata utile, condividetela con chi pensate possa beneficiarne. Più tartarughe consapevoli ci sono, più sicuro è il mare per tutti.

{{< cta type="bottom" title="Vuoi proteggere anche il tuo telefono?" text="Un PC hardened merita un telefono all'altezza. Scopri i Privacy Phone con GrapheneOS pre-installato e SIM senza KYC." url="https://shop.priorato.org" button="Vai allo Shop" icon="📱" >}}

---

## Guide Correlate

- **[VPN Self-Hosted: Wireguard + Pi-Hole + Unbound](/vpn)**: Costruisci la tua VPN privata per una connessione cifrata e senza ads
- **[Come Creare un Threat Model](/threat-model)**: Il primo passo per capire cosa proteggere e da chi
- **[Guida Completa alla Sicurezza su macOS](/macos-security)**: Hardening per chi usa anche macOS
- **[La Guida Definitiva su GrapheneOS](/graphene)**: Il sistema operativo mobile più sicuro al mondo
