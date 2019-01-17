La turbina eolica è una struttura in grado di convertire l'energia cinetica dell'aria (eolica) in energia elettrica.

Il funzionamento è molto realistico (quindi complesso) ed è dettagliato nella sezione Funzionamento.

## Oggetti presenti

### Anemometer (anemometro)
Questo strumento portatile misura la forza attuale del vento. 
**ATTENZIONE**: La forza del vento misurata dall'anemometro è misurata a terra e potrebbe pertanto essere notevolmente diversa da quella rilevata dalla turbina, che si trova a oltre 15 metri di altezza.

![immagine](https://user-images.githubusercontent.com/12469744/51335630-dd287e80-1a82-11e9-8c66-777445261a7b.png)


### Wind Turbine Baseplate (fondamenta della turbina eolica)
Questo oggetto permette di scavare e colare una fondamenta di cemento adatta per poter montare la turbina.

![immagine](https://user-images.githubusercontent.com/12469744/50722129-81491780-10ca-11e9-971d-d5bce90a0233.png)

Si crafta con dei cubi di argilla, dei cubi di ferro e un cavo di oro isolato 2 volte.

### Wind Turbine Blades (pale della turbina eolica)
Questo oggetto non ha alcun uso e serve solo per creare la turbina vera e propria.

![immagine](https://user-images.githubusercontent.com/12469744/50722142-bb1a1e00-10ca-11e9-834c-6f4570aab829.png)

### Wind Turbine Generator (generatore della turbina eolica)
Questo oggetto non ha alcun uso e serve solo per creare la turbina vera e propria.

![immagine](https://user-images.githubusercontent.com/12469744/50722151-da18b000-10ca-11e9-9c20-afc0cd9c83aa.png)

### Wind Turbine Tower (palo della turbina eolica)
Questo oggetto non ha alcun uso e serve solo per creare la turbina vera e propria.

![immagine](https://user-images.githubusercontent.com/12469744/50722173-50b5ad80-10cb-11e9-9265-63c848b343e6.png)

### Wind Turbine
Questo oggetto serve per il montaggio della turbina eolica. Il procedimento esatto viene descritto più sotto.

![immagine](https://user-images.githubusercontent.com/12469744/50722183-7ba00180-10cb-11e9-9c8a-766a65e6cf61.png)

## Montaggio e collegamento della turbina

0. Individuare il posto adatto al montaggio (seguire scrupolosamente le regole del Vento e quelle di lego11 sul server!)
1. Craftare le fondamenta: [Wind Turbine Baseplate](https://github.com/RAD750/RealEE/wiki/Wind-Turbine-(turbina-eolica)#wind-turbine-baseplate-fondamenta-della-turbina-eolica)
2. Craftare la turbina eolica: [Wind Turbine](https://github.com/RAD750/RealEE/wiki/Wind-Turbine-(turbina-eolica)#wind-turbine)
3. Fare clic destro con la fondamenta sul cubo dove si desidera montare la turbina. Appare del cemento.
4. Fare clic destro con la turbina eolica sulle fondamenta. Appare la turbina intera.
5. Collegare un cavo di fibra di vetro o superiore al cubo direttamente sottostante le fondamenta.

## Funzionamento

### Turbina
La turbina nel gioco rappresenta un modello di una turbina Ades bipala da 130 kW. La potenza massima di 130 kW viene raggiunta solo con venti di burrasca (25 m/s oppure forza 10 Beaufort). Oltre 25 m/s, la turbina va in imbardata e quindi la produzione è zero.

Con velocità di vento basse (meno di 2 Beaufort) la turbina potrebbe produrre poca o nessuna potenza, perché la velocità delle pale non è sufficiente ad eccitare l'alternatore.

Con velocità comprese tra 2 e 10 Beaufort la turbina eroga potenza in modo proporzionale alla velocità del vento.

### Vento
E' stato simulato il vento quanto più realisticamente possibile: non dipende infatti più dall'altitudine come nelle turbine IC², ma da una combinazioni di parametri quali l' ora del giorno, il bioma, il caso ed i fenomeni atmosferici eventualmente presenti.

**Biomi**

Ogni bioma ha o meno il suo vento caratteristico: gli oceani sono caratterizzati dagli alisei, la taiga dai venti polari, i deserti e le pianure da venti molto variabili di origine termica.

Di seguito una tabella riassuntiva (PROVVISORIA):
![immagine](https://user-images.githubusercontent.com/12469744/50722301-1f3de180-10cd-11e9-8e21-fd118ab044ac.png)

Spiegazione delle colonne:
* **Vento giorno** (e vento notte) indica il vento (forza Beaufort) che ci si può aspettare di trovare in quel bioma di giorno (oppure di notte).
* **Vento pioggia** e **vento temporale** indicano la forza vento che può soffiare quando piove oppure c'è un temporale.
* **Variabilità** indica se il vento soffierà costante oppure più a raffiche
* **Inversione termica** indica la presenza o meno del fenomeno di inversione termica (il vento cessa per un'ora circa all'alba e al tramonto).

Spiegazione dell'inversione termica: Ad esempio su una spiaggia, il mare tende a rimanere più freddo di giorno della terra. Per cui si ha una brezza di mare (l'aria calda sopra la terra sale e "aspira" aria fredda dal mare). Di notte si ha la situazione opposta (mare caldo e terra fredda) per cui si ha una brezza di terra che soffia verso il mare. All'alba e al tramonto si ha un breve periodo in cui i due corpi hanno temperature uguali per cui non possono soffiare le brezze termiche.