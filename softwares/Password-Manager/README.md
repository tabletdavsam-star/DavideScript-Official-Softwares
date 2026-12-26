# DavideScript Password Manager

Password Manager ufficiale dell'ecosistema DavideScript, scritto in **DavideScript 3.0.0**.

## Funzionalità

- Configurazione iniziale con PIN principale e conferma.
- Generazione automatica di una chiave numerica per il cifrario di Cesare.
- Accesso tramite PIN.
- Salvataggio delle credenziali in `passwords.dat`.
- Cifratura e decifratura dei record con il cifrario di Cesare.
- Visualizzazione delle credenziali salvate.
- Generatore di password casuali.

## File creati

| File | Contenuto |
|---|---|
| `master_pin.txt` | PIN principale (prima riga) e chiave Cesare (seconda riga) |
| `passwords.dat` | Archivio dei record trasformati con il cifrario di Cesare |

I file vengono creati nella directory di lavoro da cui viene eseguito lo script.

## Esecuzione

Con DavideScript 3.0.0 installato:

```bash
DavideScript main.ScriptD
```

## Avviso di sicurezza

**Il cifrario di Cesare non offre sicurezza reale.** Ha pochissime chiavi possibili ed è facilmente decifrabile. Inoltre, il PIN e la chiave vengono conservati in chiaro in `master_pin.txt`. Questo progetto è dimostrativo e didattico: non inserire password reali o credenziali importanti.

## Autore

Software ufficiale realizzato dal creatore di DavideScript.
