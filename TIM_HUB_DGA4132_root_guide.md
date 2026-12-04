# Root del TIM HUB (Technicolor DGA4132 / AGTHP) partendo da firmware 2.4.5

> Guida ricostruita passo-passo da un caso reale, utile a chi parte da un firmware recente (2.4.x) su cui la GUI non mostra più l'upload manuale del firmware.

## ⚠️ Disclaimer

- Questa procedura **viola i termini d'uso TIM** sull'hardware in comodato e **annulla ogni garanzia**.
- C'è un rischio reale, anche se basso, di rendere temporaneamente o permanentemente inutilizzabile il dispositivo.
- Fallo solo su un dispositivo **tuo**, **scollegato dalla rete dell'operatore** durante tutta la procedura, e **solo se sei disposto ad accettare il rischio**.
- Nessuna garanzia di riuscita: il comportamento può variare da unità a unità e da revisione hardware a revisione hardware.

## Hardware e contesto di partenza

- Dispositivo: Technicolor TIM HUB, modello **DGA4132 (AGTHP)**
- Firmware di partenza: **AGTHP_2.4.5**
- Il dispositivo era già scollegato dalla rete dell'operatore (nessuna linea TIM attiva, solo collegamento Ethernet diretto a un PC)
- PC: Windows 10/11, Python 3.13 già installato

## Materiale necessario

- Un cavo Ethernet (collegamento diretto PC ↔ porta LAN gialla del TIM HUB, **mai** la porta WAN rossa durante la procedura)
- **Access Key** del dispositivo (stampata sul retro, in basso)
- Client torrent (qBittorrent o simile) — i file firmware più vecchi si trovano solo via torrent, l'HTTP diretto richiede una linea TIM attiva
- File firmware:
  - `AGTHP_1.0.3_CLOSED.rbi` — [torrent ufficiale](https://github.com/hack-technicolor/hack-technicolor/blob/master/torrents/vbnt-s/AGTHP_1.0.3_CLOSED.rbi.torrent?raw=true) (repository [hack-technicolor](https://github.com/hack-technicolor/hack-technicolor))
- [AutoFlashGUI](https://github.com/mswhirl/autoflashgui) di mswhirl (richiede Python)
- Un client SSH (il prompt di Windows con OpenSSH integrato va bene)

---

## Perché partire da 2.4.5 complica le cose

Sul firmware 2.4.5 (e versioni 2.3.x successive), **TIM ha rimosso/disabilitato l'upload manuale del firmware dalla GUI standard**. Diversi utenti con firmware simile hanno riscontrato lo stesso blocco: la voce "Configurazione Estesa" risultava assente o non cliccabile nel menu normale.

**La chiave di volta**: la voce per abilitare la Configurazione Estesa compare **solo una volta, subito dopo un reset di fabbrica** — non è visibile in un login "normale" successivo. Se non la clicchi in quella finestra, sparisce fino al prossimo reset.

## Fase 1 — Tentativo iniziale via BOOTP/TFTP (parzialmente fallito, utile da sapere)

Prima di scoprire la soluzione sopra, è stato tentato il metodo "bootloader-level" con lo strumento [tch-exploit](https://github.com/seud0nym/tch-exploit):

```
netsh interface ipv4 set address name="Ethernet" static 192.168.1.254 255.255.255.0 192.168.1.1
tch-exploit-win --ip=192.168.1.254 --tftp=AGTHP_1.0.5_CLOSED.rbi
```

seguito da spegnimento/accensione del modem tenendo premuto reset fino al LED bianco lampeggiante lento.

Il trasferimento TFTP è riuscito ("firmware sent"), **ma il modem continuava a riavviarsi sul banco di memoria con firmware 2.4.5**, non su quello appena scritto. Il tentativo di forzare il cambio banco con la tecnica del "timed reset" (basata sui colori del LED) **non ha dato risultati affidabili** — è un metodo documentato come "hit-and-miss" anche dalla community esperta, e qui è stato abbandonato in favore della Fase 2.

> Nota per chi vuole approfondire questa via: la precisione del timing è molto più affidabile con un adattatore USB-seriale (UART) collegato alla scheda, che mostra in tempo reale i messaggi del bootloader — ma richiede aprire il case e saldare/collegare pin, quindi è un progetto a parte.

## Fase 2 — Downgrade riuscito via GUI (metodo che ha funzionato)

1. Verificare **fisicamente** che la porta WAN (rossa) sia scollegata — se il modem ha accesso a Internet, si auto-aggiorna tornando al firmware più recente, vanificando il downgrade.
2. **Reset di fabbrica** col tasto fisico (pressione di ~10-15 secondi con uno spillo, non il "timed reset" della Fase 1).
3. Attendere il riavvio completo (2-3 minuti).
4. **Primo login, subito**: `http://192.168.1.1`, utente `admin`, password `admin`.
5. Cercare e cliccare **immediatamente** la voce "Configurazione Estesa" che compare solo in questo momento, e abilitarla.
6. Il modem si riavvia di nuovo.
7. Nuovo login: stavolta con `admin` / **Access Key** (stampata sul retro del dispositivo).
8. Nel menu **Gateway**, ora compare l'opzione per il **caricamento manuale del firmware**.
9. Caricare `AGTHP_1.0.3_CLOSED.rbi` e attendere il riavvio.
10. Verifica: tornare su `http://192.168.1.1` e controllare che la versione firmware mostrata sia **1.0.3**.

### Problema riscontrato dopo il downgrade

Dopo il primo downgrade, il login (sia `admin/admin` sia `admin`/Access Key) non funzionava: `admin/admin` dava "password errata", mentre l'Access Key svuotava il campo password senza loggare né dare errore. Soluzione: **un secondo reset di fabbrica** ha ripulito lo stato bloccato. Dopo il reset, il login `admin/admin` ha funzionato regolarmente e la versione firmware 1.0.3 è risultata confermata e stabile (la voce "Configurazione Estesa" non è ricomparsa, ma non serve più: il firmware era già quello giusto).

## Fase 3 — Root con AutoFlashGUI

1. Scaricare [AutoFlashGUI](https://github.com/mswhirl/autoflashgui) (zip del repository).
2. Installare la dipendenza Python:
   ```
   pip install robobrowser
   ```
   (installazione riuscita senza problemi su Python 3.13, nonostante `robobrowser` sia una libreria non più mantenuta)
3. Avviare lo strumento dalla cartella estratta:
   ```
   python autoflashgui.py
   ```
4. Configurazione nell'interfaccia grafica:

   | Campo | Valore |
   |---|---|
   | Load Default | `Generic (Advanced DDNS)` |
   | Target IP | `192.168.1.1` |
   | Firmware File Name | *(vuoto — non si vuole riflashare, solo ottenere root)* |
   | Flash firmware | disattivata |
   | "So cosa sto facendo" / I know what I'm doing | attiva |
   | Split command | attiva |

5. Click su **RUN**.
6. Output finale atteso: messaggio che invita a provare una connessione SSH verso `192.168.1.1` con utente `root` e password `root`, e di **cambiare subito la password**.

## Fase 4 — Primo accesso SSH: problemi di compatibilità crittografica

Il client SSH moderno di Windows rifiuta di default gli algoritmi legacy offerti dal server SSH del TIM HUB. Gli errori sono comparsi **in sequenza**, uno risolto il quale emergeva il successivo:

1. `no matching key exchange method found` → risolto aggiungendo `-oKexAlgorithms=+diffie-hellman-group14-sha1`
2. `no matching host key type found. Their offer: ssh-rsa` → risolto aggiungendo `-oHostKeyAlgorithms=+ssh-rsa`
3. `no matching mac found. Their offer: hmac-sha1, hmac-md5` → risolto aggiungendo `-oMACs=+hmac-sha1`

**Comando SSH completo e funzionante:**
```
ssh -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa -oMACs=+hmac-sha1 root@192.168.1.1
```
Password iniziale: `root`

## Fase 5 — Messa in sicurezza e verifica

1. Una volta dentro, cambiare subito la password:
   ```
   passwd
   ```
   (scegliere una password robusta, almeno 16 caratteri, mai riutilizzata altrove)
2. Riavviare il modem per interrompere i servizi disabilitati durante l'exploit:
   ```
   reboot
   ```
   Nota: dopo `reboot` il prompt può restare visibile per qualche istante prima che la sessione cada — è normale, non indica un fallimento. Il segnale di riavvio reale è un `client_loop: send disconnect: connection reset` nel terminale.
3. Attendere 2-3 minuti, poi riconnettersi con lo stesso comando SSH completo (con i tre flag di compatibilità) e la **nuova password**.
4. Se l'accesso root funziona ancora dopo il riavvio → **root persistente confermato**.

---

## Riepilogo comandi chiave

```bash
# Downgrade (via GUI, non da riga di comando)
# → admin/admin dopo reset → abilita Configurazione Estesa → re-login con Access Key
# → Gateway → upload AGTHP_1.0.3_CLOSED.rbi

# Root
pip install robobrowser
python autoflashgui.py
# GUI: Load Default = Generic (Advanced DDNS), Target IP = 192.168.1.1, Firmware vuoto

# Primo accesso SSH
ssh -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa -oMACs=+hmac-sha1 root@192.168.1.1
# password iniziale: root

# Dentro la shell
passwd
reboot
```

## Problemi noti / punti da approfondire per chi segue questa guida

- Il "timed reset" per forzare il cambio banco via LED (Fase 1) **non è affidabile** senza un adattatore seriale UART: considerare questa via solo come ultima risorsa.
- Se il login dopo il downgrade non funziona (né `admin/admin` né Access Key), **ripetere il reset di fabbrica** prima di sospettare un brick.
- Verificare **sempre** che la WAN sia scollegata prima di ogni downgrade: l'auto-aggiornamento di TIM è la causa più comune di downgrade "che non tengono".

## Alcuni link e forum utili

- [hack-technicolor](https://github.com/hack-technicolor/hack-technicolor) — repository firmware e documentazione tecnica
- [tch-exploit](https://github.com/seud0nym/tch-exploit) — tool BOOTP/TFTP
- [AutoFlashGUI](https://github.com/mswhirl/autoflashgui) — tool di root
- Forum [ilpuntotecnico.com](https://www.ilpuntotecnico.com/forum/index.php?topic=78162.0) — thread "[GUIDA] Root e Modding TIM Hub AGTHP DGA4132 (VBNT-S)"
- Forum [hwupgrade.it](https://www.hwupgrade.it/forum/showthread.php?t=2870856) — thread "TIM HUB (DGA 4132) - Firmware modding"
