# Emulatore TI-57 LCD

Emulatore della calcolatrice programmabile **TI-57 LCD**, realizzato con HTML,
CSS e JavaScript senza dipendenze o procedura di build.

## Demo online

Prova l'emulatore direttamente su [live demo](https://perekk.github.io/ti57lcd/ti57_lcd.html).

## Avvio

Apri `ti57_lcd.html` direttamente nel browser oppure avvia un server
locale dalla cartella del repository:

```sh
python3 -m http.server 8000
```

Visita quindi <http://localhost:8000/ti57_lcd.html>.

`ti57_lcd_old.html` è il file originale. `ti57_lcd.html` è la versione
aggiornata con le correzioni e le funzioni descritte qui.

## Tastiera e programmazione

- Usa i pulsanti sullo schermo; `2nd` e `INV` selezionano le funzioni secondarie
  e inverse stampate sopra i tasti.
- `LRN` entra ed esce dall'apprendimento. In LRN, `SST` avanza, `BST` arretra,
  `DEL` elimina il passo selezionato e arretra automaticamente; `CP` cancella il
  programma.
- `PART` seleziona la partizione: da 1 a 7 memorie utente, con rispettivamente
  48, 40, 32, 24, 16, 8 o 0 passi di programma. Le memorie utente sono numerate
  da 0 a 6.
- È possibile usare anche la tastiera del computer per cifre e operatori
  aritmetici; `r` corrisponde a `R/S` ed `Esc` a `ON/C`.

## Gestione degli stati

Premi `2nd`, poi `ON/C` (etichetta `FILES`) per aprire il gestore. `SAVE`
richiede un nome; `LOAD` ripristina lo stato selezionato, `SHARE` copia un link
allo stato selezionato e `DEL` lo elimina dopo conferma. `CLOSE` torna alla
calcolatrice.

Uno stato nominato include programma, registri, display e stato di calcolo,
formato numerico e modalità angolare. Gli stati sono salvati nel `localStorage`
del browser: non vengono esportati automaticamente e non sono condivisi tra
browser o dispositivi. L'autosalvataggio della calcolatrice è separato e
mantiene la compatibilità con i dati preesistenti.

La lista degli stati include il programma predefinito **Fattori primi**: inserisci
un numero intero positivo, premi `R/S` e il programma mostra ogni fattore primo
tramite una pausa.

Il programma usa due memorie: `0` contiene il numero ancora da fattorizzare,
`1` il divisore candidato. `T` viene azzerato all'avvio; `X=t` salta il passo
successivo quando i valori sono diversi.

```text
00  LBL 0       Inizializza il numero e il divisore
01  STO 0
02  C.t
03  2
04  STO 1
05  LBL 1       Ripeti la ricerca
06  RCL 0       Se il residuo è 1, termina
07  -
08  1
09  =
10  X=t
11  GTO 2
12  RCL 0       Calcola il resto residuo / divisore
13  /
14  RCL 1
15  =
16  Frac
17  X=t         Se il resto è zero, mostra il fattore
18  GTO 4
19  RCL 1       Altrimenti incrementa il divisore
20  +
21  1
22  =
23  STO 1
24  GTO 1
25  LBL 4       Fattore trovato: mostrala e riduci il residuo
26  RCL 1
27  Pause
28  RCL 0
29  /
30  RCL 1
31  =
32  STO 0
33  GTO 1
34  LBL 2       Fine
35  R/S
```

Il link condiviso contiene lo stato in Base64 URL-safe nel parametro `state`.
Aprendo il link, l'emulatore ripristina quel contenuto; lo stato condiviso
prevale sui dati salvati localmente nel browser.

## Riferimento

Il comportamento e i limiti della variante LCD sono confrontati con la
[TI-57 LCD Quick Reference Guide](http://www.datamath.net/Manuals/TI-57LCD_QRG_US.pdf).