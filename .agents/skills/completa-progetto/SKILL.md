---
name: completa-progetto
description: Completa le attività approvate in TASKS.md e gli obiettivi applicabili di GOALS.md del repository, con verifiche e continuità operativa. Usa questa skill quando l'utente chiede di proseguire o completare il progetto; non avviare lavoro solo perché la skill è presente.
---

# Completa progetto

1. Leggi AGENTS.md, GOALS.md, TASKS.md e CHANGELOG.md alla radice e le istruzioni più specifiche applicabili. Se un registro manca, crealo a partire dalle evidenze attuali, senza inventare attività, obiettivi o approvazioni.
2. Verifica lo stato reale del repository, le versioni e le dipendenze. Seleziona le attività aperte, approvate e pertinenti all'obiettivo attivo, ordinandole per priorità e dipendenze. Non espandere lo scope a lavori non autorizzati.
3. Raggruppa attività compatibili, implementa, esegui le verifiche pertinenti, correggi regressioni e ripeti. Riduci chiamate e build ridondanti, ma non saltare controlli necessari.
4. Mantieni i quattro registri sincronizzati: ID, priorità, dipendenze, stato, evidenze e blocchi. Segna completato solo ciò che è verificato; conserva gli obiettivi permanenti e distingui test locali, CI, deploy ed eventuale collaudo reale. Se un'attività è bloccata, prosegui con quelle indipendenti.
5. Rispetta il formato X.Y.ZZ per ogni aggiornamento software (1.0.99 → 1.1.00); allinea i riferimenti di versione. Per sole modifiche documentali conserva la versione corrente. Raggruppa le pubblicazioni secondo AGENTS.md e le autorizzazioni effettive.
6. Non aggirare gate, permessi, conferme richieste, vincoli di sicurezza o privacy; non esporre credenziali. Pubblica o attiva funzionalità solo quando consentito e con le verifiche richieste dal progetto. Non modificare la produzione o altri repository fuori dallo scope autorizzato.
7. Continua fino al raggiungimento verificabile dello scope approvato, a un limite del sistema/budget o a un blocco reale che impedisca ulteriore lavoro utile. Concludi con risultati, evidenze e attività residue, senza dichiarare successo non verificato.

Per continuazione automatica tra turni, avvia un Goal nativo di Codex con `/goal` quando disponibile e richiama questa skill nel testo dell'obiettivo. La sola skill non attiva necessariamente Goal mode.
