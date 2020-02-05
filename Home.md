# PongDuelSimulation

## Obiettivo

Questo repository fa riferimento al progetto per l'esame _Sistemi Distribuiti e Intelligenza Artificiale Distribuita_ della laurea magistrale in Ingegneria Informatica nell'Università di Modena e Reggio Emilia.

L'obiettivo di questo progetto consiste nell'utilizzo dell'ambiente multi-agente `PongDuel-v0` della libreria `ma-gym` ([repository](https://github.com/koulanurag/ma-gym)) per simulazioni di competizione e collaborazione fra agenti nel gioco. In ambito competitivo, gli agenti dovranno mettersi il più possibile in difficoltà (aumentando il numero di mosse dell'avversario e facendo punto); in ambito collaborativo, gli agenti dovranno collaborare per non perdere (diminuendo il numero di mosse del compagno ed evitando di far punto).

## Setup

È necessario preparare adeguatamente l'ambiente Python e installare la libreria `ma-gym`.

```bash
git clone https://github.com/koulanurag/ma-gym.git
mv ma-gym PongDuelSimulation
cd PongDuelSimulation
# eventuale creazione del virtual environment (suggerito)
# ...
python3 setup.py install
```

## Funzionamento

`ma-gym` è un'estensione della libreria `gym` ([repository](https://github.com/openai/gym)) di OpenAI. Pertanto, ne eredita tutte le interfacce e meccanismo di funzionamento.

L'ambiente `PongDuel-v0` si caratterizza per la presenza di due agenti che possono compiere tre azioni:

- `UP`
- `DOWN`
- `NOOP`

Le osservazioni che hanno dell'ambiente sono composte da 10 valori:

- coordinate dell'agente (y, x)
- coordinate della palla (y, x)
- vettore _one-hot_ della direzione della palla: `[NW, W, SW, SE, E, NE]`

A queste osservazioni ho aggiunto la seguente:

- coordinate dell'avversario (y, x)

Nello [script di testing](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/test.py) ho interposto fra l'ambiente e gli agenti un modello, ovvero un oggetto che si prende carico del caricamento degli agenti, dell'adattamento degli output per l'ambiente e dell'estensione delle osservazioni (come già anticipato).

Gli agenti ereditano da una classe astratta `Agent` e implementano il metodo `act`, che viene chiamato dal modello.

## Il mio approccio

Ho approcciato il problema iniziando a definire alcune semplici routine per gli agenti, come il raggiungimento di una certa posizione nella schermata di gioco, l'inseguimento continuo/discontinuo della palla.

Ho analizzato poi lo [script](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/ma_gym/envs/pong_duel/pong_duel.py) che implementa l'ambiente e analizzando le meccaniche di indirizzamento della palla all'impatto:

- se la si colpisce con il punto centrale, è più alta la probabilità di indirizzala dritto, ma con una buona probabilità di mandarla verso l'alto o verso il basso.
- se la si colpisce col bordo in alto, si ha la certezza di mandarla verso l'alto.
- se la si colpisce col bordo in basso, si ha la certezza di mandarla verso il basso.
- nelle situazioni intermedie, è maggiore la probabilità di non mandarla dritta.

Pertanto, ho dato la facoltà agli agenti di mandare la palla verso l'alto, il basso o dritto, modificando il punto di impatto.
**Nota bene:** non è assicurato che la palla vada dritto, anche se la si colpisce al centro.

Successivamente ho preso atto del fatto che gli agenti seguivano la palla compiendo movimenti non necessari. Quindi ho sviluppato una funzione che calcola il punto di arrivo della palla dopo un colpo, che sia questo diretto verso l'alto, verso il basso o dritto, tenendo conto dei possibili rimbalzi della palla. A seconda della posizione dell'avversario, l'agente competitivo selezionerà il colpo che più allontana la palla dall'avversario, mentre quello collaborativo tenderà a mandare la palla verso il compagno.

Infine, ho pensato a quali potessero essere le possibili azioni di difesa di un agente (ovvero, cosa fa l'agente quando la palla non è diretta verso di lui, quale posizione di sicurezza assumere). Le alternative sono le seguenti:

- non muoversi
- sostare nella parte centrale
- seguire la palla
- predire dove manderà la palla l'avversario

## Problema riscontrato e risolto

Ho dovuto mettere mano al codice dell'ambiente per risolvere un baco legato al rimbalzo della palla sulle pareti: la posizione della palla non veniva correttamente aggiornata e il rimbalzo spostava di due posizioni la palla sull'asse x. Nella situazione in cui la palla rimbalza uno step prima dell'impatto con l'agente, il risultato è che l'agente viene totalmente saltato dalla palla.

```python
# ma_gym/envs/pong_duel/pong_duel.py

# Vecchio frammento
def __update_ball_pos(self):
    if self.ball_pos[0] <= 1:
        self.curr_ball_dir = 'SE' if self.curr_ball_dir == 'NE' else 'SW'
    elif self.ball_pos[0] >= (self._grid_shape[0] - 2):
        self.curr_ball_dir = 'NE' if self.curr_ball_dir == 'SE' else 'NW'
#...

# Nuovo frammento
def __update_ball_pos(self):
    if self.ball_pos[0] <= 0:
        self.curr_ball_dir = 'SE' if self.curr_ball_dir == 'NE' else 'SW'
    elif self.ball_pos[0] >= (self._grid_shape[0] - 1):
        self.curr_ball_dir = 'NE' if self.curr_ball_dir == 'SE' else 'NW'
#...
```

## Osservazioni

Ho preso in considerazione il caso in cui gli agenti collaborano e il caso in cui competono; inoltre ho preso in considerazione anche le 4 variazioni di comportamento difensivo.

### coop_01_no_operation

![coop_01_no_operation](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/coop_01/output.gif)

Gli agenti raggiungono una certa posizione, tale da garantire loro di scambiarsi la palla senza più spostarsi. Il numero di movimenti è minimo, gli agenti non segnano mai.

### coop_02_middle

![coop_02_middle](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/coop_02/output.gif)

Gli agenti dopo il colpo si riportano al centro. Lo scambio è semplice, efficace, con pochi movimenti e gli agenti non segnano mai.

### coop_03_chase_ball

![coop_03_chase_ball](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/coop_03/output.gif)

Gli agenti seguono la palla prima e dopo ogni colpo. Spesso questo comportamento li porta a mandare la palla davanti, ma ci sono probabilità di mandare la palla anche verso l'alto o verso il basso. Il numero di movimenti è alto e gli agenti non segnano mai.

### coop_04_prediction

![coop_04_prediction](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/coop_04/output.gif)

Gli agenti dopo aver colpito la palla predicono l'azione che verrà presa dal compagno. Il numero di movimenti è basso, gli agenti non segnano mai, ma il risultato è che piccole variazioni delle predizioni portano gli agenti a compiere piccoli movimenti scattosi.

### comp_01_no_operation

![comp_01_no_operation](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/comp_01/output.gif)

Gli agenti sfruttano l'immobilità dell'avversario per scagliare la palla lontano da lui. È uno scenario di gioco avvincente, dove gli agenti possono anche segnare.

### comp_02_middle

![comp_02_middle](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/comp_02/output.gif)

Gli agenti si difendono molto bene stando al centro, perché hanno tempo per raggiungere la palla ovunque. Lo scenario non è molto avvincente e gli agenti non segnano.

### comp_03_chase_ball

![comp_03_chase_ball](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/comp_03/output.gif)

Gli agenti seguono sempre la palla, massimizzando quindi il numero di movimenti. Lo scenario non è quindi avvincente e gli agenti non segnano.

### comp_04_prediction

![comp_04_prediction](https://github.com/cristian-mercadante/PongDuelSimulation/blob/master/recordings/comp_04/output.gif)

Gli agenti in difesa predicono il possibile colpo dell'avversario e si posizionano sul punto d'impatto. Lo scenario è vede gli agenti muoversi in modo scattoso, in quanto cambiano a ogni step idea sull'azione da scegliere.
