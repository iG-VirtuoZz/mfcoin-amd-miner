# mfcoin-amd-miner

Mineur OpenCL pour MFCoin 2.0, cartes AMD.
Comme pour le mineur officiel, il faut un node lancé avec `--enable-pow-rpc`.

Testé sur Vega 56 (~3,0 GH/s) et RX 580 8 Go (~1,5-1,7 GH/s), Ubuntu 22.04, pilote amdgpu + OpenCL.

Devrait aussi marcher (pas encore testé) : autres RX 400/500, Vega 64, Radeon VII, RX 5000, RX 6000.
Pas les RX 7000/9000 pour l'instant. Si votre carte n'est pas reconnue, le mineur affiche son nom : envoyez-le.
Un retour (carte, système, GH/s) aide à compléter la liste.

## Installation (Ubuntu ou HiveOS)

```
wget https://github.com/iG-VirtuoZz/mfcoin-amd-miner/releases/latest/download/mfcoin-amd-miner
chmod +x mfcoin-amd-miner
./mfcoin-amd-miner --validate-only
```

`--validate-only` vérifie que la carte calcule juste (« 8/8 » et « search OK »).

## Lancement

Une seule commande, toutes les cartes AMD du rig minent :

```
./mfcoin-amd-miner --rpc http://127.0.0.1:10091
```

Une carte seulement : ajouter `--device 0` (1re carte), `--device 1` (2e)… Toutes les options : `--help`.

Cartes AMD uniquement. Le mineur ne demande ni clé ni adresse : il parle seulement à votre node.

0 % de frais. Dons MFC : `0x9217484751ec4ef47b367496849e4e881b8d97c10cdd704a0fe3abed0261ff5d`
