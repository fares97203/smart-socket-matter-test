# Matter Smart Socket — WSL2 Test

Démonstration du protocole Matter avec un simulateur de prise connectée (socket) contrôlé via `chip-tool` sur WSL2.

## Build

```bash
cd ~/connectedhomeip
source scripts/activate.sh

# Fix dépendance miniaudio (si pas déjà fait)
curl -L https://raw.githubusercontent.com/mackron/miniaudio/master/miniaudio.h \
  -o third_party/miniaudio/repo/miniaudio.h

./scripts/build/build_examples.py \
  --target linux-x64-all-devices \
  --ninja-jobs 1 \
  build
```

## Terminal 1 — Démarrer le simulateur socket

```bash
rm -f /tmp/chip_kvs_socket
./out/linux-x64-all-devices/all-devices-app --device on-off-light:1
```

Attendre :
