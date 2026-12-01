# Emulatore TI-57 LCD

Emulatore della calcolatrice programmabile **TI-57 LCD**, realizzato con HTML,
CSS e JavaScript senza dipendenze o procedura di build.

## Demo online

Prova l'emulatore direttamente su [GitHub Pages](https://perekk.github.io/ti57lcd/ti57lcd-corrected.html).

## Avvio

Apri `ti57lcd-corrected.html` direttamente nel browser oppure avvia un server
locale dalla cartella del repository:

```sh
python3 -m http.server 8000
```

Visita quindi <http://localhost:8000/ti57lcd-corrected.html>.

`ti57lcd.html` è il file originale. `ti57lcd-corrected.html` è la copia di test
aggiornata con le correzioni e le funzioni descritte qui; mantenerla separata
evita di sostituire l'originale senza una richiesta esplicita.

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

Il link condiviso contiene lo stato in Base64 URL-safe nel parametro `state`.
Aprendo il link, l'emulatore ripristina quel contenuto; lo stato condiviso
prevale sui dati salvati localmente nel browser.

## Riferimento

Il comportamento e i limiti della variante LCD sono confrontati con la
[TI-57 LCD Quick Reference Guide](http://www.datamath.net/Manuals/TI-57LCD_QRG_US.pdf).