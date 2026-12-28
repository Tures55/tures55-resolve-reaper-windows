# Tures55 Ponte Resolve-REAPER

🇮🇹 Italiano · [🇬🇧 English](README.en.md)

**Porta una timeline di DaVinci Resolve in REAPER, ritoccala lì, e riportala in Resolve con una voce di menu.**
Gratis, per Windows; il codice sorgente completo lo riceve chi fa una donazione, per uso personale. Funziona anche con DaVinci Resolve **gratuito**, e non serve Python.

### ⬇️ [Scarica l'ultima versione](https://github.com/Tures55/tures55-resolve-reaper-windows/releases/latest)

Serve solo il file **Setup** (circa 2 MB). Non servono permessi di amministratore.

### 🎬 Video guida (3 minuti)

[![Guarda il video guida](presentazione/video-it.jpg)](https://youtu.be/tJhX6Cu-dzA)

Dallo scaricamento al ritorno in Resolve, con i limiti da sapere. [Versione inglese](https://youtu.be/39VL6oGNjAc)

![Il giro completo](presentazione/giro.gif)

## Come si usa

| | Dove | Voce di menu | Cosa succede |
|---|---|---|---|
| 1 | **Resolve** | Spazio lavoro > Script > **Manda a REAPER** | la timeline aperta si apre in REAPER, in una scheda nuova (se REAPER è chiuso, si avvia da solo) |
| 2 | **REAPER** | – | ritocchi: sposti, tagli, accorci, sfumi, regoli volumi, metti i tuoi plugin audio. Poi salva, se vuoi ritrovare il progetto |
| 3 | **REAPER** | Estensioni > **Manda a DaVinci Resolve** | prepara le scene e l'audio completo, con i tuoi effetti |
| 4 | **Resolve** | Spazio lavoro > Script > **Prendi da REAPER** | nasce una **timeline nuova**, ricontrollata; quella di partenza non viene toccata |

Ogni passaggio finisce con un messaggio che dice cosa è arrivato, cosa è cambiato e cosa non torna.

![Il montaggio in REAPER](presentazione/2-in-reaper.png)

**Anteprime delle scene:** le scene fino a 60 secondi e le foto mostrano un'immagine direttamente sull'elemento, insieme a maniglie e sfumature. I filmati più lunghi, o un video unico, hanno sopra una traccia muta «Miniature» con una striscia di fotogrammi. Nel video guida e nell'animazione si vede ancora la versione precedente, con la striscia per tutte le scene.

## Cosa passa e cosa no

**Da Resolve a REAPER passano:** clip video, foto e audio al loro posto, tagli, velocità costanti, dissolvenze e sfumature, volumi delle clip, marcatori, nomi delle tracce, fotogrammi al secondo e misure del video.

**Non si vedono in REAPER** (ma in Resolve restano): effetti Fusion, correzione colore, zoom e ritagli, equalizzatore e plugin audio, volumi delle tracce.

**Al ritorno:**
- se le scene **non** sono cambiate, la timeline di partenza viene duplicata con tutti i suoi effetti e cambia solo l'audio;
- se le scene **sono** cambiate, vengono ricostruite una per una e il ponte ci rimette effetti Fusion, colore, zoom e ritagli presi dalla timeline di partenza. Se una scena è diventata più lunga o più corta, riguarda il suo effetto;
- l'audio torna come **un'unica traccia** già mixata in REAPER, non come clip separate.

**Altri limiti:**
- titoli, generatori, clip composte, clip ferme o al contrario in REAPER sono segnaposto vuoti, e i sottotitoli non si vedono: il messaggio te lo dice;
- le transizioni speciali diventano dissolvenze normali;
- le velocità variabili (rampe) non sono state provate;
- REAPER deve saper leggere i tuoi video;
- «Prendi da REAPER» salva il progetto di Resolve dopo aver creato la timeline nuova.

## Cosa serve

- **Windows 10 o 11** a 64 bit
- **DaVinci Resolve 20** o più nuovo. Provato con **20.3 gratuita**; con la versione Studio e con versioni precedenti non è stato provato
- **REAPER 7** a 64 bit. Provato con la **7.11** e la **7.86**
- **ffmpeg.exe**, facoltativo: serve solo per le **anteprime delle scene** in REAPER. Va messo nella cartella `UserPlugins` di REAPER (in REAPER: Options > Show REAPER resource path) oppure nel PATH. Senza, tutto il resto funziona

Non servono Python, SWS o ReaPack.

## Installazione

1. Chiudi REAPER (l'installatore te lo chiede: REAPER riscrive i suoi menu quando si chiude).
2. Apri il Setup. Trova REAPER da solo; se usi una copia portatile, scegli il suo `reaper.exe`.
3. Se Resolve era aperto e le voci non compaiono, chiudilo e riaprilo.

> Windows SmartScreen potrebbe avvisare che il programma non è firmato: «Ulteriori informazioni» → «Esegui comunque».

**Che cosa tocca in REAPER:** aggiunge una voce al menu Estensioni senza cambiare le altre, e prima fa una copia dei file del menu nella cartella `Copie del Ponte Resolve-REAPER`. Aggiunge anche una piccola estensione (3 KB) che fa comparire il menu Estensioni in un REAPER che non ha altre estensioni. Se non avevi mai personalizzato quel menu, le voci di SWS e simili passano nel sottomenu «Default menu: Main extensions».

**Per aggiornare** apri il Setup nuovo sopra il vecchio. **Per togliere tutto** usa Impostazioni di Windows > App: toglie le voci di menu e il programma, mai i tuoi lavori.

Le copie portatili di REAPER sono previste ma non ancora provate a fondo.

## Conteggio anonimo dei computer

Una volta al giorno il programma scarica un file di pochi byte da GitHub: serve solo a contare quanti computer lo usano. Non manda nomi, codici o contenuti. Come per ogni scaricamento, GitHub vede l'indirizzo Internet; noi vediamo solo il totale.

Succede solo quando usi una voce del ponte, mai da solo in sottofondo. È acceso di serie. **Per spegnerlo** (o riaccenderlo) apri di nuovo il Setup e togli il segno da «Conteggio anonimo dei computer»: la scelta resta anche negli aggiornamenti. Senza Internet il conteggio salta e il ponte funziona lo stesso.

## Dove finiscono i lavori

In una cartella nuova per ogni invio, con nome della timeline, data e ora, dentro la cartella dei progetti impostata in REAPER o, se non c'è, in `Documenti\REAPER Media`. I tuoi video non vengono copiati né modificati. Non spostare la cartella prima di aver fatto il ritorno.

---

☕ Se ti è utile: https://buymeacoffee.com/tures1955 · Problemi: [Issues](https://github.com/Tures55/tures55-resolve-reaper-windows/issues)

### Licenza
Gratuito per uso personale. Puoi condividere l'installatore originale, gratis e senza modificarlo, indicando questa pagina ufficiale: https://github.com/Tures55/tures55-resolve-reaper-windows

Il codice non è pubblico: chi sostiene il progetto con una [donazione](https://buymeacoffee.com/tures1955) lo riceve completo, per uso personale.

Progetto indipendente, non collegato a Blackmagic Design né a Cockos. DaVinci Resolve e REAPER sono marchi dei rispettivi proprietari.
