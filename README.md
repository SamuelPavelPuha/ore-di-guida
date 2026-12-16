# Ore di guida

Web app installabile per contare le ore di guida di tre autisti durante un viaggio.
Funziona senza rete e senza server: i dati restano sul telefono, dentro l'app installata.

Pubblicazione: GitHub → Settings → Pages → Deploy from a branch → `main` / root.
Installazione su iPhone: apri l'indirizzo in Safari → Condividi → Aggiungi alla schermata Home, poi usa sempre l'icona.

Quando modifichi un file, cambia `VERSION` in `sw.js`: i telefoni prendono la nuova versione alla seconda apertura con rete.

Luoghi: a inizio e fine tratto l'app chiede la posizione al telefono. Per trasformare le coordinate in un nome di luogo le invia al servizio Nominatim di OpenStreetMap; senza rete salva le coordinate e mette il nome più tardi. Si disattiva nelle impostazioni.
