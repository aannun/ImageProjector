# Image Projector

Web app per proiettare un'immagine e adattarla alla superficie: sposta, ruota, scala, inclina (shear) e correggi la prospettiva (keystone / corner pin).

**Apri l'app:** https://aannun.github.io/ImageProjector/ (oppure apri `index.html` nel browser).

## Uso
- Trascina un'immagine nella pagina, premi `O` per aprirla, o incollala con `Ctrl+V`.
- `F` schermo intero, `H`/`Tab` nasconde il pannello.
- Mouse: trascina = sposta, `Shift`+trascina = ruota, rotella = scala, `Shift`+rotella = ruota.
- Tastiera (`Shift` ×10, `Alt` regolazione fine): frecce sposta, `Q`/`E` ruota, `+`/`-` scala, `Z`/`X` inclina X, `C`/`V` inclina Y.
- `P` modalità angoli (prospettiva): trascina i 4 punti, oppure `1`–`4` per sceglierne uno e frecce per spostarlo.
- `G` mostra una griglia sopra l'immagine per allineare.
- `M` cambia modalità: normale, bianco e nero (con contrasto), contorni (linee su sfondo scuro, con sensibilità, spessore e colore regolabili).
- `K` mostra/nasconde i segnalini di riferimento negli angoli dello schermo: restano fissi (non seguono le trasformazioni) e servono a ritrovare la posizione del foglio rispetto al proiettore se qualcosa si sposta.
- Da telefono/tablet: 1 dito sposta, 2 dita pizzica per scalare e ruota le dita per ruotare; il pulsante ⚙ in basso riapre il pannello. Su iPhone, per lo schermo intero usa "Aggiungi a Home" da Safari.

Immagine e impostazioni vengono salvate nel browser e ripristinate alla riapertura. Le impostazioni si possono anche esportare/importare in JSON.
