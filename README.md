# Hdrone — Parrot Minidrone Competition

Progetto di controllo e guidance per la Parrot Minidrone Competition (Simulink / MATLAB).

## Guidance

Abbiamo implementato un guidance basato sulla **lunghezza di 5 rette** proiettate davanti al drone, distribuite tra **0° e 180°**. A ogni sample il guidance misura quanto è lunga ogni retta (cioè quanto "spazio libero" c'è in quella direzione) e sceglie la **retta più lunga come direzione migliore da seguire**.

Questo approccio dovrebbe funzionare bene per **tutti i path**: basta generarli dalla generazione delle traiettorie per vederli in azione.

## Limitazioni note

- **Dinamica di stop**: non abbiamo avuto tempo per implementare la logica di arresto del drone.
- **Scelta architetturale**: abbiamo deciso di **non usare le state machine** per la logica di controllo, ritenendo l'approccio attuale più **modulare**.
- **Sviluppo futuro**: una **state machine dedicata alla fermata** sarebbe la soluzione ideale da implementare per gestire lo stop.
