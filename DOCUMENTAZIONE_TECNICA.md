# EsPeranZa mIRC Script - Documentazione Tecnica Dettagliata

## Analisi Tecnica Completa

### 1. Architettura del Sistema

#### Struttura Modulare
Lo script EsPeranZa utilizza un'architettura modulare basata su file INI separati per ogni funzionalità:

```
ini/
├── away.ini      # Sistema Away (51 righe)
├── ctcp.ini      # Risposte CTCP (61 righe)
├── eventi.ini    # Eventi IRC (48 righe)
├── raw.ini       # Gestione RAW (43 righe)
├── system.ini    # Protezioni sistema (322 righe)
├── tastiera.ini  # Configurazione tasti (298 righe)
├── logs.ini      # Sistema logging (72 righe)
├── soud.ini      # Player audio (59 righe)
├── dial.ini      # Dialog personalizzati
├── intro.ini     # Messaggi di benvenuto
├── nicklis.ini   # Gestione nicklist
└── socks.ini     # Configurazione proxy
```

#### File di Configurazione Principali

**mirc.ini** (230 righe):
- Configurazione base mIRC
- Impostazioni server IRC
- Configurazione colori e font
- Impostazioni DCC e file transfer
- Configurazione popup e menu

**remote.ini** (269 variabili):
- Sistema di variabili globali
- Configurazione protezioni
- Statistiche utenti
- Impostazioni canali

**popups.ini** (434 voci):
- Menu contestuali completi
- Integrazione Eggdrop
- Comandi ChanServ/NickServ
- Strumenti amministrativi

### 2. Sistema di Protezione Anti-Flood

#### Architettura Protezioni

Il sistema di protezione è organizzato in livelli gerarchici:

```mirc
# Livello 1: Protezioni Base
%Flood on          # Protezione flood generale
%text on           # Protezione text flood
%Nflood on         # Protezione notice flood

# Livello 2: Protezioni Avanzate
%Fjoin on          # Protezione join flood
%Notice on         # Protezione notice
%Deop off          # Protezione deop (disabilitata)
%Mop off           # Protezione mass op (disabilitata)

# Livello 3: Protezioni Specifiche
%Chanclone on      # Protezione cloni canale
%cclones on        # Protezione cloni attiva
%Flood on          # Protezione flood attiva
```

#### Meccanismi di Protezione

**1. Text Flood Protection:**
```mirc
on ^*:TEXT:*:#:{
  if ($nick != $me) { 
    inc %righe [ $+ [ $nick ] ] | .timer30 1 15 unset %righe [ $+ [ $nick ] ] 
  }
  if (%righe [ $+ [ $nick ] ] > 20) { 
    .ban # $nick 1 | .kick # $nick Sei stato Bannato per FLOOD DI TESTO
  }
}
```

**2. CTCP Flood Protection:**
```mirc
ctcp +1!:*:#:{
  inc %ctcpc $+ $site 1
  if (%ctcpc [ $+ [ $site ] ] >= 4) {
    .ignore -tu60 $wildsite
    if ($me isop $chan) {
      raw -q mode $chan +mi+b $wildsite
      raw -q kick $chan $nick :Protezione CTCP Flood
    }
  }
}
```

**3. Clone Detection:**
```mirc
on *:JOIN:#:{
  if ($me isop $chan) {
    if (%counterjoin [ $+ [ $site [ $+ [ $chan ] ] ] ] == 2) {
      inc %counterjoin $++ $site $++ $chan 1
      .timer 1 50 unset %counterjoin $++ $site $++ $chan
      clonejoin
    }
  }
}
```

### 3. Sistema Away Avanzato

#### Architettura Away

Il sistema away è implementato con un dialog personalizzato e gestione automatica:

```mirc
alias EAway {
  set %stardust $dialog(Dialog1)
  if (%stardust) unset %stardust
  else dialog -m Dialog1 Dialog1
}

dialog Dialog1 {
  title "Away Menager"
  size 177 106 233 46
  edit "", 2, 60 8 160 10, multi, return
  text "Inserisci motivo Away: ", 4, 4 8 56 8
  button "ok", 3, 64 24 156 12,ok
}
```

#### Funzionalità Away

**1. Auto-Risposta:**
```mirc
on ^*:TEXT:*:?:{ 
  .notice $nick Mi Spiace sono in Away per il seguente motivo ( $+ %motivoAway $+ )
  .notice $nick per un msg urgente scrivi ( /ctcp $me Away tuo messaggio )
  .closemsg $nick 
}
```

**2. Sistema CTCP Away:**
```mirc
ctcp 1:Away:{ 
  .write Liberty\Awaymsg.txt $2- 
  if ($2- == $null) { .notice $nick Il msg non è stato inserito }
  else { .notice $nick Msg è stato loggato con successo }
}
```

**3. Comando Torna:**
```mirc
alias torna { 
  .load -pc popups.ini 
  .disable #away 
  .disable #ctcp
  .nick %vecnick 
  .unset %vecnick
  .away 
  .echo -a Sei Tornato dal Away il tuo motivo è stato [ %motivoaway ]
}
```

### 4. Sistema CTCP Personalizzato

#### Architettura CTCP

Il sistema CTCP è completamente personalizzabile con dialog di configurazione:

```mirc
ctcp 1:VERSION:{ 
  if ($nick == $me) { 
    .ctcpreply [ $nick VERSION ] con EspEranza ScRipt V. 1.0
    .ctcpreply [ $nick CREATO ] da Fig[a]Ro` Sito Http://esperanzascript.tripod.com
  }
  else { notice $nick %version }
}
```

#### Dialog di Configurazione

```mirc
dialog ctcp {
  size -1 -1 625 110
  title "RisPosTe CTCp"
  box "Risposte CTCP", 1, 1 1 621 64
  edit "PING ", 2, 7 17 70 19, read, center
  combo 3, 80 17 183 5000,drop
  edit "TIME", 4, 7 37 70 19, read, center
  combo 5, 80 37 183 5000,drop
  edit "VERSION", 6, 310 17 70 19, read, center
  combo 7, 390 17 183 5000,drop
  edit "FINGER", 8, 310 37 70 19, read, center
  combo 9, 390 37 183 5000,drop
}
```

### 5. Sistema di Menu Contestuali

#### Architettura Menu

Il sistema di menu è organizzato in 4 popup principali:

**1. Query Popup (119 voci):**
- Azioni per query private
- Comandi CTCP
- Gestione DCC
- Controllo Eggdrop

**2. Channel Popup (140 voci):**
- Gestione canali
- Comandi ChanServ
- Strumenti amministrativi
- Configurazioni

**3. Nicklist Popup (35 voci):**
- Azioni per nicklist
- Comandi operatore
- Gestione utenti
- Controllo Eggdrop

**4. Background Popup (53 voci):**
- Azioni generali
- Giochi e utility
- Configurazioni
- Strumenti sistema

#### Esempi Menu

**Query Popup:**
```mirc
[qpopup]
n0=Whois:/whois $$1
n1=Dns:/dns $$1
n3=Configura..
n4=.Protezioni:/protec
n5=.Tastie\ra:/dialog -m tastiera tastiera
n6=.Title\Bar:/dialog -m titlebar titlebar
n7=.Risp\Ctcp:/dialog -m ctcp ctcp
n8=.Auto\Join:/dialog -m Autojoin Autojoin
n9=.Quit\mIRC:/dialog -m quit quit
```

**Channel Popup:**
```mirc
[cpopup]
n0=ToPic
n1=.TopIc GrigioChiAro:/topic # $$?="Scrivi cosa vuoi far uscire?"
n2=.TopIc Verde grigio:/ topic # $$?="Scrivi cosa vuoi far uscire?"
n3=.TopIc ^_^:/ topic # $$?="Scrivi cosa vuoi far uscire?"
n4=Giochini 
n5=.Esplorer :/run c:\windows\explorer.exe 
n6=.Calcolatrice :/run C:\WINDOWS\CALC.EXE
n7=.Freecell :/run C:\windows\FREECELL.exe
n8=.NotePad :/run notepad.exe
```

### 6. Sistema di Logging Avanzato

#### Architettura Logging

Il sistema di logging utilizza un dialog personalizzato con funzionalità avanzate:

```mirc
dialog Logs {
  title "==( LogSMenager )=="
  size 177 106 286 180
  list 1,2 4 282 132, size
  button "Visualliza il Logs Selezionato", 6,2 140 283 12
  button "Cancella tutti i File ", 7,2 155 283 12
}
```

#### Funzionalità Logging

**1. Ricerca Automatica:**
```mirc
alias FindLog {
  set %vdir Logs
  did -r Logs 1
  %mpx = 0
  %mpi = $findfile(%vdir,*,0)
  while (%mpx != %mpi) {
    inc %mpx
    did -za Logs 1 $findfile(%vdir,*.log,%mpx),.log
  }
}
```

**2. Cancellazione Automatica:**
```mirc
alias Elimina {
  .write -c $mircdirliberty\elimina.txt
  .set %nfind $findfile(%vdir,*.*,0) 
  .set %cfind 0
  .timer 1 0 Elimina1
}
```

### 7. Player Audio Integrato

#### Architettura Player

Il sistema audio utilizza un dialog personalizzato con funzionalità avanzate:

```mirc
dialog Sound {
  title "CoDeS pLayeR"
  size 177 106 200 103
  list 2, 4 8 140 88, size
  button "play", 3, 146 28 52 12
  button "Stop", 4, 146 44 52 12
  button "Visualizza Lista", 5, 146 60 52 12
  button "Open ", 6, 146 12 52 12
  button "Close Player", 7, 146 76 52 12
}
```

#### Funzionalità Player

**1. Ricerca File Audio:**
```mirc
alias dirfind {
  if (%pdir == $null) { .echo -a -mp3Find- Non Trovo mp3 in questa cartella }
  .write -c $mircdirliberty\mp3list.txt
  .set %nfind $findfile(%pdir,*.*,0) 
  .set %cfind 0
  .timer 1 0 filefind
}
```

**2. Gestione Lista Riproduzione:**
```mirc
alias filefind {
  :init
  if (%cfind == %nfind) { goto end }
  .inc %cfind
  write -a $mircdirliberty\mp3list.txt $findfile(%pdir,*.mp3,%cfind) 
  goto init
  :end
  .unset %nfind | .unset %cfind | .unset %ffind
}
```

### 8. Sistema di Tastiera Personalizzata

#### Architettura Tastiera

Il sistema di tastiera permette la configurazione completa dei tasti F1-F12:

```mirc
dialog tastiera { 
  size -1 -1 215 320
  box "Configurazione Tasti", 900, 1 1 212 270
  title " Configurazione Tastiera "
  edit "F1 ", 1, 5 17 70 19, read, center
  edit "F2 ", 2, 5 37 70 19, read, center
  # ... altri tasti F3-F12
}
```

#### Funzionalità Tastiera

**1. Configurazione Tasti:**
```mirc
on 1:dialog:Tastiera:edit:*:{ 
  if ($did == 13) { .set %F1 $did(13).text }
  if ($did == 14) { .set %F2 $did(14).text }
  # ... configurazione altri tasti
}
```

**2. Alias Tasti:**
```mirc
[aliases]
n4=f1 { %F1 }
n5=f2 { %F2 }
n6=f3 { %F3 }
# ... altri alias tasti
```

### 9. Sistema di Statistiche Avanzate

#### Tracking Utenti

Il sistema mantiene statistiche dettagliate per ogni utente:

```mirc
# Esempi statistiche
%righeFig[a]Ro` 15                    # 15 righe di testo
%joifl#veninsideFig[a]Ro` 19         # 19 join in #veninside
%ops#veninsideFig[a]Ro` 15           # 15 operazioni in #veninside
%deops#veninsideFig[a]Ro` 2          # 2 deop in #veninside
%kicks#veninsideFig[a]Ro` 1          # 1 kick in #veninside
```

#### Protezioni per Canale

```mirc
# Configurazione protezioni canali
%ops#veninsideChanServ 32            # 32 OP in #veninside
%ops#veninsideProva 2                # 2 OP in #veninside
%deops#veninsideFig[Away] 2          # 2 DEOP in #veninside
%chfl#veninsideSonGoten 4            # 4 channel flags in #veninside
```

### 10. Sistema di Protezione ASCII

#### Filtro Caratteri

Il sistema implementa un filtro avanzato per caratteri ASCII estesi:

```mirc
# Protezione caratteri ASCII
on ^*:TEXT:**:#:{ .kick # $nick Non utilizzare Codice Ascii }
on ^*:TEXT:*~*:#:{ .kick # $nick Non utilizzare Codice Ascii }
on ^*:TEXT:**:#:{ .kick # $nick Non utilizzare Codice Ascii }
# ... altri caratteri proibiti
```

### 11. Integrazione Eggdrop

#### Comandi Eggdrop

Il sistema include comandi completi per la gestione di bot Eggdrop:

```mirc
# Comandi Eggdrop
n27=.&Interface
n28=..Restart:/say .restart
n29=..Rehash:/say .rehash
n30=..&Channel
n31=...Jump servers:/say .jump $?="Server:"
n32=...Join channel:/say .tcl channel add $?="Channel to join:"
n33=...Part channel:/say .tcl channel remove $?="Channel to part:"
```

#### Gestione Utenti Bot

```mirc
# Gestione utenti Eggdrop
n37=...Delete User:/say .-user $?="Nick to delete:"
n38=...Add User:/say .+user $?="nick to add:" $?="HotMask of User:"
n39=...Change user flags:/say .chattr $?="Nick:" $?="Flag ([+]add & [-]remove):"
```

### 12. Sistema di Auto-Join

#### Configurazione Auto-Join

Il sistema supporta fino a 30 canali per auto-join:

```mirc
dialog AutoJoin {
  size -1 -1 349 360
  box "Entrata Automatica in un Chan", 1002, 1 1 348 320
  title "AutoJoin"
  edit "Entra", 1, 5 17 70 19, read, center
  # ... fino a 30 canali
}
```

#### Gestione Configurazione

```mirc
on 1:dialog:Autojoin:edit:*:{ 
  if ($did == 21) { write -l1 $mircdirLiberty/join.txt join $did(21).text | set %j1 $did(21).text }
  if ($did == 22) { write -l2 $mircdirLiberty/join.txt join $did(22).text | set %j2 $did(22).text }
  # ... gestione altri canali
}
```

## Conclusioni Tecniche

### Punti di Forza

1. **Architettura Modulare**: Sistema ben organizzato con file separati per ogni funzionalità
2. **Protezioni Avanzate**: Sistema multi-livello di protezione anti-flood
3. **Interfaccia Utente**: Dialog personalizzati per ogni funzionalità
4. **Automazione**: Sistema completo di automazione per gestione canali
5. **Integrazione**: Supporto completo per Eggdrop e servizi IRC

### Limitazioni Tecniche

1. **Dipendenze**: Script specifico per mIRC, non portabile
2. **Configurazione**: Richiede configurazione manuale estesa
3. **Compatibilità**: Limitato a Windows e mIRC
4. **Lingua**: Hardcoded in italiano

### Innovazioni Tecniche

1. **Sistema di Protezione Modulare**: Prima implementazione di protezioni multi-livello
2. **Dialog Personalizzati**: Interfaccia utente avanzata per configurazione
3. **Integrazione Eggdrop**: Supporto nativo per bot IRC
4. **Sistema di Statistiche**: Tracking avanzato di attività utenti

Lo script EsPeranZa rappresenta un esempio significativo dell'evoluzione degli script mIRC, combinando funzionalità avanzate di protezione, automazione e gestione con un'interfaccia utente sofisticata.
