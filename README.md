# Timbrature Smart Pro

Gestione personale delle presenze in una sola pagina HTML (nessuna build).

- **Modello Smart**: timbrature, flessibilità e basket, minuti in più/extra/mancanti, smart working del mese.
- **Modello Completo**: in più assenze e permessi, straordinari o banca ore, trasferte con note spese.
- Export CSV, report Excel del mese e manuale d'uso in Word. Tema scuro/chiaro.
- Sincronizzazione tra dispositivi con Firebase (Firestore + accesso Google). Senza Firebase i dati restano nel browser.

I permessi vanno comunque gestiti in SAP: questa pagina è solo un aiuto personale.

## 1. Progetto Firebase (nuovo)

1. [console.firebase.google.com](https://console.firebase.google.com) → *Aggiungi progetto*.
2. *Build → Authentication → Inizia* → provider **Google** → abilita.
3. *Authentication → Impostazioni → Domini autorizzati* → aggiungi `<utente>.github.io`.
4. *Build → Firestore Database → Crea database* (modalità produzione, regione europea).
5. Scheda *Regole* di Firestore, incolla e pubblica:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/items/{doc} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

6. *Impostazioni progetto → Le tue app → Web (</>)* → registra l'app e copia `firebaseConfig`.
7. In `index.html` sostituisci i valori di `FIREBASE_CONFIG` (apiKey, authDomain, projectId, appId). La apiKey di Firebase non è un segreto: la sicurezza dipende dalle regole sopra.

## 2. GitHub Pages

1. Repository con `index.html`, `README.md`, `.nojekyll`.
2. Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
3. Apri `https://<utente>.github.io/<repository>/`, vai su **Altro** e premi *Accedi con Google* (o tocca la nuvola in alto).

Al primo accesso, se il cloud è vuoto, i dati già presenti nel browser vengono caricati. Dopo, ogni modifica si sincronizza in tempo reale.

I dati sono in `users/<uid>/items/<chiave>` (una voce per giornata, per giustificativo e per le impostazioni).
