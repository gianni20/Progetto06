# Rete di sensori IoT su Mininet

Il progetto simula una rete con router OpenFlow 1.3, sensori distribuiti in tre
edifici e un collector HTTP. I sensori inviano misure lette da `misure.csv`;
il collector le salva in `dati_ricevuti.csv` e offre endpoint per consultarle.

## Requisiti

- Linux (le istruzioni seguenti sono per Ubuntu/Debian)
- Mininet e Open vSwitch
- Conda

Installa i componenti di rete di sistema:

```bash
sudo apt update
sudo apt install mininet openvswitch-switch iproute2 iputils-ping ethtool curl
```

Il progetto usa l'ambiente Conda chiamato `cn` per OS-Ken, Flask e Requests.
Se non esiste ancora, crealo e installa le dipendenze:

```bash
conda create -n cn python=3.10
conda activate cn
python -m pip install os-ken Flask requests
```

Se `cn` esiste già, attivalo e installa eventuali dipendenze mancanti con
`python -m pip install os-ken Flask requests`. Per conoscere il percorso del
Python dell'ambiente:

```bash
python -c "import sys; print(sys.executable)"
```

Esegui i comandi successivi dalla cartella principale del progetto, dove si
trovano `rete.py`, `nodi.csv` e `misure.csv`.

## Avvio

1. In un terminale, attiva `cn` e avvia il controller OS-Ken:

   ```bash
   conda activate cn
   python run_controller.py
   ```

   Lascialo in esecuzione. Il controller usa la porta OpenFlow `6653` e mette
   a disposizione l'API REST sulla porta `8080`.

2. In un secondo terminale, attiva `cn` e avvia Mininet con privilegi root.
   `rete.py` usa il Python di sistema per trovare Mininet; `PERCORSO_PY`
   indica il Python da usare per il collector nell'ambiente Conda:

   ```bash
   conda activate cn
   sudo env PERCORSO_PY="$CONDA_PREFIX/bin/python" $CONDA_PREFIX/bin/python3 rete.py
   ```

   Mininet avvia il collector e apre la propria CLI. Per fermare la rete,
   esegui `exit` nella CLI.

3. Dalla CLI di Mininet puoi avviare un sensore. Sostituisci il percorso
   nell'esempio con quello stampato dal comando `python -c ...` sopra:

   ```text
   mininet> sens01 /percorso/conda/envs/cn/bin/python sensore.py sens01 --max-invii 1
   ```

   `sensore.py` legge le misure di `sens01` da `misure.csv`. Rimuovi
   `--max-invii 1` per continuare a inviare; l'intervallo predefinito è un
   secondo e si può cambiare con `-T SECONDI`.

## Verifica e API

Dopo l'invio di almeno una misura, dalla CLI di Mininet interroga il collector:

```text
mininet> collector curl http://10.0.0.10:5000/sensor/sens01
mininet> collector curl http://10.0.0.10:5000/edificio/A
```

- `POST /sensor/data`: riceve una misura JSON dal sensore.
- `GET /sensor/<node_id>`: restituisce le misure del sensore; `?limit=10`
  limita il risultato alle ultime dieci (impostazione predefinita).
- `GET /edificio/<nome>`: restituisce numero e statistiche delle misure per
  l'edificio `A`, `B` o `C`.

Il collector salva le misure in `dati_ricevuti.csv`; ogni sensore crea anche un
file `log_<node_id>.csv` con esito e tempo di risposta degli invii.

## File di input

- `nodi.csv` definisce gli ID, gli edifici e gli indirizzi IP dei sensori
  usati per costruire la topologia.
- `misure.csv` contiene le misure associate agli ID dei sensori. Ogni ID
  lanciato deve comparire in questo file.

Per aggiungere o modificare sensori, mantieni coerenti i due CSV: gli edifici
ammessi sono `A`, `B` e `C`.
