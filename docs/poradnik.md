# Poradnik do kodu zestawu 5

Poradnik omawia tylko kod napisany w zestawie 5. Pomija to, co było już
w poprzednich zestawach: `init()` i `shortest_path()`, losowanie wag
(`random_weights`), format „n, potem linie u v waga” (`parser.py`, `serial.py`),
układ wierzchołków na okręgu oraz podstawy CLI (argparse, `COMMANDS`, `main`,
kody wyjścia).

Numery linii dotyczą plików w `src/graph_cli/`.

Spis treści:

0. [Jak przechowujemy sieć przepływową](#0-jak-przechowujemy-sieć-przepływową-networkpy)
1. [Zadanie 1 — losowa sieć przepływowa](#1-zadanie-1--losowa-sieć-przepływowa-generatorspy)
2. [Sieć z pliku](#2-sieć-z-pliku-networkpy)
3. [Zadanie 2 — przeszukiwanie wszerz](#3-zadanie-2--przeszukiwanie-wszerz-shortest_pathspy)
4. [Zadanie 2 — algorytm Forda-Fulkersona](#4-zadanie-2--algorytm-forda-fulkersona-ford_fulkersonpy)
5. [Co nowego w CLI i rysunkach](#5-co-nowego-w-cli-i-rysunkach)
6. [Pytania, które mogą paść na zajęciach](#6-pytania-które-mogą-paść-na-zajęciach)

---

## 0. Jak przechowujemy sieć przepływową (`network.py`)

Sieć to digraf `networkx.DiGraph` (jak w zestawie 4) oraz dwa słowniki,
w których kluczem jest łuk, czyli para (u, v):

| Pseudokod (alg_5.pdf) | Python                          |
| --------------------- | ------------------------------- |
| c(u, v)               | `capacity[(u, v)]`              |
| f(u, v)               | `flow[(u, v)]`                  |
| c_f(u, v)             | `cf[(u, v)]`                    |
| G_f                   | `residual` (osobny `DiGraph`)   |
| „(u, v) należy do G”  | `graph.has_edge(u, v)`          |

Kierunek ma znaczenie: `capacity[(2, 5)]` i `capacity[(5, 2)]` to co innego.

### `FlowNetwork` (linie 16–30)

```python
@dataclass
class FlowNetwork:
    graph: DiGraph
    capacity: Weights
    layers: list[list[int]]

    @property
    def source(self) -> int:
        return self.layers[0][0]
```

- `@dataclass` sam tworzy `__init__`, więc piszemy
  `FlowNetwork(graph, capacity, layers)`. Trzymamy razem trzy rzeczy, które
  opisują jedną sieć.
- `layers` to lista warstw, np. `[[1], [2, 3], [4, 5], [6, 7, 8], [9]]`.
- `@property` sprawia, że piszemy `network.source` bez nawiasów. Źródło to jedyny
  wierzchołek pierwszej warstwy, ujście (`sink`) to jedyny wierzchołek ostatniej
  (`layers[-1][0]`).
- Wierzchołki mają numery 1..n, źródło s = 1, ujście t = n. Na wydruku
  i rysunku `vertex_names()` (linie 84–89) zamienia je na „s” i „t”.

---

## 1. Zadanie 1 — losowa sieć przepływowa (`generators.py`)

### `random_flow_network` (linie 29–47): cała procedura z treści zadania

```python
layers = random_layers(layers_count, rng)
graph = DiGraph()
for layer in layers:
    graph.add_nodes_from(layer)

for i in range(len(layers) - 1):  # i = 0, ..., N
    connect_layers(graph, layers[i], layers[i + 1], rng)

s, t = layers[0][0], layers[-1][0]
add_random_arcs(graph, 2 * layers_count, s, t, rng)

capacity = random_weights(graph, *CAPACITY_RANGE, rng)
```

| Treść zadania                                  | Kod                                     |
| ---------------------------------------------- | --------------------------------------- |
| N warstw, w każdej od 2 do N wierzchołków      | `random_layers(layers_count, rng)`      |
| łuki z warstwy i do i + 1 dla i = 0, …, N      | pętla z `connect_layers(...)`           |
| dodać losowo 2N łuków                          | `add_random_arcs(graph, 2 * ..., ...)`  |
| przepustowości z [1, 10]                       | `random_weights(graph, 1, 10, rng)`     |

- `len(layers)` to N + 2 (warstwy pośrednie plus s i t), więc
  `range(len(layers) - 1)` daje i = 0, …, N, dokładnie jak w treści.
- `*CAPACITY_RANGE` rozpakowuje krotkę `(1, 10)` na dwa argumenty.
- Na końcu `check_flow_network()` kontroluje, czy sieć spełnia warunki (rozdział 2).

### `random_layers` (linie 50–62)

```python
layers = [[1]]
next_vertex = 2
for _ in range(layers_count):
    size = rng.randint(2, layers_count)
    layers.append(list(range(next_vertex, next_vertex + size)))
    next_vertex += size
layers.append([next_vertex])
```

- `rng.randint(2, N)` losuje z przedziału domkniętego. Dla N = 2 wychodzą
  zawsze 2 wierzchołki.
- `next_vertex` to pierwszy wolny numer. Numerujemy kolejno warstwami, więc
  ostatni numer dostaje ujście.

### `connect_layers` (linie 65–76): najważniejszy fragment zadania 1

Warunek: z każdego wierzchołka warstwy i **wychodzi** łuk i do każdego
wierzchołka warstwy i + 1 **wchodzi** łuk.

```python
for u in layer:
    graph.add_edge(u, rng.choice(next_layer))

for v in next_layer:
    if not any(graph.has_edge(u, v) for u in layer):
        graph.add_edge(rng.choice(layer), v)
```

- **Pierwsza pętla** załatwia „z każdego wychodzi”: każdy u dostaje łuk do
  losowego wierzchołka następnej warstwy.
- Po niej ktoś w następnej warstwie może nie mieć łuku wchodzącego, bo losowanie
  mogło go pominąć. **Druga pętla** szuka takich wierzchołków i każdemu
  dokłada łuk z losowego u. To załatwia „do każdego wchodzi”.
- `any(...)` zwraca `True`, jeśli choć jeden u ma łuk do v.
- Dla i = 0 warstwa to samo s, więc s dostaje łuk do każdego wierzchołka
  warstwy 1. Dla i = N następna warstwa to samo t, więc każdy wierzchołek
  warstwy N dostaje łuk do t.

Przykład (`--layers 3 --seed 1`, warstwy {1}, {2, 3}, {4, 5}, {6, 7, 8}, {9}):

| i | warstwy              | pierwsza pętla | druga pętla    |
| - | -------------------- | -------------- | -------------- |
| 1 | {2, 3} → {4, 5}      | 2→5, 3→5       | 3→4 (4 bez łuku wchodzącego) |
| 2 | {4, 5} → {6, 7, 8}   | 4→6, 5→6       | 5→7, 4→8       |
| 3 | {6, 7, 8} → {9}      | 6→9, 7→9, 8→9  | brak           |

### `add_random_arcs` (linie 79–100)

```python
for _ in range(count):
    candidates = [
        (u, v)
        for u in sorted(graph.nodes())
        for v in sorted(graph.nodes())
        if u != v
        and v != s
        and u != t
        and not graph.has_edge(u, v)
        and not graph.has_edge(v, u)
    ]
    if not candidates:
        raise ValueError("Brak wolnych par wierzchołków na kolejny łuk.")
    graph.add_edge(*rng.choice(candidates))
```

Warunki po kolei:

| Warunek                      | Znaczenie                                        |
| ---------------------------- | ------------------------------------------------ |
| `u != v`                     | brak pętli                                       |
| `v != s`                     | nic nie wchodzi do źródła                        |
| `u != t`                     | nic nie wychodzi z ujścia                        |
| `not graph.has_edge(u, v)`   | łuk jeszcze nie istnieje                         |
| `not graph.has_edge(v, u)`   | nie ma łuku przeciwnego (patrz pytania na końcu) |

- Lista zawiera pary **uporządkowane**, więc (u, v) i (v, u) są osobnymi
  kandydatami. `rng.choice` wybiera każdego z tym samym prawdopodobieństwem, stąd
  „bez preferencji kierunku”.
- Listę budujemy od nowa przed każdym łukiem, bo po dodaniu łuku część par
  przestaje być dozwolona.

Dla `--layers 3 --seed 1` wylosowane 2N = 6 łuków to: 2→3, 4→5 i 8→6
(w obrębie warstwy), 3→6 i 3→8 (przeskok warstwy), 7→2 (pod prąd). Razem
2 + 3 + 4 + 3 = 12 łuków między warstwami i 6 losowych, czyli m = 18.

---

## 2. Sieć z pliku (`network.py`)

### `check_flow_network` (linie 33–50)

Kontroluje: co najmniej 2 wierzchołki, przepustowości ≥ 1, brak łuków do s,
brak łuków z t, brak łuków przeciwnych. Każde naruszenie to `ValueError`.

### `layers_from_bfs` (linie 53–73)

W pliku nie ma informacji o warstwach, a potrzebujemy ich do rysunku. Dlatego
liczymy je: warstwa v to liczba łuków najkrótszej ścieżki z s do v.

```python
ds, _ = bfs(graph, s)
...
layers[ds[v]].append(v)
```

- Ujście zawsze dajemy do ostatniej warstwy, nawet gdy istnieje skrót do t.
- Wierzchołki nieosiągalne z s (`ds[v] == math.inf`) dostają osobną warstwę
  tuż przed ujściem, bo nieskończoność nie może być indeksem listy.
- Wylosowana sieć zapisana przez `--output` i wczytana z powrotem może
  wyglądać na rysunku inaczej (skróty zmieniają odległości). Maksymalny przepływ
  jest ten sam, bo warstwy nie biorą udziału w algorytmie.

---

## 3. Zadanie 2 — przeszukiwanie wszerz (`shortest_paths.py`)

### `bfs` (linie 27–45): algorytm 2 z `alg_5.pdf`

```python
ds, ps = init(graph, s)  # 1: init(G, s)
queue = deque([s])  # 2–3: kolejka Q, dodaj s
while queue:  # 4: dopóki Q niepusta
    v = queue.popleft()  # 5: zdejmij z początku
    for u in sorted(graph.successors(v)):  # 6: sąsiedzi v
        if ds[u] == math.inf:  # 7: jeszcze nieodwiedzony
            ds[u] = ds[v] + 1  # 8
            ps[u] = v  # 9
            queue.append(u)  # 10: na koniec kolejki
            if u == t:
                return ds, ps
return ds, ps
```

- **Kolejka** działa jak kolejka w sklepie: dokładamy na koniec (`append`),
  zdejmujemy z początku (`popleft`). Dzięki temu najpierw obsługujemy
  wszystkie wierzchołki odległe o 1 łuk, potem o 2 łuki itd. Dlatego pierwsze
  dotarcie do wierzchołka jest zawsze najkrótsze.
- `deque` zamiast zwykłej listy: `popleft()` działa w O(1), a `list.pop(0)`
  w O(n), bo przesuwa wszystkie elementy.
- `ds[u] == math.inf` oznacza „nieodwiedzony”. Nie potrzeba osobnego zbioru.
- `successors(v)`: w digrafie sąsiadami są końce łuków **wychodzących** z v.
- `sorted` sprawia, że przy kilku równie krótkich ścieżkach wynik jest zawsze
  ten sam.
- `if u == t: return` to uwaga pod algorytmem 2: można zakończyć
  w momencie znalezienia ścieżki z s do t. Z `t=None` (tak woła
  `layers_from_bfs`) przeszukiwany jest cały graf.

Ścieżkę odtwarza `shortest_path(ps, t)`, które cofa się po poprzednikach od t do s.

---

## 4. Zadanie 2 — algorytm Forda-Fulkersona (`ford_fulkerson.py`)

### Wzór (1) — `residual_capacity` (linie 26–34)

```python
if graph.has_edge(u, v):
    return capacity[(u, v)] - flow[(u, v)]
if graph.has_edge(v, u):
    return flow[(v, u)]
return 0
```

- **Łuk zgodny** (u, v) należy do G: ile jeszcze można dopuścić.
- **Łuk przeciwny**, czyli do G należy (v, u): ile można **cofnąć**. Nie
  cofniemy więcej, niż płynie.
- W pozostałych przypadkach 0.

Przykład: c(2, 5) = 8, f(2, 5) = 5. Wtedy c_f(2, 5) = 3 (można dodać 3),
a c_f(5, 2) = 5 (można cofnąć 5).

### Sieć rezydualna — `residual_network` (linie 37–50)

```python
for u, v in sorted(graph.edges()):
    for a, b in ((u, v), (v, u)):
        value = residual_capacity(graph, capacity, flow, a, b)
        if value > 0:
            residual.add_edge(a, b)
            cf[(a, b)] = value
```

Każdy łuk sieci może dać w G_f dwa łuki: zgodny i przeciwny. Wewnętrzna pętla
sprawdza oba kierunki. Łuków z c_f = 0 nie dodajemy, więc BFS nie przejdzie
przez łuk nasycony.

### Algorytm 1 — `ford_fulkerson` (linie 53–87)

**Linie 1–3 pseudokodu (kod: 60–63):** `flow[(u, v)] = 0` dla każdego łuku.

**Linia 4: szukanie ścieżki (kod: 66–73):**

```python
while True:
    residual, cf = residual_network(graph, capacity, flow)
    _, ps = bfs(residual, s, t)
    if ps[t] is None:
        break
    path = shortest_path(ps, t)
    arcs = list(zip(path, path[1:]))
```

- `while True` z `break` to zapis „dopóki istnieje ścieżka rozszerzająca”.
  Warunek można sprawdzić dopiero po zbudowaniu G_f i uruchomieniu BFS.
- `ps[t] is None`: BFS nie dotarł do t, więc ścieżki nie ma i przepływ jest
  maksymalny.
- `zip(path, path[1:])` zamienia wierzchołki na łuki. Dla `[1, 2, 5]` daje
  (1, 2), (2, 5).
- BFS dostaje `residual`, a nie `graph`. Gdyby szukał w zwykłej sieci, nie
  mógłby cofać przepływu.

**Linia 5: wąskie gardło (kod: 76):**

```python
cf_p = min(cf[arc] for arc in arcs)
```

Przez ścieżkę przejdzie tyle, ile przepuści jej najwęższy łuk.

**Linie 6–12: powiększenie przepływu (kod: 79–86):**

```python
for u, v in arcs:
    if graph.has_edge(u, v):
        flow[(u, v)] += cf_p
    else:
        flow[(v, u)] -= cf_p  # kasowanie przepływu na łuku v -> u
        cancelled.append((v, u))
```

- Łuk ścieżki należy do G: zwiększamy przepływ.
- Nie należy do G, czyli jest łukiem przeciwnym: zmniejszamy przepływ na
  prawdziwym łuku (v, u). **Uwaga na kolejność**: ścieżka idzie u → v, a zmieniamy
  `flow[(v, u)]`.
- `cancelled` i `AugmentingPath` (linie 17–23) nie są częścią algorytmu.
  Zapamiętują przebieg dla opcji `--steps`.

### `flow_value` (linie 90–94)

|f| to suma przepływów wychodzących ze źródła minus wchodzących. W naszych
sieciach nic do źródła nie wchodzi, więc druga suma wynosi 0.

### Przebieg na sieci z rys. 1 (`examples/input-5.txt`)

Litery z rysunku: a..i to wierzchołki 2..10, t to 11.

```bash
graph-cli ford-fulkerson --input examples/input-5.txt --steps
```

| Nr | Ścieżka p                         | c_f kolejnych łuków    | c_f(p) | \|f\| |
| -- | --------------------------------- | ---------------------- | ------ | ----- |
| 1  | s → 2 → 5 → 9 → t                 | 10, 8, **5**, 5        | 5      | 5     |
| 2  | s → 2 → 6 → 10 → t                | **5**, 6, 7, 7         | 5      | 10    |
| 3  | s → 3 → 6 → 10 → t                | 3, **2**, 2, 2         | 2      | 12    |
| 4  | s → 3 → 7 → 8 → t                 | **1**, 10, 9, 7        | 1      | 13    |
| 5  | s → 4 → 7 → 8 → t                 | 6, **1**, 8, 6         | 1      | 14    |
| 6  | s → 4 → 5 → **2** → 3 → 7 → 8 → t | **5**, 9, 5, 8, 9, 7, 5 | 5     | 19    |

Pogrubiona liczba to wąskie gardło (przy remisie pierwsze z nich).

### Szósta iteracja: cofanie przepływu

Po 5 iteracjach |f| = 14. Ze źródła da się jeszcze wysłać 5 jednostek, ale
tylko przez wierzchołek 4 (łuki s→2 i s→3 są nasycone). Z 4 idziemy do 5,
a dalej łuk 5→9 też jest nasycony (5/5). W zwykłej sieci to ślepa uliczka.

W sieci rezydualnej istnieje jednak łuk 5→2 o c_f(5, 2) = f(2, 5) = 5. BFS:

| Zdjęty z kolejki | Nowo odwiedzone | ds |
| ---------------- | --------------- | -- |
| s                | 4               | 1  |
| 4                | 5               | 2  |
| 5                | 2 (łukiem przeciwnym) | 3 |
| 2                | 3, 6            | 4  |
| 3                | 7               | 5  |
| 6                | brak            |    |
| 7                | 8               | 6  |
| 8                | t, koniec       | 7  |

Co to znaczy w praktyce: wierzchołek 5 dostaje 5 jednostek z 4 zamiast z 2.
Wierzchołek 2 odzyskuje swoje 5 jednostek i wysyła je inną drogą, przez 3,
7 i 8 do t.

| Łuk | przed iteracją 6 | po iteracji 6 |
| --- | ---------------- | ------------- |
| 2→5 | 5/8              | **0/8** (cofnięte) |
| 4→5 | 0/9              | 5/9           |
| 2→3 | 0/8              | 5/8           |
| 3→7 | 1/10             | 6/10          |
| 7→8 | 2/9              | 7/9           |

Wynik zgadza się z rys. 2 na każdym łuku (`tests/test_ford_fulkerson.py`).

### Skąd wiadomo, że 19 to maksimum

Po 6. iteracji wszystkie łuki ze źródła są nasycone: 10/10, 3/3, 6/6. Nic więcej
z s nie wypłynie, a 10 + 3 + 6 = 19. To minimalny przekrój dla S = {s}.

---

## 5. Co nowego w CLI i rysunkach

### `load_network` (cli.py, linie 72–84)

Sieć pochodzi z pliku (`--input`) albo z losowania (`--layers N`). Oba polecenia
używają tej samej funkcji i jednego `random.Random(seed)`, więc to samo
`--seed` daje tę samą sieć w `network` i `ford-fulkerson`. Tak spełniamy
„na sieci z zadania pierwszego”.

### `print_capacity_matrix` (cli.py, linie 98–104)

```python
rows.append([names[u]] + [network.capacity.get((u, v), 0) for v in nodes])
```

`.get((u, v), 0)` zwraca przepustowość albo 0, gdy łuku nie ma. Zwykłe
`capacity[(u, v)]` skończyłoby się błędem `KeyError`.

### Układ w warstwach — `layer_positions` (visualization.py, linie 36–48)

```python
shift = 0.3 * ((i + j) % 3 - 1) if size > 1 else 0.0
positions[v] = (i * LAYER_GAP, ((size - 1) / 2 - j) * ROW_GAP + shift)
```

- x zależy tylko od numeru warstwy, więc warstwa to kolumna.
- `(size - 1) / 2 - j` rozkłada wierzchołki symetrycznie wokół y = 0.
- `shift` (−0,3, 0 albo 0,3) robi nieregularność, jak na rys. 1
  w `input_5.pdf`, żeby etykiety rzadziej na siebie wchodziły.

### Omijanie wierzchołków — `passes_near_vertex` (linie 95–108)

Łuk np. z warstwy 1 do 3 mógłby przejść przez kółko w warstwie 2. Dla każdego
innego wierzchołka w liczymy rzut na odcinek uv:

```python
t = ((x - x1) * dx + (y - y1) * dy) / length2
if 0 < t < 1 and math.hypot(x1 + t * dx - x, y1 + t * dy - y) < distance:
    return True
```

`t` to położenie rzutu (0 = u, 1 = v), a `math.hypot` to odległość w od
odcinka. Gdy jest za mała, łuk rysujemy wygięty (`AVOID_CURVE`).
Wygięcie nie gwarantuje ominięcia wszystkiego, ale zwykle wystarcza.

### Etykiety — `label_position` i `free_label_position` (linie 51–92)

- `label_position` liczy punkt na łuku (krzywa Béziera) dla parametru t.
- `free_label_position` próbuje kolejnych miejsc na łuku (40% długości, potem
  trochę bliżej i dalej) i bierze pierwsze, które nie koliduje z inną etykietą
  ani z wierzchołkiem. Jeśli takiego nie ma, bierze najmniej kolidujące.

### Rysunek przepływu (cli.py, linie 169–181)

`labels` to napisy „f/c”, a `used` to łuki z dodatnim przepływem, rysowane na
czerwono.

---

## 6. Pytania, które mogą paść na zajęciach

**Co to jest przepływ?**
Liczba przypisana każdemu łukowi, która spełnia dwa warunki: nie przekracza
przepustowości (0 ≤ f(u, v) ≤ c(u, v)) oraz w każdym wierzchołku poza s i t
tyle samo wpływa, ile wypływa.

**Po co jest cofanie przepływu?**
Ścieżka wybrana wcześniej może blokować lepsze rozwiązanie. Łuk przeciwny pozwala
zmienić tę decyzję. Na sieci z rys. 1 bez cofania ten przebieg utknąłby
na 14 zamiast dojść do 19.

**Czy cofanie nie psuje zachowania przepływu?**
Nie. Na naszym przykładzie wierzchołek 5 traci 5 jednostek z 2, ale zyskuje
5 z 4. Wierzchołek 2 wysyła o 5 mniej do 5, ale o 5 więcej do 3.

**Dlaczego algorytm daje maksimum?**
Gdy w G_f nie ma ścieżki z s do t, niech S będzie zbiorem wierzchołków
osiągalnych z s w G_f. Łuki wychodzące z S są nasycone (inaczej S byłby większy),
a wchodzące do S mają przepływ 0 (inaczej istniałby łuk przeciwny). Więc |f|
równa się przepustowości przekroju, a żaden przepływ nie może jej przekroczyć.
To twierdzenie o maksymalnym przepływie i minimalnym przekroju.

**Czym różni się Edmonds-Karp od Forda-Fulkersona?**
Ford-Fulkerson nie mówi, którą ścieżkę wybrać. Edmonds-Karp wybiera zawsze
tę o najmniejszej liczbie łuków (BFS). Treść zadania wymaga właśnie tego.

**Jaka jest złożoność?**
Iteracji jest O(n·m), każda kosztuje O(n + m) (sieć rezydualna i BFS) plus
sortowanie, które u nas daje powtarzalność. Bez sortowania to O(n·m²).
Dla dowolnie wybieranych ścieżek liczba iteracji mogłaby zależeć od wartości
maksymalnego przepływu.

**Dlaczego algorytm się kończy?**
Przepustowości są całkowite, więc c_f(p) ≥ 1 i każda iteracja zwiększa |f|
co najmniej o 1. |f| nie przekroczy sumy przepustowości łuków z s.

**Dlaczego BFS, a nie DFS albo Dijkstra?**
Szukamy ścieżki o najmniejszej liczbie **łuków**, a przepustowości nie są
długościami. DFS nie gwarantuje najkrótszej ścieżki, a Dijkstra z wagami 1 dałby
to samo co BFS, tylko wolniej.

**Dlaczego nie ma łuków przeciwnych (u→v i v→u)?**
Treść zabrania tylko łuków już istniejących, więc to nasze dodatkowe założenie.
Wzór (1) sprawdza najpierw „(u, v) należy do G”. Gdyby istniały oba łuki, drugi
przypadek nigdy by nie zadziałał i nie dałoby się w pełni cofnąć przepływu.
Przykład: łuki 1→2, 2→3, 3→8, 1→6, 6→7, 7→3, 2→4, 4→5, 5→8 o przepustowości 2
oraz 3→2 o przepustowości 1 (s = 1, t = 8). Nasz `ford_fulkerson()` uruchomiony
wprost na tej sieci daje 3, a maksimum to 4. Dlatego generator takich par
nie tworzy, a `check_flow_network()` odrzuca je w pliku.

**Jak można by je dopuścić?**
Liczyć c_f(u, v) = c(u, v) − f(u, v) + f(v, u) i przy powiększaniu najpierw
kasować przepływ przeciwny, a resztę dodawać do f(u, v). Druga możliwość:
rozbić jeden z dwóch łuków dodatkowym wierzchołkiem.

**Czy może zabraknąć miejsca na 2N losowych łuków?**
Nie. Wolne są zawsze co najmniej: po jednej parze wierzchołków w każdej z N warstw,
2(N − 1) par od s do warstw 2..N, 2(N − 1) par od warstw 1..N − 1 do t oraz s→t.
To razem 5N − 3, czyli więcej niż 2N dla N ≥ 2. `ValueError` w kodzie jest
zabezpieczeniem dla innych wywołań tej funkcji.

**Czy wylosowana sieć zawsze ma dodatni przepływ?**
Tak. Z każdego wierzchołka wychodzi łuk do następnej warstwy, więc idąc od s
zawsze dojdziemy do t, a przepustowości są ≥ 1.

**Czy maksymalny przepływ jest jedyny?**
Jego **wartość** tak, ale rozkład na łukach nie zawsze. Przy innym wyborze
ścieżek f na poszczególnych łukach może wyjść inne, a |f_max| będzie to samo.

**Dlaczego budujemy G_f od nowa w każdej iteracji?**
To najprostszy i najbliższy pseudokodowi zapis. Można poprawiać tylko łuki ze
ścieżki, ale BFS i tak kosztuje O(n + m), więc rząd złożoności się nie zmienia.

**Skąd pewność, że wyniki są poprawne?**
`tests/` porównuje przepływ na każdym łuku z rys. 2, sprawdza sieć z podręcznika
Cormena (23) i porównuje |f_max| z `networkx.maximum_flow_value` na 400 losowych
sieciach, razem z ograniczeniami przepustowości i zachowaniem przepływu.
Uruchomienie: `pytest`.
