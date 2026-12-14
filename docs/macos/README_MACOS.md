# HIF su macOS — guida rapida

Come scaricare, compilare e usare il toolchain HIF su macOS.

I repo vanno messi tutti nella stessa cartella:

```
<percorso>/
├── hif-core/
├── hif-frontend/
├── hif-backend/
├── hif-muffin/
└── hif-regression/
```

In tutti i comandi, sostituire `<percorso>` con questa cartella, scritta per intero: per esempio `$HOME/Desktop/HIF`. Evitare `~` (`~/Desktop/HIF`): dentro le virgolette `"..."` non viene espansa e il comando non trova i programmi.

Ordine da seguire: **hif-core → hif-frontend → hif-backend → hif-muffin → hif-regression**.

---
---

# Prerequisiti

Da fare **una volta sola**.

```sh
# Installa tutto il necessario con Homebrew
brew install cmake poco bison flex doxygen graphviz llvm icarus-verilog

# Rende disponibile clang-tidy in ogni nuovo terminale
echo 'export PATH="$PATH:$(brew --prefix llvm)/bin"' >> ~/.zshrc
source ~/.zshrc

# Libreria Python usata da hif-regression
python3 -m pip install --user pyyaml
```

---
---

# Scaricare i repo

```sh
# Crea la cartella e entraci
mkdir -p <percorso> && cd <percorso>

# Scarica i quattro repo del toolchain sul branch develop
for r in hif-core hif-frontend hif-backend hif-muffin; do
  git clone --branch develop https://github.com/hif-project/$r.git
done

# Scarica hif-regression (ha solo il branch main)
git clone https://github.com/hif-project/hif-regression.git
```

## Correzioni per macOS

Servono finché le correzioni non sono state unite in `develop`. Su ogni repo si passa al branch `fix/macos-build`:

```sh
# Da dentro <percorso>
for r in hif-core hif-frontend hif-backend hif-muffin; do
  git -C $r fetch origin
  git -C $r checkout fix/macos-build
done
```

---
---

# hif-core

## Build

```sh
# Entra nel repo
cd <percorso>/hif-core

# Crea la cartella di build ed entraci
mkdir -p build && cd build

# Configura il progetto
cmake ..

# Compila
make -j$(sysctl -n hw.ncpu)
```

## Test

```sh
# Da dentro hif-core/build
ctest --output-on-failure
```

## Facoltativi

```sh
# Da dentro hif-core/build

# Installa la libreria in ~/hif-install
cmake --install . --prefix ~/hif-install

# Analisi statica del codice
# (se dice "No rule to make target": clang-tidy non è nel PATH,
#  rifare il passo dei Prerequisiti e poi rilanciare cmake ..)
make hif_clang_tidy

# Documentazione
make hif_documentation
open html/index.html
```

---
---

# hif-frontend

Richiede **hif-core già compilato**.

## Build

```sh
# Entra nel repo
cd <percorso>/hif-frontend

# Crea la cartella di build ed entraci
mkdir -p build && cd build

# Configura il progetto usando il Bison di Homebrew
cmake -DBISON_EXECUTABLE=$(brew --prefix bison)/bin/bison ..

# Compila
make -j$(sysctl -n hw.ncpu)
```

## Test

```sh
# Da dentro hif-frontend/build
ctest --output-on-failure
```

## Uso

```sh
# Da dentro hif-frontend/build

# Mostra le opzioni disponibili
./verilog2hif --help
./vhdl2hif --help

# Traduce un file Verilog in HIF (crea full_adder_v.hif.xml)
./verilog2hif -o full_adder_v ../examples/full_adder.v

# Traduce un file VHDL in HIF (crea full_adder_vhdl.hif.xml)
./vhdl2hif -o full_adder_vhdl ../examples/full_adder.vhdl
```

I file di esempio sono nella cartella `hif-frontend/examples/`.

## Facoltativi

```sh
# Da dentro hif-frontend/build

# Documentazione
make frontend_documentation
open html/index.html
```

---
---

# hif-backend

Richiede **hif-core già compilato**. Per i test serve anche **hif-frontend già compilato**.

## Build

```sh
# Entra nel repo
cd <percorso>/hif-backend

# Crea la cartella di build ed entraci
mkdir -p build && cd build

# Configura il progetto
cmake ..

# Compila
make -j$(sysctl -n hw.ncpu)
```

## Test

```sh
# Da dentro hif-backend/build
ctest --output-on-failure
```

## Uso

```sh
# Da dentro hif-backend/build

# Mostra le opzioni disponibili
./hif2verilog --help
./hif2vhdl --help

# Traduce un file HIF in Verilog
# (-D = cartella di uscita; crea roundtrip_verilog/full_adder.v)
./hif2verilog -D roundtrip_verilog ../../hif-frontend/build/full_adder_v.hif.xml

# Traduce lo stesso file HIF in VHDL
# (crea roundtrip_vhdl/src/full_adder.vhd)
./hif2vhdl -D roundtrip_vhdl ../../hif-frontend/build/full_adder_v.hif.xml

# Mostra i file generati
cat roundtrip_verilog/full_adder.v
cat roundtrip_vhdl/src/full_adder.vhd
```

Il file `full_adder_v.hif.xml` si crea prima con hif-frontend (vedi la sezione Uso di hif-frontend).

## Facoltativi

```sh
# Da dentro hif-backend/build

# Documentazione
make backend_documentation
open html/index.html
```

---
---

# hif-muffin

Richiede **hif-core già compilato**. Per i test servono anche **hif-frontend e hif-backend già compilati** e Icarus Verilog.

## Build

```sh
# Entra nel repo
cd <percorso>/hif-muffin

# Crea la cartella di build ed entraci
mkdir -p build && cd build

# Configura il progetto (scarica da solo la libreria json)
cmake ..

# Compila
make -j$(sysctl -n hw.ncpu)
```

## Test

```sh
# Da dentro hif-muffin/build
ctest --output-on-failure
```

## Uso: esempio and2

```sh
# Entra nella cartella dell'esempio
cd <percorso>/hif-muffin/examples/and2

# Rende disponibili i programmi HIF in questo terminale
export PATH=<percorso>/hif-frontend/build:<percorso>/hif-backend/build:<percorso>/hif-muffin/build:$PATH

# Cartella per i file generati
mkdir -p work

# 1. Verilog → HIF
verilog2hif -o work/and2 and2.v

# 2. Elenco dei guasti (stuck-at-0 / stuck-at-1)
muffin work/and2.hif.xml --list-faults work/faults.json
cat work/faults.json

# 3. Inserisce i guasti nel design
muffin work/and2.hif.xml --instrument -o work/and2_instrumented.hif.xml

# 4. HIF → Verilog
( cd work && hif2verilog and2_instrumented.hif.xml -D generated )
cat work/generated/and2.v

# 5. Simulazione (deve finire con RESULT: PASS)
iverilog -o work/sim work/generated/and2.v tb.v
vvp work/sim

# Oppure tutti i passi in un colpo (deve finire con SUCCESS)
./run.sh
```

## Facoltativi

```sh
# Da dentro hif-muffin/build

# Documentazione
make muffin_documentation
open html/index.html
```

---
---

# hif-regression

Prova insieme tutti i programmi su più di 100 design. Richiede **hif-frontend, hif-backend e hif-muffin già compilati**.

```sh
# Entra nel repo
cd <percorso>/hif-regression

# Prova tutti i design con i programmi compilati
# (i file intermedi vanno in <percorso>/regression-work, fuori dal repo)
PATH="<percorso>/hif-frontend/build:<percorso>/hif-backend/build:<percorso>/hif-muffin/build:$PATH" \
  python3 scripts/run_regression.py --manifest-label develop --work-dir ../regression-work

# Riepilogo in Markdown
python3 scripts/report.py
```

Risultato atteso: nessun `Crash`, `Fail` o `Timeout`. I design `XFAIL` sono errori già noti.

Per avere gli stessi risultati della CI, compilare i repo in **Release**: al posto di `cmake ..` usare `cmake -DCMAKE_BUILD_TYPE=Release ..` (per hif-frontend aggiungere anche `-DBISON_EXECUTABLE=...`).

## Facoltativi

```sh
# Da dentro hif-regression

# Prova il frontend su benchmark esterni (li scarica da GitHub)
PATH="<percorso>/hif-frontend/build:$PATH" \
  python3 scripts/run_external_regression.py
```
