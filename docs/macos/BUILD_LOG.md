# Build del toolchain HIF su macOS

Storico completo del lavoro per compilare e usare il toolchain HIF su macOS (Apple Silicon, AppleClang 21, Homebrew, CMake 4.5.1): `hif-core`, `hif-frontend`, `hif-backend`, `hif-muffin` e `hif-regression`.
I README ufficiali dichiarano supportato **solo Linux**: qui sono raccolti i passaggi, gli errori incontrati, le cause e le correzioni. Per i soli comandi, senza la storia degli errori, vedere **README_MACOS.md**.

Struttura delle cartelle (repo affiancati, nessun `make install` necessario):

```
~/Desktop/UNI/RICERCA/HIF/
├── hif-core/
├── hif-frontend/
├── hif-backend/
├── hif-muffin/
└── hif-regression/
```

Le sezioni 1–2d seguono l'ordine in cui è stato fatto il lavoro: core, frontend e backend sono stati provati prima su `main` e poi rifatti su `develop` (sezione 4). La sezione 5 è il test finale da zero, tutto su `develop`.

Legenda stato: ✅ verificato su Mac · 🔄 in corso · ⏳ da fare

---

## 0. Dipendenze

```sh
brew install cmake poco          # obbligatori per hif-core
brew install bison flex          # obbligatori per hif-frontend
brew install doxygen graphviz    # documentazione (graphviz = diagrammi, toglie "missing components: dot")
brew install llvm                # clang-tidy
```

Il compilatore C++ è AppleClang, già incluso negli Xcode Command Line Tools.

### clang-tidy nel PATH

macOS **non include clang-tidy**: arriva con il pacchetto `llvm` di Homebrew, che non viene messo nel PATH.
Va aggiunto **in fondo** al PATH (così il compilatore resta quello di Apple e da LLVM si prende solo ciò che manca), **prima** di lanciare `cmake`, altrimenti i target `hif_clang_tidy` non vengono creati:

```sh
# Aggiunge in fondo al PATH la cartella dei programmi LLVM di Homebrew.
# Non stampa nulla: nessun messaggio = ha funzionato.
# Si può lanciare da qualsiasi cartella: modifica la finestra del terminale, non i file.
export PATH="$PATH:$(brew --prefix llvm)/bin"

# Verifica: deve stampare la versione (es. "Homebrew LLVM version 23.1.7").
# Se stampa "command not found", llvm non è installato → brew install llvm
clang-tidy --version
```

- **Senza** questo passo cambia una sola cosa: cmake non trova clang-tidy, non crea i target `hif_clang_tidy` / `hif_clang_tidy_fix` e il punto 1.5 non si può fare. Tutto il resto funziona.
- Si può aggiungere anche dopo: fare l'`export` e rilanciare `cmake ..` dentro `build/`.
- L'`export` vale **solo per la finestra di terminale corrente**: tutti i passi successivi vanno fatti nella stessa finestra. Per non ripeterlo ogni volta:
  ```sh
  echo 'export PATH="$PATH:$(brew --prefix llvm)/bin"' >> ~/.zshrc   # lo salva nella config della shell
  source ~/.zshrc                                                    # lo applica subito
  ```

#### Cos'è il PATH

Quando si scrive un comando (es. `clang-tidy`, `bison`), il terminale lo cerca nelle cartelle elencate nella variabile `PATH`, in ordine, e usa il primo che trova (`echo $PATH` per vederle).
Homebrew non mette nel PATH alcuni pacchetti (`llvm`, `bison`, `flex`) per non coprire le versioni di sistema: vanno aggiunti a mano o indicati a CMake con il percorso completo.

---

## 1. hif-core

Branch delle modifiche: `fix/macos-build`

### 1.1 Build ✅

Sostituire `<percorso>` con la cartella in cui si trova il clone di `hif-core`.

```sh
# Entra nella cartella del repository (dove si trova CMakeLists.txt)
cd <percorso>/hif-core

# Controlla branch corrente e modifiche non committate
git status

# Cancella una eventuale build precedente, per ripartire da zero
# (elimina anche la cache di CMake, CMakeCache.txt)
rm -rf build

# Crea la cartella di build ed entraci: i file compilati restano separati dai sorgenti
mkdir build && cd build

# Configura il progetto: legge ../CMakeLists.txt, cerca dipendenze
# (Poco, Doxygen, clang-tidy...) e genera i Makefile dentro build/
cmake ..

# Compila; -j usa tutti i core della CPU per compilare in parallelo
# (sysctl -n hw.ncpu = numero di core su macOS; su Linux usare $(nproc))
make -j$(sysctl -n hw.ncpu)
```

Risultato atteso: `[100%] Built target ...` senza righe `error:`. I warning (vedi sotto) non bloccano: se arriva al 100% si può andare avanti.

Note:
- **Tipo di build**: senza `-DCMAKE_BUILD_TYPE` il progetto sceglie **Debug** (lo stampa cmake: `Setting build type to 'Debug'`), cioè senza ottimizzazioni e con i simboli per il debugger. Per una build ottimizzata: `cmake -DCMAKE_BUILD_TYPE=Release ..`
- **Opzioni sui warning** (`STRICT_WARNINGS`, `WARNINGS_AS_ERRORS`, vedi 1.3): controllano solo quali avvisi mostra il compilatore e se trattarli come errori. Sono indipendenti dal tipo di build e si possono combinare, es. `cmake -DCMAKE_BUILD_TYPE=Release -DWARNINGS_AS_ERRORS=ON ..`
- Lo standard C++17 è già impostato dal `CMakeLists.txt` di hif-core.
- Ogni `-DNOME=valore` viene salvato nella cache: resta valido finché non lo si cambia o si cancella `build/`.

#### Correzione necessaria su macOS (committata)

**`src/application_utils/portability.cpp`, riga 51**: `__mode_t` è un tipo interno della glibc (Linux) e non esiste su macOS, qualunque sia lo standard C++.

```cpp
// prima
return mkdir(path, static_cast<__mode_t>(mode));
// dopo (portabile, valido anche su Linux)
return mkdir(path, static_cast<mode_t>(mode));
```

Commit:
```
Use portable mode_t instead of glibc-internal __mode_t
```

#### Warning noti (non bloccanti)

- `sprintf is deprecated` (`FileStructure.cpp`, `NodeVisitor.cpp`): l'SDK di Apple segnala `sprintf`, su Linux non compare.
- **Bug reale da segnalare**: `src/analysis/analyzeProcesses.cpp` righe 328–330
  ```cpp
  std::string asynchName = nullptr;   // undefined behavior
  ```
  Costruire una `std::string` da `nullptr` è UB (crash probabile a runtime). Correzione: `std::string asynchName;` — da fare in un branch separato (es. `fix/string-nullptr-init`).

### 1.2 Test ✅

```sh
# Esegue i test registrati in CMake; mostra l'output solo dei test che falliscono
ctest --output-on-failure
```

Risultato su Mac: tutti i test passati.

`ctest` deve sapere qual è la cartella di build. Due forme equivalenti, cambia solo da dove si lanciano:

```sh
# Da dentro hif-core/build/ (dove ci si trova dopo make)
ctest --output-on-failure

# Da hif-core/ (forma usata dal README ufficiale)
ctest --test-dir build --output-on-failure
```

Lanciando la forma con `--test-dir build` da dentro `build/`, ctest cercherebbe `build/build/` e risponderebbe `No tests were found`.

### 1.3 Opzioni di compilazione ✅

Opzioni definite dal `CMakeLists.txt` di hif-core (non sono standard di CMake):

- `STRICT_WARNINGS` (default ON): attiva molti avvisi in più (es. `-Wsign-conversion`, `-Wnonnull`).
- `WARNINGS_AS_ERRORS` (default OFF): ogni avviso diventa un errore, la compilazione si ferma.

Non c'entrano con `CMAKE_BUILD_TYPE` (Debug/Release), che è standard di CMake e decide ottimizzazioni e simboli di debug: le due cose sono indipendenti e si combinano.

| | Cosa decide | Chi la definisce |
|---|---|---|
| `CMAKE_BUILD_TYPE` | come viene compilato (Debug = debuggabile, Release = ottimizzato) | CMake (vale per ogni progetto) |
| `STRICT_WARNINGS` / `WARNINGS_AS_ERRORS` | cosa segnala il compilatore e se fermarsi | hif-core |

Prova con il comando completo del README ufficiale (da dentro `build/`):

```sh
# Riconfigura con avvisi severi (STRICT_WARNINGS=ON) e avvisi trattati come errori (WARNINGS_AS_ERRORS=ON).
# STRICT_WARNINGS=ON è già il default, ma scriverlo rende esplicita la configurazione.
cmake -DSTRICT_WARNINGS=ON -DWARNINGS_AS_ERRORS=ON ..

# Ricompila con le nuove opzioni
make -j$(sysctl -n hw.ncpu)
```

Risultato su Mac ✅: la compilazione si ferma come previsto, con **3 errori**, tutti in `src/analysis/analyzeProcesses.cpp`:

```
analyzeProcesses.cpp:328:33: error: null passed to a callee that requires a non-null argument [-Werror,-Wnonnull]
  328 |     std::string asynchName    = nullptr;
analyzeProcesses.cpp:329:33: error: ... [-Werror,-Wnonnull]
  329 |     std::string asynchPosName = nullptr;
analyzeProcesses.cpp:330:33: error: ... [-Werror,-Wnonnull]
  330 |     std::string asynchNegName = nullptr;
```

- Sono il bug reale già segnalato (costruire `std::string` da `nullptr` è undefined behavior): con `WARNINGS_AS_ERRORS=ON` diventa bloccante.
- I `sprintf is deprecated` di `FileStructure.cpp` restano **warning** anche con `-Werror`: non bloccano.
- Quindi, correggendo le righe 328–330 (branch `fix/string-nullptr-init`), hif-core compilerebbe anche con `WARNINGS_AS_ERRORS=ON`.

Poi ripristinare la configurazione normale (le opzioni restano salvate nella cache finché non si cambiano):

```sh
# Torna ai default: avvisi severi attivi, ma non bloccanti
cmake -DSTRICT_WARNINGS=ON -DWARNINGS_AS_ERRORS=OFF ..
```

### 1.4 Installazione ✅

Il README ufficiale usa `make install`, che copia libreria e header in `/usr/local` (cartella di sistema, richiede `sudo` sia su macOS sia su Linux, e mescola i file con quelli di sistema).
Qui si installa invece in una cartella personale. L'installazione **non serve** a hif-frontend, che usa la cartella affiancata.

```sh
# 1) Riporta la build alla configurazione normale (dopo la prova dell'1.3 la build è incompleta)
cmake -DSTRICT_WARNINGS=ON -DWARNINGS_AS_ERRORS=OFF ..

# 2) Ricompila, così tutti i file da installare esistono
make -j$(sysctl -n hw.ncpu)          # su Linux: make -j$(nproc)

# 3) Installa in ~/hif-install invece che in /usr/local.
#    Equivale a "make install", ma --prefix permette di scegliere la destinazione.
#    Funziona uguale su macOS e Linux (richiede CMake ≥ 3.15).
cmake --install . --prefix ~/hif-install

# 4) Controlla cosa è stato installato (attesi include/ e lib/)
ls -R ~/hif-install | head -30
```

Risultato su Mac ✅: in `~/hif-install` compaiono `include/hif/` (header della libreria: `hif.hpp`, `HifFactory.hpp`, `HifVisitor.hpp`, sottocartelle `analysis/`, `classes/`, `manipulation/`, …) e `lib/` (la libreria compilata, verificabile con `ls ~/hif-install/lib`).

- Per disinstallare: `rm -rf ~/hif-install`
- Alternativa alla lettera del README ufficiale (sconsigliata): `sudo make install` → installa in `/usr/local`.

### 1.5 Analisi statica con clang-tidy ✅

Richiede clang-tidy nel PATH **prima** di `cmake` (vedi sezione 0).

```sh
make hif_clang_tidy       # solo report, non modifica nulla
```

`make hif_clang_tidy_fix` **modifica i sorgenti**: da lanciare solo su un branch dedicato, separato da `fix/macos-build`.

Consiglio: l'output è enorme (~150.000 righe, 12 MB), conviene salvarlo su file:

```sh
make hif_clang_tidy 2>&1 | tee clang-tidy-report.txt   # mostra a schermo e salva su file
```

#### Risultato su Mac (clang-tidy 23.1.7) ✅

Analizzati tutti i **567 file** (header e sorgenti). Il comando termina con `Found compiler error(s)` e `make: *** Error 2`, ma il report è completo: l'errore finale dipende solo da 20 errori di compilazione nell'analisi di singoli header (vedi sotto).

**1. Errori (20) — header non autosufficienti, non bug del codice**

clang-tidy analizza ogni header **da solo**; questi header usano tipi senza includere il file che li definisce. Nella build normale compilano perché vengono inclusi dopo altri header.

| Header | Errore | Probabile include mancante |
|---|---|---|
| `include/hif/hif_utils/operatorUtils.hpp` (17) | `no type named 'Operator' in namespace 'hif'` | header che definisce `hif::Operator` (es. `hifEnums.hpp`) |
| `include/hif/manipulation/transformConstant.hpp` (2) | `no member named 'HIFSemantics'` | header che dichiara `HIFSemantics` |
| `include/hif/semantics/getInstantiatedType.hpp` (1) | `use of undeclared identifier 'HIFSemantics'` | come sopra |

Correzione possibile: aggiungere l'`#include` mancante in ciascun header (da verificare, branch separato).

**2. Possibili bug reali (clang-analyzer) — da verificare uno per uno, possono essere falsi positivi**

- *Use after free* (`clang-analyzer-cplusplus.NewDelete`): `src/BListHost.cpp:290-295`, `src/PrintXmlVisitor.cpp:2766-2772` (con `Poco::AutoPtr`)
- *Null passato a parametro non-null*: `src/analysis/analyzeProcesses.cpp:328` (il bug `std::string = nullptr` già noto), `src/manipulation/fixTemplateParameters.cpp:184`, `src/manipulation/mergeTrees.cpp:480`, `src/semantics/SystemCSemantics_methods.cpp:1515`
- *Chiamata su puntatore null* (`clang-analyzer-core.CallAndMessage`, 18 casi): `equals.cpp:456`, `fixRangesDirection.cpp:311`, `flattenDesign.cpp:551/559`, `matchObject.cpp:47`, `prefixTree.cpp:260`, `rebaseTypeSpan.cpp:260`, `removeUnusedDeclarations.cpp:107`, `resolveTemplates.cpp:660`, `simplifyExpression.cpp:1194`, `sortParameters.cpp:69/83/395`, `transformSwitchToIf.cpp:308`, `VHDLSemantics.cpp:3004`, `mapStandardSymbols.cpp:379`, `standardizeHif.cpp:1026`
- `strcpy` insicuro: `FileStructure.cpp:662`, `NodeVisitor.cpp:282`

**3. Warning di stile/modernizzazione (~29.000) — non bug**

I più frequenti: `modernize-use-trailing-return-type` (8358), `readability-braces-around-statements` (5167), `modernize-use-override` (2630), `modernize-use-auto` (2351), `cppcoreguidelines-owning-memory` (2176). Sono preferenze di stile: correggerli in massa con `hif_clang_tidy_fix` cambierebbe centinaia di file, da concordare con chi mantiene il repo.

I ~3,9 milioni di warning "suppressed in non-user code" sono negli header di sistema e di Poco: ignorati di proposito.

### 1.6 Documentazione ✅

Risultato su Mac (Doxygen 1.18.0): `[100%] Built target hif_documentation`, nessun errore, 761 pagine generate, ~260 warning non bloccanti:
- ~130 `no uniquely matching class member found` (commenti che non corrispondono a una dichiarazione)
- ~20 blocchi `\code` non chiusi o commenti C dentro blocchi di codice (es. `HifNodeRef.hpp:19`, `MapVisitor.hpp:80-103`)
- 9 gruppi Doxygen inesistenti, membri non documentati di `MapVisitor`
- alcuni grafi delle include non generati perché troppo grandi (limite di Doxygen, non un errore)

Verifica del target prima di lanciarlo: `make help | grep documentation`.

```sh
make hif_documentation
find . -name index.html -path "*html*"
open <percorso_trovato>
```

---

## 2. hif-frontend ✅ (con problemi aperti)

Branch delle modifiche: `fix/macos-build` (stesso nome usato in hif-core), creato da `develop` (sezione 4) e **pubblicato**.

Richiede `hif-core` **già compilato** (trovato automaticamente come cartella affiancata `../hif-core`).

### 2.1 Build

Sostituire `<percorso>` con la cartella che contiene i due repo.

```sh
# Entra nella cartella del repository (dove si trova CMakeLists.txt)
cd <percorso>/hif-frontend

# Cancella una eventuale build precedente (e la sua cache)
rm -rf build
mkdir build && cd build

# Configura. Su macOS va indicato il Bison 3.x di Homebrew (vedi Problema 1).
# Su Linux basta: cmake ..
cmake -DBISON_EXECUTABLE=$(brew --prefix bison)/bin/bison ..

# Compila con tutti i core (Linux: make -j$(nproc))
make -j$(sysctl -n hw.ncpu)
```

Risultato atteso: `Building parser with bison 3.x` e `[100%] Built target verilog2hif` / `vhdl2hif`.

Se cmake non trova hif-core: aggiungere `-DHIF_DIR=<percorso>/hif-core`.
Per verificare quale hif-core è stata trovata:

```sh
grep -E "^HIF_" build/CMakeCache.txt
# HIF_INCLUDE_DIR = <percorso>/hif-core/include
# HIF_LIBRARY     = <percorso>/hif-core/build/libhif.dylib
```

### 2.2 Test ✅

```sh
# Da dentro build/
ctest --output-on-failure
```

Risultato su Mac: su `main` **21/22**, fallisce `sv_logic_type` (vedi Problema 3), che non dipende dalle modifiche di questo branch. Su `develop` **24/24** (sezione 4).

### Problema 1 — Bison troppo vecchio

macOS include Bison **2.3** (2006), che non supporta l'opzione `-W` usata dal progetto:

```
/Library/Developer/CommandLineTools/usr/bin/bison: invalid option -- W
```

Soluzione: usare il Bison 3.x di Homebrew passando `-DBISON_EXECUTABLE=...` a cmake.

```sh
cmake                              # configura il progetto
-DBISON_EXECUTABLE=...             # indica quale programma bison usare
$(brew --prefix bison)/bin/bison   # → /opt/homebrew/opt/bison/bin/bison (Bison 3.x di Homebrew)
..                                 # il CMakeLists.txt sta nella cartella sopra
```

- Il `CMakeLists.txt` fa `find_package(BISON REQUIRED)`: senza indicazioni trova per primo quello di macOS.
- CMake memorizza la scelta nella cache (`CMakeCache.txt`): cambiare solo il `PATH` non basta, e dopo aver cancellato `build/` il `-D` va ripassato.
- Su Linux il Bison di sistema è già 3.x: non serve.
- Flex di sistema (2.6.4) va bene.

### Problema 2 — Standard C++ non impostato

Gli header di hif-core usano `std::is_integral_v` / `std::is_same_v` (C++17), ma il `CMakeLists.txt` di hif-frontend **non imposta nessuno standard** (verificato: `grep -n -i -E "CXX_STANDARD|std=" CMakeLists.txt cmake/*.cmake` non trova nulla). AppleClang usa di default uno standard più vecchio:

```
HifFactory.hpp:599: no template named 'is_integral_v' in namespace 'std'
```

Tutti gli errori successivi (`intval` non dichiarato / `no member named 'intval'`) sono conseguenza di questo.
Su Linux con GCC recente il default è già C++17, per questo il problema non emerge lì.

**Perché non viene ereditato da hif-core.** hif-core imposta lo standard sul proprio target:

```cmake
target_compile_features(${PROJECT_NAME} PUBLIC cxx_std_17)
```

`PUBLIC` lo propagherebbe a chi usa il target `hif`, ma hif-frontend si collega a hif-core tramite `${HIF_LIBRARY}` (il percorso del file `libhif.dylib`, trovato da `cmake/FindHIF.cmake`), non tramite il target CMake: il requisito non arriva.

**Soluzione** (stesso stile di hif-core), subito dopo la `)` che chiude ciascun `add_executable` nel `CMakeLists.txt`:

```cmake
# C++ standard (hif-core headers require C++17).
target_compile_features(verilog2hif PRIVATE cxx_std_17)
```

```cmake
# C++ standard (hif-core headers require C++17).
target_compile_features(vhdl2hif PRIVATE cxx_std_17)
```

- `PRIVATE`: sono eseguibili, nessun altro target si collega a loro.
- Non serve `CMAKE_CXX_STANDARD_REQUIRED`: `target_compile_features` è già un requisito obbligatorio.
- Alternativa provvisoria senza modificare il file: `cmake -DCMAKE_CXX_STANDARD=17 ..`

Diff atteso (`git diff`): solo le 4 righe aggiunte (2 commenti + 2 `target_compile_features`).

Commit (da fare):
```
Require C++17 for compilation

hif-core headers use C++17 features (std::is_integral_v, std::is_same_v),
but CMakeLists.txt did not set a C++ standard, so compilers defaulting to
an older standard (e.g. AppleClang) failed to build.
```

### Problema 3 — Test `sv_logic_type` fallisce su `main` (risolto su `develop`, vedi sezione 4)

```
sv_logic_type ... ***Failed
`logic signed` and `reg signed` did not produce the same HIF (hif-frontend#34).
```

Il test traduce lo stesso modulo scritto con `logic signed` e con `reg signed` e confronta i due HIF.

**Verifica che non dipende dalla modifica C++17** — due build affiancate con la stessa hif-core:

```sh
cd <percorso>/hif-frontend

# Build A: CMakeLists originale + C++17 da riga di comando
git stash                                   # mette da parte la modifica
rm -rf build-A && mkdir build-A && cd build-A
cmake -DBISON_EXECUTABLE=$(brew --prefix bison)/bin/bison -DCMAKE_CXX_STANDARD=17 ..
make -j$(sysctl -n hw.ncpu)
ctest -R sv_logic_type --output-on-failure  # lancia solo questo test
cd ..
git stash pop                               # rimette la modifica

# Build B: con la modifica al CMakeLists.txt
rm -rf build-B && mkdir build-B && cd build-B
cmake -DBISON_EXECUTABLE=$(brew --prefix bison)/bin/bison ..
make -j$(sysctl -n hw.ncpu)
ctest -R sv_logic_type --output-on-failure
```

Risultato: **fallisce anche la build A** → la modifica C++17 non c'entra.

Altre verifiche fatte:
- non è instabile: `ctest -R sv_logic_type --repeat until-fail:10` fallisce sempre;
- hif-core pulita: solo il commit `mode_t` sopra `v1.2.0`, nessuna modifica in sospeso (`git -C hif-core status --short`);
- hif-frontend su `v1.3.0`, nessun commit nuovo;
- hif-frontend usa la hif-core giusta (`HIF_LIBRARY` → `hif-core/build/libhif.dylib`).

**Causa del fallimento** — confronto dei due output:

```sh
diff build-A/tests/sv_logic_type_work/logic_signed_normalised.xml \
     build-A/tests/sv_logic_type_work/reg_signed_normalised.xml
```

I due file hanno **lo stesso contenuto**, ma due blocchi (`wide`/`y` con `CAST` a 4 bit, e `narrow`/`z`) compaiono **in ordine scambiato**. La traduzione è equivalente; il test confronta riga per riga e fallisce per l'ordine.

Ipotesi (da verificare): ordinamento non deterministico, es. elementi raccolti in un contenitore ordinato per indirizzo di memoria (`std::set`/`std::map` di puntatori), che dipende dall'allocatore e da piccole differenze nell'input. Spiegherebbe perché in una build precedente, con lo stesso codice, il test passava (22/22).

Nota: `libhif.dylib` è una **libreria dinamica**: gli eseguibili di hif-frontend la caricano a ogni esecuzione. Ricompilare hif-core cambia il comportamento di hif-frontend anche senza ricompilare hif-frontend.

Stato: segnalato, in attesa di indicazioni (collegato alla issue #34).

### Bug trovato — `detectClockSignal()` restituisce `nullptr` come `std::string`

`src/verilog2hif/FixDescription_2.cpp`:

```cpp
auto detectClockSignal(StateTable *process) -> std::string   // riga 118
...
    return nullptr;   // righe 140, 145, 158: undefined behavior
...
    return sigId->getName();
```

Stesso bug di hif-core (`analyzeProcesses.cpp:328-330`). Qui `nullptr` significa "clock non trovato": la correzione naturale è `return {};` (stringa vuota), ma prima va verificato che i chiamanti trattino la stringa vuota come "non trovato". Non modificato, in attesa di indicazioni.

### Warning noti (non bloccanti)

- Conflitti shift/reduce e reduce/reduce in `grammar/vhdl.yxx` e `grammar/verilog.yxx` (Bison): riguardano la grammatica, meglio non toccarli.
- `vhdl.lex:409: rule cannot be matched` (Flex): regola coperta da una precedente.
- `-Wsign-conversion` nel lexer generato da Flex (`build/vhdlLexer.cpp`): codice generato a ogni build, non va modificato.
- `-Wnonnull` in `src/verilog2hif/FixDescription_2.cpp` (righe 140, 145, 158): è il bug descritto sopra.

### Altre note sul CMakeLists.txt

- Riga 19: `set(CMAKE_INSTALL_PREFIX /usr/local)` forza il prefisso; si può cambiare solo con `cmake --install . --prefix ...`.
- Riga 7: `cmake_minimum_required(VERSION 3.1...3.18)`; con CMake 4.x funziona.

### 2.3 Prova manuale con `examples/` ✅

Da dentro `hif-frontend/build/` (gli eseguibili esistono solo dopo la build: se `./verilog2hif` "non esiste", controllare di essere in `hif-frontend/build` e che la build ci sia).

```sh
# Opzioni dei due parser
./verilog2hif --help
./vhdl2hif --help

# Verilog → HIF (scrive full_adder_v.hif.xml)
./verilog2hif -o full_adder_v ../examples/full_adder.v

# VHDL → HIF (scrive full_adder_vhdl.hif.xml)
./vhdl2hif -o full_adder_vhdl ../examples/full_adder.vhdl

# Tutti gli esempi Verilog in una volta
for f in ../examples/*.v; do ./verilog2hif -o "$(basename "$f" .v)_v" "$f"; done
```

Note sulle opzioni (da `--help`):
- `-o <nome>` → il file di uscita è `<nome>.hif.xml` (l'estensione viene aggiunta); senza `-o` l'uscita è `out.hif.xml`.
- `-P` solo parsing, `-p` stampa l'albero HIF senza manipolazioni, `-V` verbose, `-v` versione.
- solo verilog2hif: `-s` preserva la struttura, `-t` operatori ternari senza `X`/`Z`; solo vhdl2hif: `-i` (sperimentale) interi con ampiezza dal range.
- La build è `[DEBUG]` (default), quindi gli `assert` sono attivi.

Risultato su Mac — **6 esempi su 7 tradotti correttamente**:

| Esempio | Esito |
|---|---|
| `alu4bit.v` | ✅ (con `flattenDesign`: contiene sotto-moduli) |
| `full_adder.v` | ✅ |
| `full_adder.vhdl` | ✅ |
| `instruction_decoder.v` | ✅ |
| `parser_test.v` | ✅ |
| `popcount4.v` | ✅ |
| `mux.v` | ❌ crash (vedi sotto) |

Confronto `full_adder` Verilog vs VHDL: stessa struttura (`DESIGNUNIT full_adder`, porte IN a/b/cin e OUT sum/cout). Le differenze vengono dai linguaggi, non da errori: maiuscole dei nomi come nel sorgente, valore di default delle uscite `Z` (Verilog, filo non pilotato) vs `U` (VHDL, `std_logic` non inizializzato), librerie `hif_verilog_standard` vs `ieee_std_logic_1164`, nome della view `behav` vs `behavior`.

#### Problema 4 — `mux.v` manda in crash verilog2hif

```
-- ERROR: udp_port_list: IDENTIFIER K_COMMA list_of_identifiers is not supported.
    File: ../examples/mux.v At line 2, column 26
Assertion failed: (false), function yyerror, file verilog_support.cpp, line 219.
```

- `mux.v` è una **UDP** (`primitive mux (out, sel, a, b); ... table ... endtable endprimitive`): verilog2hif non supporta le UDP, e il messaggio `is not supported` è previsto dal codice.
- Il problema reale è il **crash** (`assert(false)` in `yyerror`) invece di un errore pulito. Non dipende da macOS. Da segnalare.
- Il `%` che zsh mostra a fine file indica solo che manca l'"a capo" finale.

### 2.4 clang-tidy ❌ (da chiedere al prof)

Il target non è nel README di hif-frontend ma esiste nel `CMakeLists.txt` (righe 294–326) con il nome `frontend_clang_tidy` / `frontend_clang_tidy_fix` (`${PROJECT_NAME}` = `frontend`). Viene creato solo se cmake trova clang-tidy (`export PATH=...llvm/bin` prima di `cmake`).

```sh
make help | grep -E "clang_tidy|documentation"     # verifica che i target esistano
make frontend_clang_tidy 2>&1 | tee clang-tidy-report.txt
```

Analizza tutti i file di `include/` e `src/` di hif-frontend (33 file); non i sorgenti di hif-core né il parser/lexer generati in `build/`.

Risultato su Mac: **l'analisi non è valida**.

```
No compilation database found in .../hif-frontend/build
Running without flags.
```

- clang-tidy legge i flag di compilazione da `compile_commands.json`, che il `CMakeLists.txt` di hif-frontend **non genera** (manca `CMAKE_EXPORT_COMPILE_COMMANDS`; hif-core invece lo genera).
- Senza flag non trova gli include: **36 errori `file not found`** (`hif/hif.hpp`, `verilog2hif/support.hpp`, …). Non sono errori del codice, che compila.
- Termina con `Found compiler error(s)` e `make: *** Error 2`. Il problema c'è anche su Linux.
- Possibile soluzione (non applicata, da chiedere): `set(CMAKE_EXPORT_COMPILE_COMMANDS ON)` nel `CMakeLists.txt`, oppure `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ..` da riga di comando.

### 2.5 Documentazione ✅

```sh
make frontend_documentation 2>&1 | tee doxygen-report.txt
find . -name index.html -path "*html*"
open <percorso_trovato>
```

Risultato su Mac: `[100%] Built target frontend_documentation`, 141 grafi generati, nessun errore. Warning non bloccanti:
- la gran parte `... is not documented` (struct del parser come `statement_t`, funzioni `parse_*` di `VerilogParser` / `VhdlParser`, ecc.);
- ~60 `no matching class member found`: nel `.cpp` i tipi sono scritti senza `hif::` (per `using namespace hif`), nell'header con `hif::` → limite di Doxygen, non errore del codice;
- alcuni `parameters ... are not documented`.

---

## 2b. hif-backend ✅

Branch delle modifiche: `fix/macos-build`, creato da `develop` (sezione 4) e **pubblicato**.

Genera Verilog/VHDL (e SystemC, opzionale) a partire da HIF: `hif2verilog`, `hif2vhdl`, `hif2sc`. Richiede hif-core compilato; non usa Flex/Bison.

### Build

```sh
cd <percorso>/hif-backend
git checkout -b fix/macos-build
mkdir -p build && cd build
cmake ..
make -j$(sysctl -n hw.ncpu)
```

- `hif2sc` viene compilato solo se cmake trova SystemC (`if(SystemCLanguage_FOUND)`); senza SystemC viene saltato in automatico e `hif2verilog`/`hif2vhdl` si compilano normalmente. Su questo Mac SystemC non è installato (eventualmente: `brew install systemc`).

### Problema — stesso errore C++17 di hif-frontend

Primo `make`: si ferma con

```
HifFactory.hpp:599: no template named 'is_integral_v' in namespace 'std'
```

seguito dagli errori a cascata su `intval`. Stessa causa di hif-frontend: il `CMakeLists.txt` non imposta lo standard C++ e hif-backend si collega a hif-core tramite `${HIF_LIBRARY}` (`FindHIF.cmake`), quindi non eredita il `PUBLIC cxx_std_17` di hif-core.

Verifica rapida senza modificare il repo:

```sh
cmake -DCMAKE_CXX_STANDARD=17 ..
make -j$(sysctl -n hw.ncpu)          # → [100%] Built target hif2verilog / hif2vhdl
```

**Correzione** (stesso stile di hif-frontend e hif-core): nel `CMakeLists.txt`, subito dopo la riga `target_link_libraries(...)` di **ciascuno dei tre eseguibili** (`hif2sc`, `hif2verilog`, `hif2vhdl`):

```cmake
# C++ standard (hif-core headers require C++17).
target_compile_features(<target> PRIVATE cxx_std_17)
```

- Per `hif2sc` la riga resta **dentro** il blocco `if(SystemCLanguage_FOUND)`: fuori, su un sistema senza SystemC, cmake si fermerebbe perché il target non esiste.
- Va aggiunta anche a `hif2sc` pur non essendo compilato qui: su un sistema con SystemC avrebbe lo stesso problema.
- Lo stile del file è a blocchi commentati (`# Include directories.`, `# Link libraries.`) senza righe vuote.
- Diff atteso: 6 righe aggiunte (3 commenti + 3 `target_compile_features`). Attenzione a non duplicare la riga `# Compilation options.` che segue.

Verifica: build da zero **senza** `-DCMAKE_CXX_STANDARD=17` → compila. ✅

### Test ✅

```sh
ctest --output-on-failure
```

Risultato su Mac: **18/18 passati**, compreso `unresolved_parameter`, che usa la build di `../hif-frontend/build` per generare il proprio HIF (giro completo frontend → backend), e `verilog_to_vhdl` / `system_function_round_trip`.

### Prova manuale (giro completo Verilog → HIF → Verilog/VHDL) ✅

Uscita: i due programmi scrivono in una **cartella** (`-D <cartella>`, default `hif2verilog_out` / `hif2vhdl_out`), non in un file. Ingresso: il file HIF prodotto da hif-frontend.

```sh
# Da dentro hif-backend/build

# HIF del full adder → di nuovo Verilog (crea roundtrip_verilog/full_adder.v)
./hif2verilog -D roundtrip_verilog ../../hif-frontend/build/full_adder_v.hif.xml

# Stesso HIF → VHDL (crea roundtrip_vhdl/src/full_adder.vhd, dentro src/)
./hif2vhdl -D roundtrip_vhdl ../../hif-frontend/build/full_adder_v.hif.xml

ls -R roundtrip_verilog roundtrip_vhdl
```

Risultato: entrambi terminano con `Done`, nessun errore o warning. Confronto con `examples/full_adder.v`:

| | Originale | Verilog rigenerato | VHDL generato |
|---|---|---|---|
| Porte | A, B, Cin in; Sum, Cout out | uguali | uguali, tipo `std_logic` |
| Stile | `assign` + `wire` | `always @(A, B, Cin)` + `reg` | due `PROCESS(A, B, Cin)` |
| Sum | `A ^ B ^ Cin` | `(A ^ B) ^ Cin` | `(A xor B) xor Cin` |
| Cout | `(A&B) \| (B&Cin) \| (A&Cin)` | stessa, con parentesi | stessa, con `and`/`or` |

→ **Logica equivalente**: il full adder resta un full adder. Cambia solo lo stile.

Osservazioni (non bloccanti, eventualmente da segnalare):
- Il Verilog rigenerato usa assegnamenti non bloccanti (`<=`) in blocchi combinatori: funziona in simulazione e sintesi, ma per la logica combinatoria la convenzione è `=` (o `assign`).
- L'intestazione dei file generati dice `HIF version 1.0.0`, mentre i repo sono alla v1.2.0.

### Documentazione ✅

```sh
# Da dentro hif-backend/build
make backend_documentation      # → [100%]
open html/index.html
```

### clang-tidy ❌ (stesso problema di hif-frontend, da chiedere al prof)

```sh
# Da dentro hif-backend/build
make help | grep -i tidy                               # elenca i target clang-tidy
make backend_clang_tidy 2>&1 | tee tidy_backend.txt
```

Risultato: si ferma con `make: *** [backend_clang_tidy] Error 2`, come in hif-frontend.

```
No compilation database found in .../hif-backend/build or any parent directory
Running without flags.
```

- Senza `compile_commands.json` clang-tidy non conosce i percorsi di include (`-I`), quindi non trova gli header.
- 94 file analizzati, **85 errori, tutti `file not found`**: `hif/hif.hpp` (29), `hif2scSupport/hif2scSupport/config.hpp` (19), `systemc` (7, SystemC non è installato), più gli header interni del backend.
- Nessun errore di codice vero. ~990 warning di stile (`readability-convert-member-functions-to-static`, `modernize-use-trailing-return-type`, ...) e ~130 `bugprone-*`, in gran parte `bugprone-signed-bitwise` (27). Non sono affidabili, perché l'analisi gira senza flag.
- Possibile soluzione, non applicata ("non forziamo niente"): `set(CMAKE_EXPORT_COMPILE_COMMANDS ON)` nel `CMakeLists.txt`, oppure `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ..`. Stessa domanda già pronta per il prof sul frontend.

### Note

- Il README di hif-backend mostra un badge CI (`.github/workflows/ci.yml`): il repo ha test automatici su Linux su GitHub, che verificherebbero la modifica alla PR.

Commit (pubblicato; PR verso `develop` dopo l'ok del prof):
```
Require C++17 for compilation
```

---

## 2c. hif-muffin ✅

Fault injection automatica (stuck-at-0/1) su design RTL. Lavora a metà della catena:

```
Verilog → hif-frontend → HIF → muffin → HIF strumentato → hif-backend → Verilog strumentato
```

Branch: `fix/macos-build`, creato **da `develop`** (`c969afc`). Commit `ec96b31` "Require C++17 for compilation", **pubblicato**.

### Prerequisito: Icarus Verilog

Tre test simulano i circuiti con `iverilog`. Se manca, quei test vengono **saltati senza errore**.

```sh
brew install icarus-verilog
iverilog -V 2>&1 | head -1          # → Icarus Verilog version 13.0 (stable)
```

### Build

```sh
cd <percorso>/hif-muffin
git checkout develop && git pull
git checkout -b fix/macos-build     # solo se serve la correzione (sì, vedi sotto)
mkdir -p build && cd build
cmake ..                            # trova HIF e scarica da solo la libreria json (FetchContent)
make -j$(sysctl -n hw.ncpu)
```

### Problema — stesso errore C++17 di frontend e backend

`make` si ferma con `HifFactory.hpp:599: no template named 'is_integral_v'`, seguito dagli errori su `intval`. L'output è mescolato perché 7 file compilano in parallelo. Il `CMakeLists.txt` non imposta lo standard C++: `grep -n "cxx_std\|CXX_STANDARD" CMakeLists.txt` non stampa nulla.

**Correzione**: un solo eseguibile, `muffin`. Dopo `target_link_libraries(muffin PRIVATE ${HIF_LIBRARY} json::json)` (riga 94):

```cmake
# C++ standard (hif-core headers require C++17).
target_compile_features(muffin PRIVATE cxx_std_17)
```

`git diff`: 2 righe aggiunte. Build da zero (`rm -rf build`) senza `-DCMAKE_CXX_STANDARD=17` → compila. ✅

### Test ✅

```sh
ctest --output-on-failure
```

**12/12 passati**, nessuno saltato. Comprende i tre test simulati con `iverilog` (`param_reg_behavioral`, `hierarchical_behavioral`, `mutport_sensitivity`) e il giro completo `and2_round_trip` (`verilog2hif` → `muffin` → `hif2verilog`, presi da `../hif-frontend/build` e `../hif-backend/build`).

### Prova manuale: tutorial `examples/and2` ✅

```sh
cd <percorso>/HIF/hif-muffin/examples/and2

# Mette i tool nel PATH solo per questa finestra del terminale
HIF=$(cd ../../.. && pwd)
export PATH=$HIF/hif-frontend/build:$HIF/hif-backend/build:$HIF/hif-muffin/build:$PATH
verilog2hif --version; hif2verilog --version; muffin --version   # → version 1.0.0 (+ banner)
iverilog -V 2>&1 | head -1

mkdir -p work
verilog2hif -o work/and2 and2.v                                        # 1. Verilog → HIF
muffin work/and2.hif.xml --list-faults work/faults.json                 # 2. elenco guasti
cat work/faults.json
muffin work/and2.hif.xml --instrument -o work/and2_instrumented.hif.xml # 3. strumentazione
( cd work && hif2verilog and2_instrumented.hif.xml -D generated )      # 4. HIF → Verilog
cat work/generated/and2.v                                              # 5. risultato
iverilog -o work/sim work/generated/and2.v tb.v                        # 6. simulazione
vvp work/sim

./run.sh                                                               # tutto in un colpo
```

Risultato identico al README del tutorial:
- 1 locazione e 2 guasti (id 1 = stuck-at-0, id 2 = stuck-at-1 su `y`, `and2.v` riga 2);
- `Wired activation port through 1 view(s) and 0 instance(s)`;
- nel Verilog generato `input wire [31:0] muffinMutPort` e `always @( a, b, muffinMutPort )`;
- simulazione `RESULT: PASS`, e `run.sh` finisce con `SUCCESS`.

Note (non bloccanti, eventualmente da segnalare):
- il Verilog generato scrive `(1'b0)`/`(1'b1)`, mentre il README del tutorial mostra `(0)`/`(1)`: il README andrebbe aggiornato;
- `faults.json` non termina con un "a capo", quindi il messaggio successivo nel terminale finisce sulla stessa riga della `}`.
- La sezione su `LD_LIBRARY_PATH` / `libhif.so` vale solo per Linux: sul Mac (`libhif.dylib`) non serve.

### Documentazione ✅

```sh
# Da dentro hif-muffin/build
make muffin_documentation
open html/index.html
```

### clang-tidy ❌ (stesso problema degli altri, da chiedere al prof)

```sh
make help | grep -i "tidy\|doc"     # → muffin_clang_tidy, muffin_clang_tidy_fix, muffin_documentation
make muffin_clang_tidy 2>&1 | tee tidy_muffin.txt
```

`muffin_clang_tidy_fix` non è stato lanciato, perché modifica il codice in automatico.

Risultato: `make: *** [muffin_clang_tidy] Error 2`, con `No compilation database found ... Running without flags.`
- 14 file, **13 errori, tutti `file not found`**: `hif/hif.hpp` (7) e gli header di muffin stesso (`muffin/...hpp`, 6), perché senza flag non conosce neanche `include/`.
- Warning solo di stile (`modernize-use-trailing-return-type`, `portability-avoid-pragma-once`, `modernize-use-equals-delete`, `performance-enum-size`). Nessun `bugprone` o `clang-analyzer`.
- Stessa possibile soluzione: `CMAKE_EXPORT_COMPILE_COMMANDS ON`.

---

## 2d. hif-regression ✅

Test d'integrazione di tutta la toolchain: un corpus di 116 design HDL più benchmark esterni. Sono **script Python**, non c'è niente da compilare. Anche qui il README dice "Linux only".

### Branch

hif-regression **non ha un branch `develop`**: dopo `git fetch origin`, `git branch -r` mostra solo `origin/main` e `origin/fix/retire-expected-failures` (di un collega). È stato usato `main` **in sola lettura**, senza branch e senza commit. I tool testati sono comunque tutti su `develop` (i tuoi binari, con `--manifest-label develop`).

### Prerequisito

```sh
python3 -m pip install --user pyyaml      # Python 3.9.6 di sistema: funziona
python3 -c "import yaml; print('pyyaml ok')"
```

L'avviso "pip version 21.2.4" si può ignorare: è il pip dei Command Line Tools e non va aggiornato.

### Corpus curato, con i binari già compilati ✅

`build_toolchain.py` **non è stato usato**: riclona tutto da GitHub e ricompila, quindi senza le correzioni macOS e senza il Bison di Homebrew. È stata usata la modalità "Run one design against binaries you already have" di `docs/running.md`, con i build nel `PATH`:

```sh
cd <percorso>/hif-regression
HIF=$(cd .. && pwd)
PATH="$HIF/hif-frontend/build:$HIF/hif-backend/build:$HIF/hif-muffin/build:$PATH" \
  python3 scripts/run_regression.py --manifest-label develop --work-dir work 2>&1 | tee regression.txt
python3 scripts/report.py
```

Banner: `toolchain: PATH (.../HIF/hif-frontend/build/verilog2hif)`, quindi sono stati usati i tuoi binari.

| Esito | Design | Significato |
|---|---|---|
| PASS | 103 | ok |
| XFAIL | 8 | falliscono come previsto: bug noti (`hif-backend#81, #87, #88, #89, #90, #91`) |
| XPASS | 5 | dichiarati "devono fallire" ma passano: `for_loop_integer` (#80), `named_block_disable` (#85), `if_generate` (#86), `v2vhdl_shift_amount` (#94), `v2vhdl_parameter_generic` (#93) |
| Fail / Crash / Timeout | 0 | |

- **XPASS**: quei bug risultano corretti su `develop`, quindi la chiave `expected_failure` nei loro `design.json` andrebbe tolta. Probabilmente lo fa già il branch del collega `fix/retire-expected-failures` (non toccato).
- **Test di comportamento**: 126 passati, 7 falliti. I 7 sono gli stessi design XFAIL.
- **`report.py`**: nella riga TOTAL la colonna `Total` dice 103 invece di 116 (sembra usare i Pass). Le anomalie XPASS mostrano `at None`. Sono solo difetti estetici dello script, da segnalare.
- **`--work-dir work`** crea `work/` dentro il repo, che non è ignorata da git: VS Code mostra ~850 modifiche in hif-regression. **Non va fatto il commit.** Meglio usare una cartella fuori dal repo (`--work-dir ../regression-work`), come nella guida.

### Benchmark esterni ✅ (1 crash da capire → è un assert in Debug)

```sh
PATH="$HIF/hif-frontend/build:$PATH" python3 scripts/run_external_regression.py 2>&1 | tee external.txt
```

Scarica `logikbench` (ZeroASIC) e `epfl` (lsils/benchmarks), fissati a un commit preciso, e prova solo il frontend.

| Suite | Totale | Pass | Timeout | Crash |
|---|---|---|---|---|
| epfl/arithmetic | 10 | 1 | 9 | 0 |
| epfl/random_control | 10 | 7 | 3 | 0 |
| logikbench/basic | 24 | 23 | 0 | 1 |
| logikbench/iscas85 | 11 | 9 | 2 | 0 |
| **Totale** | **55** | **40** | **14** | **1** |

- I 14 **TIMEOUT** (60 s) sono già nella baseline (`match`): sono design enormi.
- **Unica regressione**: `logikbench/basic/mux/rtl/mux.v`, `expected PASS, got CRASH`.

Indagine:

```sh
../hif-frontend/build/verilog2hif -o /tmp/lk_mux \
  external/.cache/logikbench/logikbench/benchmarks/basic/mux/rtl/mux.v 2>&1 | tail -20
sed -n 2430,2450p ../hif-core/src/manipulation/simplifyExpression.cpp
```

```
WARNING: Unable to set range direction, assuming DOWNTO   (FixDescription_1.cpp:459, mux.v riga 10: [$clog2(N)-1:0])
ASSERT: Unable to simplify expression.                     (simplifyExpression.cpp:2447)
Assertion failed: (false), function _message, file Log.cpp, line 1320.
zsh: abort
```

- Il design è un mux parametrico con selezione di parte a indice variabile: `data[sel*DW +: DW]`, con `sel` largo `$clog2(N)`.
- In `simplifyExpression.cpp` il controllo `messageAssert(cannotBeSimplified, "Unable to simplify expression.", ...)` sta **dentro `#ifndef NDEBUG`**: esiste **solo nelle build Debug**.
- I nostri build sono **Debug** (default di CMake: `Setting build type to 'Debug'`), mentre la CI della regressione compila in **Release** (`build_toolchain.py --build-type Release`, default). In Release il controllo non c'è e il file passa, da cui la baseline "PASS".
- → **Non è un problema del Mac.** Qualsiasi build Debug, anche su Linux, darebbe questo crash. Da segnalare comunque: il controllo di debug indica un'espressione che il semplificatore non riesce a gestire.
- Per confrontare i risultati con la CI, la regressione va lanciata con build **Release** (`cmake -DCMAKE_BUILD_TYPE=Release ..`). Con build Debug ci si devono aspettare differenze di questo tipo, e anche più timeout.

---

## 3. Branch e Git

### Nomi dei branch

Stesso nome in tutti i repo, `fix/macos-build`. Ogni repo ha i suoi branch, quindi i nomi non si confondono: il branch si riconosce dal repo, dal messaggio del commit e dalla PR. I branch di core e frontend erano stati creati con un refuso (`fix/macos-buildation`) e sono stati rinominati ✅:

| Repo | Branch | Su GitHub |
|---|---|---|
| hif-core | `fix/macos-build` ✅ (vecchio nome cancellato anche dal remoto) | ✅ pubblicato |
| hif-frontend | `fix/macos-build` ✅ | ✅ pubblicato |
| hif-backend | `fix/macos-build` | ✅ pubblicato |
| hif-muffin | `fix/macos-build` | ✅ pubblicato |

Frontend, backend e muffin sono stati pubblicati con **Publish Branch** di VS Code, che equivale a `git push -u origin fix/macos-build`. Pubblicare un branch non modifica `develop` e non apre nessuna PR.

Comandi usati.

Rinomina in hif-frontend (branch solo locale):

```sh
git -C hif-frontend branch -m fix/macos-build
```

Rinomina in hif-core (branch già pushato):

```sh
git -C hif-core branch -m fix/macos-build                  # rinomina in locale
git -C hif-core push -u origin fix/macos-build             # pusha il nome nuovo
git -C hif-core push origin --delete fix/macos-buildation  # cancella il vecchio dal remoto (solo se nessuna PR è aperta da lì)
```

### Commit, push e PR

```sh
git status                       # controlla cosa è cambiato
git diff                         # controlla le righe cambiate
git add <file>                   # aggiungi solo i file voluti (non "git add .")
git commit -m "Titolo breve" -m "Spiegazione del perché"
git push -u origin <branch>      # carica il branch su GitHub
```

Poi aprire la **Pull Request** dal link stampato da `git push`: è la richiesta di unire il branch a `develop` (su GitHub cambiare la "base" da `main` a `develop`), che viene revisionata da chi gestisce il repo prima del merge. Una PR per correzione, così ognuna si può accettare o rifiutare separatamente.

Le PR sono in attesa dell'ok del professore.

---

## 4. Passaggio dei branch su `develop` ✅

Indicazione ricevuta: i branch vanno creati **partendo da `develop`, non da `main`**. I tre branch `fix/macos-build` erano stati creati da `main`, quindi sono stati spostati con un `rebase`. I branch dei colleghi non sono stati toccati.

Controllo iniziale, dalla cartella `HIF`: ogni branch conteneva solo il proprio commit (`git log origin/develop..fix/macos-build`). `develop` era avanti rispetto a `main` di 11 commit (core), 7 (frontend), 8 (backend) e 3 (muffin).

> Nota zsh: incollando più righe, i commenti `#` danno `command not found: #`. È innocuo, i comandi vengono eseguiti lo stesso.

```sh
# Per ogni repo (core, frontend, backend)
git status                     # deve essere "working tree clean"
git checkout fix/macos-build
git rebase origin/develop      # riattacca il commit in cima a develop
git log --oneline -3           # commit in cima, sotto l'ultimo merge di develop

# Solo hif-core (branch già pubblicato): sostituisce il branch remoto
git push --force-with-lease

# hif-muffin: niente branch per ora, solo passaggio a develop
git checkout develop && git pull
```

| Repo | Commit | Base (`develop`) | GitHub |
|---|---|---|---|
| hif-core | `cb68fbd` (prima `8f29e4e`) | `79b74b3` | ✅ aggiornato con force push |
| hif-frontend | `14942b4` | `0cff1dc` | ✅ pubblicato |
| hif-backend | `c18612f` | `2eafb29` | ✅ pubblicato |
| hif-muffin | `ec96b31` (branch creato direttamente da `develop`) | `c969afc` | ✅ pubblicato |

Nessun conflitto. Se il nuovo branch dovrà essere creato (per esempio per muffin), va fatto da `develop`: `git checkout develop && git checkout -b fix/macos-build`.

### Ricompilazione e test su `develop`

Build da zero (`rm -rf build`) nell'ordine core → frontend → backend.

**hif-core** ✅: build ok, **11/11 test**. Su `develop` ci sono **3 nuovi warning `-Wnonnull`** oltre a `analyzeProcesses.cpp:328-330`:
- `src/manipulation/fixTemplateParameters.cpp:184`, con `std::string nnn = nullptr;`
- `src/manipulation/mergeTrees.cpp:480`, con `std::string toBeSet = nullptr;`
- `src/semantics/SystemCSemantics_methods.cpp:1515`, che passa `nullptr` a `factory.library(...)`

→ con `WARNINGS_AS_ERRORS=ON` gli errori diventerebbero 6.

**hif-frontend** ✅: build ok con la correzione C++17, **24/24 test** (2 nuovi: `for_header_writeback`, `for_header_writeback_disable`). **`sv_logic_type` passa**: il problema era già risolto in `develop` e non dipendeva dal branch. Restano i 3 warning di `detectClockSignal()`.

**hif-backend**: build ok con la correzione C++17, **46/47 test**. Fallisce `user_task`:

```
Expected exactly one declaration of task `doit`, found 2 (hif-backend#38).
```

Il Verilog generato è corretto (`task doit;` compare una volta sola). **Il problema è nel test** `tests/user_task_test.cmake`:

```cmake
string(REGEX MATCHALL "task doit;" doit_declarations "${verilog_content}")
list(LENGTH doit_declarations doit_count)
```

- In CMake le liste sono stringhe separate da `;`. La corrispondenza `task doit;` finisce con `;`, quindi `list(LENGTH)` la legge come 2 elementi: `task doit` e `""`.
- **CMake 3.x** (CI Linux): lo script gira con la policy `CMP0007` non impostata, gli elementi vuoti vengono ignorati e il conteggio fa 1, con solo un warning. Verificato con CMake 3.28.3: `List has value = [task doit;]` → 1.
- **CMake 4.x** (Mac: 4.5.1 da Homebrew): il comportamento vecchio è stato rimosso e il conteggio fa 2, quindi il test fallisce.
- Possibile correzione, **non applicata**: cercare `"task doit"` senza `;`, così il conteggio fa 1 con ogni versione. Da segnalare al prof.

---

## 5. Test da zero seguendo README_MACOS.md ✅

Obiettivo: verificare che la guida funzioni per una persona nuova e raccogliere la lista pulita di errori e warning. Fatto in una cartella separata, **`~/Desktop/HIF-test`**, senza toccare la cartella di lavoro.

Prima del test i branch `fix/macos-build` di frontend, backend e muffin sono stati **pubblicati** (Publish Branch in VS Code), così la sezione "Correzioni per macOS" della guida si segue alla lettera. Nessuna PR aperta.

Saltati, perché già installati: i `brew install` dei prerequisiti. Saltati perché facoltativi e già analizzati: i benchmark esterni.

### Risultati

| Repo | Build | Test | Uso | Facoltativi |
|---|---|---|---|---|
| hif-core | ✅ | ✅ 11/11 | — | ✅ install, ✅ docs, clang-tidy `Error 2` noto (3 header) |
| hif-frontend | ✅ | ✅ 24/24 | ✅ `--help`, full adder V e VHDL | ✅ docs |
| hif-backend | ✅ nessun warning | 46/47 (`user_task`, CMake 4.x) | ✅ round-trip identico | ✅ docs |
| hif-muffin | ✅ nessun warning | ✅ 12/12 | ✅ `run.sh` → `SUCCESS` | ✅ docs |
| hif-regression | — | corpus 103 PASS, 8 XFAIL, 5 XPASS, 0 crash. Comportamento 126/133 | — | — |

**Tutti i risultati coincidono con la cartella di lavoro**, quindi la configurazione è riproducibile.

Controlli fatti durante il test:
- i 4 `checkout fix/macos-build` dicono `set up to track 'origin/fix/macos-build'`: i branch pubblicati vengono trovati;
- `which verilog2hif muffin hif2verilog` puntano a `HIF-test` e non alla cartella di lavoro;
- dopo la regressione con `--work-dir ../regression-work`, `git status --short` in hif-regression non stampa nulla: il repo resta pulito.

### Problemi della guida trovati e corretti

| Problema | Sintomo | Correzione in README_MACOS.md |
|---|---|---|
| `clang-tidy` non nel PATH (prerequisito saltato) | `make: *** No rule to make target 'hif_clang_tidy'` | nota sotto `make hif_clang_tidy`: rifare i Prerequisiti e rilanciare `cmake ..` (CMake crea il target solo se trova clang-tidy) |
| `--work-dir work` dentro hif-regression | ~850 file nuovi in VS Code | `--work-dir ../regression-work` |
| `~` dentro le virgolette del `PATH="..."` | i programmi non vengono trovati | `<percorso>` va scritto per intero (`$HOME/Desktop/HIF`) |
| build Debug di default | `mux.v` dei benchmark esterni va in CRASH (assert solo Debug) | nota: per confrontare con la CI compilare in Release |
| mancavano download, muffin, regressione, `icarus-verilog`, `pyyaml` | — | aggiunte le sezioni (prima del test) |

### Lista completa dei warning di compilazione (build Debug, AppleClang 21)

| Repo | Warning | Dove | Quanti |
|---|---|---|---|
| hif-core | `-Wnonnull`: `std::string = nullptr` | `analyzeProcesses.cpp:328-330`, `fixTemplateParameters.cpp:184`, `mergeTrees.cpp:480` | 5 |
| hif-core | `-Wnonnull`: `nullptr` a `factory.library(...)` | `SystemCSemantics_methods.cpp:1515` | 1 |
| hif-core | `sprintf` deprecato (macOS) | `FileStructure.cpp:60-88`, `NodeVisitor.cpp:585-593` | 11 |
| hif-frontend | `-Wnonnull`: `return nullptr` per `std::string` | `FixDescription_2.cpp:140,145,158` (`detectClockSignal`) | 3 |
| hif-frontend | conflitti Bison | `vhdl.yxx` 10 S/R + 86 R/R; `verilog.yxx` 20 S/R + 2 R/R | — |
| hif-frontend | Flex: `rule cannot be matched` | `grammar/vhdl.lex:409` | 1 |
| hif-frontend | `-Wsign-conversion` nel lexer generato da Flex | `build/vhdlLexer.cpp:1722,1890,1913,2113` | 4 |
| hif-backend | — | — | 0 |
| hif-muffin | — | — | 0 |

Altre piccolezze notate:
- `verilog2hif` stampa il percorso **relativo** del file scritto, `vhdl2hif` quello **assoluto**.

---

---

## Riepilogo modifiche al codice

| Repo | Branch | File | Modifica | Motivo | Stato |
|---|---|---|---|---|---|
| hif-core | `fix/macos-build` (su `develop`) | `src/application_utils/portability.cpp:51` | `__mode_t` → `mode_t` | tipo solo glibc | ✅ committato e pushato |
| hif-frontend | `fix/macos-build` (su `develop`) | `CMakeLists.txt` | `target_compile_features(... PRIVATE cxx_std_17)` sui due eseguibili | header hif-core richiedono C++17 | ✅ pubblicato, PR dopo l'ok |
| hif-core | (da creare) | `analyzeProcesses.cpp:328-330`, `fixTemplateParameters.cpp:184`, `mergeTrees.cpp:480` (+ `SystemCSemantics_methods.cpp:1515`) | `= nullptr` → stringa vuota | UB, blocca `WARNINGS_AS_ERRORS` | ⏳ in attesa di ok |
| hif-frontend | (da creare) | `src/verilog2hif/FixDescription_2.cpp:140,145,158` | `return nullptr` → `return {}` | UB in `detectClockSignal()` | ⏳ in attesa di ok |
| hif-frontend | — | test `sv_logic_type` | — | fallisce su `main`, passa su `develop` | ✅ risolto in `develop` |
| hif-backend | — | `tests/user_task_test.cmake:136` | (proposta) regex `"task doit"` senza `;` | con CMake 4.x il conteggio fa 2 | ⏳ da segnalare |
| hif-backend | `fix/macos-build` (su `develop`) | `CMakeLists.txt` | `target_compile_features(... PRIVATE cxx_std_17)` su `hif2sc`, `hif2verilog`, `hif2vhdl` | header hif-core richiedono C++17 | ✅ pubblicato, PR dopo l'ok |
| hif-muffin | `fix/macos-build` (da `develop`) | `CMakeLists.txt` | `target_compile_features(muffin PRIVATE cxx_std_17)` | header hif-core richiedono C++17 | ✅ pubblicato, PR dopo l'ok |
| hif-frontend | — | `examples/mux.v` | — | UDP non supportata → crash con `assert` invece di errore pulito | ⏳ segnalato |
| hif-frontend, hif-backend, hif-muffin | — | `CMakeLists.txt` | (proposta) `CMAKE_EXPORT_COMPILE_COMMANDS ON` | `*_clang_tidy` non trovano `compile_commands.json` | ⏳ da chiedere al prof |

## Stato complessivo

| Repo | Build | Test | Uso | clang-tidy | Documentazione |
|---|---|---|---|---|---|
| hif-core | ✅ | ✅ 11/11 (`develop`) | — | ✅ (report, Error 2 per 3 header) | ✅ |
| hif-frontend | ✅ | ✅ 24/24 (`develop`) | ✅ 6/7 esempi (`mux.v`) | ❌ manca compile database | ✅ |
| hif-backend | ✅ (con correzione C++17) | 46/47 (`develop`, `user_task` per CMake 4.x) | ✅ giro completo full adder | ❌ manca compile database | ✅ |
| hif-muffin | ✅ (con correzione C++17) | ✅ 12/12 (`develop`) | ✅ tutorial `and2` + `run.sh` | ❌ manca compile database | ✅ |
| hif-regression | — (script Python, `main`) | ✅ corpus 103 PASS + 8 XFAIL + 5 XPASS, 0 crash | ✅ esterni 40/55, 14 timeout attesi, 1 crash = assert Debug | — | — |

Tutto è stato rifatto su `develop` nel test da zero (sezione 5), con risultati identici.

## Nota sull'ambiente

L'ambiente richiesto è **solo macOS**: Docker, VM e macchine Linux non sono stati usati. Tutti i problemi trovati sono stati risolti o documentati direttamente su Mac.
