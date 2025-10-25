# EsPeranZa mIRC Script - Documentazione Tecnica

## Panoramica

**EsPeranZa** è uno script avanzato per mIRC creato da **Fig[a]Ro`** nel 2002. Questo script rappresenta un sistema completo di gestione e protezione per client IRC, con funzionalità avanzate di flood protection, gestione canali, e automazione.

### Informazioni Base
- **Nome**: EsPeranZa
- **Cognome**: BO !!
- **Data di Nascita**: 13/05/2002
- **Ideato da**: Fig[a]Ro`
- **Sito Web**: http://esperanzascript.tripod.com
- **Versione**: 1.0

## Architettura del Sistema

### Struttura Directory
```
esperanza script/
├── download/          # Directory per download
├── icon/             # Icone e sfondi
│   ├── app_icon.ico
│   └── Sfondi.jpg
├── ini/              # File di configurazione modulari
│   ├── away.ini      # Sistema Away
│   ├── ctcp.ini      # Risposte CTCP
│   ├── eventi.ini    # Eventi IRC
│   ├── raw.ini       # Gestione messaggi RAW
│   ├── system.ini    # Protezioni sistema
│   └── ...
├── liberty/          # File di dati e risorse
│   ├── ctcp.txt      # Risposte CTCP personalizzate
│   ├── ping.txt      # Risposte PING
│   ├── time.txt      # Risposte TIME
│   └── ...
├── logs/             # Directory log
├── sounds/           # File audio
├── mirc.ini          # Configurazione principale mIRC
├── remote.ini        # Script principale
├── popups.ini        # Menu contestuali
└── servers.ini       # Configurazione server
```

## Funzionalità Principali

### 1. Sistema di Protezione Anti-Flood

#### Protezioni Attive:
- **Text Flood Protection**: Protezione contro spam di testo
- **CTCP Flood Protection**: Protezione contro flood CTCP
- **Notice Flood Protection**: Protezione contro flood notice
- **Nick Flood Protection**: Protezione contro cambio nick massivo
- **Action Flood Protection**: Protezione contro flood di azioni
- **Invite Flood Protection**: Protezione contro inviti massivi

#### Meccanismi di Difesa:
```mirc
# Esempio di protezione text flood
on ^*:TEXT:*:#:{
  if ($nick != $me) { inc %righe [ $+ [ $nick ] ] | .timer30 1 15 unset %righe [ $+ [ $nick ] ] }
  if (%righe [ $+ [ $nick ] ] > 20) { 
    .ban # $nick 1 | .kick # $nick Sei stato Bannato per FLOOD DI TESTO
  }
}
```

### 2. Sistema Away Avanzato

#### Caratteristiche:
- **Dialog personalizzato** per inserire motivo away
- **Auto-risposta** con messaggio personalizzato
- **Sistema CTCP Away** per messaggi urgenti
- **Comando /torna** per tornare dall'away

#### Funzionalità:
```mirc
alias EAway {
  set %stardust $dialog(Dialog1)
  if (%stardust) unset %stardust
  else dialog -m Dialog1 Dialog1
}
```

### 3. Gestione Canali e Operatori

#### Protezioni Operatore:
- **Mass OP Protection**: Protezione contro OP massivi
- **Mass DeOP Protection**: Protezione contro DeOP massivi
- **Mass Kick Protection**: Protezione contro kick massivi
- **Channel OP Protection**: Protezione automatica OP

#### Gestione ChanServ:
- Comandi automatici per identificazione canali
- Gestione liste AOP/SOP/VOP/UOP
- Configurazione automatica modalità canale
- Sistema di ban automatici

### 4. Sistema CTCP Personalizzato

#### Risposte Configurabili:
- **VERSION**: Risposta personalizzata con info script
- **PING**: Risposta con messaggio personalizzato
- **TIME**: Risposta con orario personalizzato
- **FINGER**: Risposta con informazioni utente

#### Dialog di Configurazione:
```mirc
dialog ctcp {
  title "RisPosTe CTCp"
  edit "PING ", 2, 7 17 70 19, read, center
  combo 3, 80 17 183 5000,drop
  # ... altri controlli
}
```

### 5. Sistema di Menu Contestuali

#### Menu Disponibili:
- **Query Popup**: Azioni per query private
- **Channel Popup**: Azioni per canali
- **Nicklist Popup**: Azioni per nicklist
- **Background Popup**: Azioni generali

#### Funzionalità Menu:
- Gestione Eggdrop (bot IRC)
- Comandi ChanServ/NickServ
- Strumenti di amministrazione
- Giochi e utility

### 6. Sistema di Logging Avanzato

#### Caratteristiche:
- **Log Manager** con interfaccia grafica
- **Visualizzazione log** selezionati
- **Cancellazione automatica** log vecchi
- **Gestione directory** log personalizzate

### 7. Player Audio Integrato

#### Funzionalità:
- **CoDeS Player** per file MP3/WAV
- **Ricerca automatica** file audio
- **Lista riproduzione** personalizzabile
- **Controlli play/stop**

### 8. Sistema di Tastiera Personalizzata

#### Caratteristiche:
- **Configurazione tasti F1-F12**
- **Comandi personalizzati** per ogni tasto
- **Alias rapidi** per comandi comuni
- **Sistema di abbreviazioni**

## Configurazione Tecnica

### File di Configurazione Principali

#### mirc.ini
- Configurazione base mIRC
- Impostazioni server (irc.azzurra.org:6667)
- Configurazione colori e font
- Impostazioni DCC e file transfer

#### remote.ini
- **269 variabili** di configurazione
- Sistema di protezioni modulare
- Gestione statistiche utenti
- Configurazione protezioni per canale

#### popups.ini
- **Menu contestuali** completi
- **434 voci di menu** totali
- Gestione Eggdrop integrata
- Comandi ChanServ/NickServ

### Sistema di Protezione Modulare

#### Protezioni Attive:
```mirc
# Variabili di controllo
%Flood on          # Protezione flood generale
%text on           # Protezione text flood
%Nflood on         # Protezione notice flood
%Fjoin on          # Protezione join flood
%Notice on         # Protezione notice
%Deop off          # Protezione deop (disabilitata)
%Mop off           # Protezione mass op (disabilitata)
%Mkick off         # Protezione mass kick (disabilitata)
```

#### Protezioni per Canale:
- **#veninside**: 32 OP, 2 DEOP, 4 channel flags
- **#ark**: 37 OP, 2 DEOP, 1 kick
- **#motorace**: 45 OP, 1 DEOP, 1 kick
- **#irchelp**: 1 OP

### Sistema di Statistiche

#### Tracking Utenti:
- **Righe di testo** per utente
- **Join/Part** per canale
- **Operazioni** per utente
- **Kick/Ban** per utente

#### Esempi Statistiche:
```mirc
%righeFig[a]Ro` 15        # 15 righe di testo
%joifl#veninsideFig[a]Ro` 19  # 19 join in #veninside
%ops#veninsideFig[a]Ro` 15    # 15 operazioni in #veninside
```

## Funzionalità Avanzate

### 1. Sistema Clone Detection
- **Rilevamento automatico** cloni
- **Ban automatico** IP duplicati
- **Kick automatico** utenti clonati
- **Protezione canale** attiva

### 2. Sistema Eggdrop Integration
- **Comandi automatici** per bot Eggdrop
- **Gestione partyline** integrata
- **Controllo bot** remoto
- **Gestione utenti** bot

### 3. Sistema di Auto-Join
- **30 canali** configurabili per auto-join
- **Dialog di configurazione** completo
- **Gestione automatica** riconnessioni
- **Backup configurazioni**

### 4. Sistema di Protezione ASCII
- **Filtro caratteri** ASCII estesi
- **Kick automatico** per uso caratteri proibiti
- **Protezione canale** e query
- **Sistema di warning** automatico

## Comandi Principali

### Comandi Utente:
- `/EAway` - Entra in modalità away
- `/torna` - Torna dall'away
- `/protec` - Apri configurazione protezioni
- `/sound` - Apri player audio
- `/logs` - Gestione log

### Comandi di Configurazione:
- `/dialog -m tastiera tastiera` - Configurazione tasti
- `/dialog -m titlebar titlebar` - Configurazione titlebar
- `/dialog -m ctcp ctcp` - Configurazione CTCP
- `/dialog -m Autojoin Autojoin` - Configurazione auto-join

### Comandi di Protezione:
- `/scanclone` - Scansiona cloni
- `/kickclonenow` - Kick cloni immediato
- `/clonejoin` - Gestione join cloni

## Sicurezza e Protezioni

### Livelli di Protezione:
1. **Livello 1**: Protezioni base (flood, spam)
2. **Livello 2**: Protezioni avanzate (cloni, mass op)
3. **Livello 3**: Protezioni amministrative (ban, kick)
4. **Livello 4**: Protezioni sistema (ASCII, notice)

### Sistema di Ignore Automatico:
- **Ignore temporaneo** per flood
- **Ignore permanente** per abusi
- **Sistema di warning** progressivo
- **Auto-unignore** dopo timeout

## Compatibilità e Requisiti

### Requisiti Sistema:
- **mIRC 5.91** o superiore
- **Windows 95/98/ME/2000/XP**
- **Connessione Internet** stabile
- **Directory liberty/** per file di supporto

### Server Supportati:
- **irc.azzurra.org** (principale)
- **irc2.tin.it** (backup)
- **Altri server IRC** standard

## Note Tecniche

### Limitazioni:
- **Script specifico** per mIRC
- **Configurazione manuale** richiesta
- **Compatibilità** solo Windows
- **Lingua italiana** hardcoded

### Punti di Forza:
- **Sistema modulare** ben strutturato
- **Protezioni avanzate** multiple
- **Interfaccia utente** completa
- **Automazione** elevata

## Conclusioni

Lo script **EsPeranZa** rappresenta un sistema completo e sofisticato per la gestione di client IRC, con particolare attenzione alla sicurezza e all'automazione. La sua architettura modulare e le funzionalità avanzate lo rendono uno strumento potente per utenti esperti di IRC.

### Caratteristiche Distintive:
- **Sistema di protezione** multi-livello
- **Interfaccia utente** avanzata
- **Automazione** completa
- **Gestione canali** professionale
- **Integrazione Eggdrop** nativa

Questo script rappresenta un esempio significativo della cultura di scripting mIRC degli anni 2000, quando la comunità IRC italiana sviluppava strumenti avanzati per la gestione e protezione delle reti di chat.
