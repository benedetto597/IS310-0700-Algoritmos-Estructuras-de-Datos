# IS-310 Algorithms and Data Structures

![Python](https://img.shields.io/badge/Python-3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-f7df1e)
![PyQt5](https://img.shields.io/badge/GUI-PyQt5-41cd52)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A collection of custom Abstract Data Types (ADTs), classical algorithms, sorting performance benchmarks, and desktop GUI projects implemented from scratch in **Python** and **JavaScript**. Core linear, tree, and graph structures are built directly on pointer-linked `Node` objects rather than language built-in collections, alongside NetworkX/Matplotlib visualizations and PyQt applications.

> University coursework — UNAH IS-310 Algorithms and Data Structures (2019), covering II PAC and III PAC.

## Overview

This repository gathers class exercises, lab assignments, and capstone projects completed across two consecutive terms (II PAC and III PAC 2019) of **IS-310 Algorithms and Data Structures** at UNAH.

- **Unit I (`Unidad I/`)** focuses on pointer-based linear structures (singly, doubly, circular, and descending-sorted linked lists; stacks and queues), recursion, and Binary Search Trees (BSTs), implemented in both Python and browser-based JavaScript/HTML.
- **Unit II (`Unidad II/`)** moves to N-ary trees, JSON/dictionary-backed structures, directed/undirected/weighted graphs, DFS path enumeration, sorting benchmarks, and bitwise XOR encryption in Python.
- **Projects (`Proyectos/` plus unit project folders)** combine these ADTs with desktop interfaces (PyQt5 / legacy PyQt4), flat-file persistence (CSV, TSV, JSON), and visual graph rendering (NetworkX, Graphviz, Matplotlib).

## Features

| Path | Algorithm / Data Structure | Implementation Notes & Complexity |
|---|---|---|
| `Unidad I/PAC II 2019/Codigos/1-LinkedList` | Singly Linked List | Python & JS `Node` / `LinkedList`; head access $O(1)$, traversal $O(n)$ |
| `Unidad I/PAC II 2019/Codigos/3-LinkedList-Queue` | FIFO Queue (Linked List) | Python & JS; tail enqueue $O(n)$ (head traversal), index-0 insert $O(1)$, delete-by-value $O(n)$ |
| `Unidad I/PAC II 2019/Codigos/4-LinkedList-Stack` | LIFO Stack (Linked List) | Python & JS (also `Unidad I/PAC III 2019/Tarea N1`); head push $O(1)$, traversal $O(n)$ |
| `Unidad I/PAC II 2019/Codigos/8-LinkedList-Descendt` | Descending-Sorted Linked List | Python & JS; maintains descending order on insert $O(n)$, delete $O(n)$ |
| `Unidad I/PAC II 2019/Codigos No vistos en clase/1-CircularList` | Circular Singly Linked List | Python; tail links back to `first`; append $O(n)$, recursive print $O(n)$ |
| `Unidad I/PAC II 2019/Codigos No vistos en clase/2-DoubleLinkedList` | Doubly Linked List | JS; maintains `header`/`footer` pointers; head/tail insert $O(1)$, search $O(n)$, bidirectional traversal $O(n)$ |
| `Unidad I/PAC II 2019/Codigos/10-Recursive` | Recursion (Factorial & Fibonacci) | Python & JS (also `Unidad I/PAC III 2019/Factorial`); factorial $O(n)$, naive recursive Fibonacci $O(2^n)$ |
| `Unidad I/PAC II 2019/Codigos/11-BST` | Binary Search Tree (BST) | Python & JS (`add`, `search`, in-order traversal, `delete`); average $O(\log n)$, worst-case $O(n)$ |
| `Unidad I/PAC III 2019/BST` | BST with Graph Visualization | Python; exports DOT files via `networkx` + `graphviz_layout` and plots with `matplotlib` |
| `Unidad I/PAC III 2019/Listas` | Linked List, Stack, and Queue Lab | Parallel JS/HTML exercises separating class examples (English folders) and practice work (Spanish folders) |
| `Unidad II/II PAC/Grafos` | Directed, Undirected & Weighted Graphs | Python dict-based graphs with recursive DFS backtracking (`findPaths`, exponential worst-case) and linked-list ADT `Graph` (`graphTDA.py`, lookup $O(V)$) |
| `Unidad II/II PAC/Rendimiento De Algoritmos` | Sorting Benchmarks | Python (`04-12-19` in III PAC is a matching copy); compares `InsertionSort` $O(n^2)$, `SelectionSort` $O(n^2)$, `BubbleSort` $O(n^2)$, and Lomuto `QuickSort` on random arrays |
| `Unidad II/II PAC/Cifrado` | Bitwise XOR Encryption | Python; byte-level XOR cipher over strings (`ord`/`chr`); linear $O(n)$ in message length |
| `Unidad II/III PAC/Tree` & `Árbol Balanceado` | N-ary Tree with Ordered Children | Python; each `Node` holds a `LinkedList` of children (alphabetically ordered via custom `Compare` in `Árbol Balanceado`) plus a `trash` list; sibling insert/search $O(k)$ |
| `Unidad II/III PAC/Tree JSON` & `Graph JSON` | JSON/Dict-Backed Trees & Graphs | Python; dictionary adjacency maps and nested filesystem-style dicts; average key lookup $O(1)$ |
| `Unidad II/III PAC/Grafo Dinamico` & `Rendimiento de Grafo` | Random Graph Generator & Timing | Python; `DynamicGraphGenerator` creates random directed graphs ($O(V^2)$ worst case), timed with `PerformanceMetric` and drawn via NetworkX |
| `Unidad I/PAC II 2019/Codigos/5-Split-Translator`, `6-Random-CSV`, `9-Tables-HTML`, `12-Pharagraph` | Parsing & Generation Utilities | Python & JS helpers for CSV/TSV splitting, random CSV/text generation, and HTML table rendering |

## Architecture

### Core Data Structures

Most Python exercises and projects share a pointer-based ADT hierarchy built on `Node` and `LinkedList`, extending outward to trees, graphs, and filesystem-style `TreeGraph` containers:

```mermaid
classDiagram
    class Node {
        +value
        +next: Node
        +children: LinkedList
    }
    class LinkedList {
        +first: Node
        +add(value)
        +delete(value)
        +search(value)
    }
    class CircularList {
        +first: Node
        +_add(value)
        +_print(current)
    }
    class BSTNode {
        +value
        +leftChild: BSTNode
        +rightChild: BSTNode
    }
    class BST {
        +root: BSTNode
        +add(value)
        +search(value)
        +showMap()
    }
    class GenericTree {
        +root: Node
        +trash: LinkedList
        +add(value, current)
        +search(value, current)
        +remove(value, current)
    }
    class Vertex {
        +name: str
        +edges: LinkedList
        +setEdge(vertex_name)
    }
    class Graph {
        +vertex: LinkedList
        +add_vertex(name)
        +add_edge(origin, dest)
        +delete_vertex(name)
        +connectedVertices(x)
    }
    class TreeGraph {
        +root: Node
        +trash: LinkedList
        +add(name, type_, reference)
        +search(value)
        +saveJson()
        +plot()
    }

    LinkedList "1" o-- "0..*" Node : links
    CircularList "1" o-- "0..*" Node : circular chain
    BST "1" o-- "0..*" BSTNode : binary links
    GenericTree "1" *-- "1" Node : root
    GenericTree "1" *-- "1" LinkedList : trash
    Node "1" *-- "0..1" LinkedList : children
    Graph "1" *-- "1" LinkedList : vertices
    Vertex "1" *-- "1" LinkedList : edges
    LinkedList "1" o-- "0..*" Vertex : stores
    TreeGraph "1" *-- "1" Node : root
    TreeGraph "1" *-- "1" LinkedList : trash
```

### Course Organization

```mermaid
flowchart LR
    U1["Unit I<br/>Linear ADTs, Recursion & BSTs"] --> P1["Project 1 (II PAC)<br/>Dual-Pane File Explorer<br/>N-ary Tree + PyQt5"]
    U1 --> P1B["Project 1 (III PAC)<br/>Product Catalog<br/>LinkedList + Dual BSTs"]
    U2["Unit II<br/>Graphs, Sorting & Encryption"] --> P2["Project 2 (II PAC)<br/>Weighted Route Analyzer<br/>Graph ADT + NetworkX"]
    U2 --> P2B["Project 2 (III PAC)<br/>CLI Virtual Filesystem<br/>TreeGraph + JSON/CSV"]
    U2 --> P3["Project 3<br/>File & Folder Encryptor<br/>AES-256 + PyQt4"]
```

## Course projects

- **Dual-Pane File Explorer (`Proyectos/Proyecto N1 II PAC` & `Proyecto N1 II PAC Funcional`)**: PyQt5 desktop file manager backed by custom N-ary `Tree` and `LinkedList` structures serialized to TSV `.mem` files (`Tree-A.mem`, `Tree-B.mem`). Supports folder navigation (`.` / `..`), creating and deleting files/directories, and copying entries between panes.
- **Product Catalog & Dual-Currency BST Visualizer (`Unidad I/PAC III 2019/Proyecto 1`)**: PyQt5 CRUD application storing products in a custom FIFO `LinkedList` persisted to `Memoria/CSV.csv`, with separate Binary Search Trees (`ABB1.py`, `ABB2.py`) rendered for HNL and USD price hierarchies using NetworkX, Graphviz, and Matplotlib.
- **Weighted Graph Route Analyzer (`Proyectos/Proyecto N2 II PAC`)**: PyQt5 GUI that loads plain-text edge lists, constructs both JSON and linked-list graph ADTs (`GraphInner`), renders a visual graph map via NetworkX/Matplotlib, and prints sorted weighted paths between origin and destination nodes as an ASCII table.
- **CLI Virtual Filesystem (`Unidad II/III PAC/AED-0700-ProyectoNo2`)**: Interactive command-line shell supporting `help`, `ls` / `ls -1`, `pwd`, `cd`, `mkdir`, `touch`, `ln`, `rm`, `rmdir`, `trash`, `findbe`, and `plot`, built on a `TreeGraph` ADT with JSON/CSV persistence and NetworkX/Graphviz visualization.
- **AES-256 File & Directory Encryptor (`Proyectos/Proyecto N3 Encriptación`)**: Legacy PyQt4 desktop utility using `Crypto.Cipher.AES` to encrypt and decrypt individual files or entire directories with password confirmation.

## Course notes

Translated and summarized from the original course study notes:

### Encryption & Binary Operations

- **Encryption vs. Encoding**: *Encryption* transforms data so only authorized parties can recover the original content; *encoding* converts data into another representation format for transport or processing.
- **Caesar Cipher**: A substitution shift cipher that shifts each character by $n$ positions in the alphabet (e.g., a shift of 3 maps `ADA` to `DGD`).
- **Binary System & Bitwise Operations**: Base-2 arithmetic using only `0` and `1`, manipulated through `AND` (`&`), `OR` (`|`), `NOT`, `XOR` (`^`), `NAND`, and `NOR`.
- **Reversible XOR Principle**: XOR yields `1` only when its two input bits differ. Applying the same key byte twice recovers the original plaintext byte (`plain ^ key = cipher`, `cipher ^ key = plain`), which underpins the classroom cipher scripts in `Unidad II/II PAC/Cifrado/`.

### Graph Fundamentals

- Every tree is a graph, but not every graph is a tree. A graph consists of **vertices** (nodes) and **edges** (arcs).
- In directed graphs, edge direction constrains traversal: vertices with no outgoing edges act as terminal nodes (natural exits), while directed edges can also form cycles (loops).
- Directed graphs map naturally to JSON objects / Python dictionaries, where each vertex key maps to an array or nested dictionary of adjacent vertices (and optional edge weights).

## Tech stack

| Layer | Technology |
|---|---|
| Core languages | Python 3, JavaScript (ES5/ES6), HTML5 |
| Desktop GUIs | PyQt5 (Projects 1 & 2), PyQt4 (Project 3 — legacy) |
| Visualization | NetworkX, Matplotlib, Graphviz (`pygraphviz` / `nx_agraph`) |
| Cryptography | PyCrypto / PyCryptodome (`Crypto.Cipher.AES`), Python bitwise XOR |
| Data persistence | Flat files (CSV, TSV `.mem`, JSON, plain text) |

## Getting started

### Prerequisites

- **Python 3.x** for standalone ADT and algorithm scripts.
- Any modern **web browser** to open the `.html` + `.js` exercises (most print results to the browser DevTools console).
- Optional Python packages for GUI and graph-plotting scripts:

```bash
pip install PyQt5 networkx matplotlib
```

*(Tree/graph scripts that call `graphviz_layout` also require system Graphviz and `pygraphviz`.)*

### Running standalone exercises

```bash
git clone https://github.com/benedetto597/IS310-0700-Algoritmos-Estructuras-de-Datos.git
cd IS310-0700-Algoritmos-Estructuras-de-Datos

# Run the sorting algorithm benchmark (Insertion, Selection, Bubble, QuickSort)
python "Unidad II/II PAC/Rendimiento De Algoritmos/main.py"

# Run a standalone ADT example (e.g., linked-list graph or circular list)
python "Unidad II/II PAC/Grafos/graphTDA.py"
python "Unidad I/PAC II 2019/Codigos No vistos en clase/1-CircularList/Python/CircularList.py"
```

On Windows PowerShell, the same commands work directly with double quotes around paths containing spaces.

For browser exercises, open any `.html` file (for example, `Unidad I/PAC II 2019/Codigos No vistos en clase/2-DoubleLinkedList/JS/DoubleLinkedList.html`) in a browser and open DevTools (`F12`) to inspect console output.

### Legacy coursework notes

Because this repository is preserved as historical 2019 coursework, a few modules require environment adjustments to run today:

- `Proyectos/Proyecto N2 II PAC/Python/main.py` references hardcoded absolute Linux paths to its `Memory/` directory that must be changed to local paths before launching.
- `Proyectos/Proyecto N3 Encriptación/` depends on legacy **PyQt4** and **PyCrypto**, which are deprecated on modern Python toolchains.
- `Unidad II/II PAC/Cifrado/cypher.py` uses Python 2-style `bytearray(phrase)` without specifying a text encoding (pass `"utf-8"` under Python 3).
- `Unidad I/PAC III 2019/Heap/python/Heap.py` and `Unidad II/III PAC/Proyecto 2/Python/main.py` are incomplete/early stubs; the full III PAC Project 2 lives under `Unidad II/III PAC/AED-0700-ProyectoNo2/`.

## Project structure

```text
IS310-0700-Algoritmos-Estructuras-de-Datos/
├── Proyectos/
│   ├── Proyecto N1 II PAC/             # Initial dual-pane file explorer (PyQt5 + Tree ADT)
│   ├── Proyecto N1 II PAC Funcional/   # Working version of the dual-pane file explorer
│   ├── Proyecto N2 II PAC/             # Weighted graph route analyzer & visualizer (PyQt5)
│   └── Proyecto N3 Encriptación/       # AES-256 file/directory encryptor (legacy PyQt4)
├── Unidad I/
│   ├── PAC II 2019/
│   │   ├── Codigos/                    # Linked lists, queue, stack, CSV/HTML utils, recursion, BST (Python & JS)
│   │   └── Codigos No vistos en clase/ # Extra practice: circular list, doubly linked list, CSV-to-table
│   └── PAC III 2019/
│       ├── BST/                        # BST in Python (with NetworkX/Graphviz) & JS
│       ├── Listas/                     # Parallel JS/HTML exercises for lists, queues, and stacks
│       ├── Proyecto 1/                 # Product catalog with FIFO LinkedList & dual-currency BSTs
│       ├── Random/ & Tarea N1/         # Random text generator and stack assignment
│       └── Heap/ & Ejemplos de TDA/    # ADT intro examples and an early Heap stub
├── Unidad II/
│   ├── II PAC/
│   │   ├── Cifrado/                    # Bitwise XOR encryption exercises
│   │   ├── Grafos/                     # Directed, undirected, weighted, and linked-list ADT graphs
│   │   └── Rendimiento De Algoritmos/  # Sorting benchmark harness (Insertion, Selection, Bubble, Quick)
│   └── III PAC/
│       ├── 04-12-19/                   # Sorting benchmark suite (III PAC copy)
│       ├── AED-0700-ProyectoNo2/       # CLI virtual filesystem backed by TreeGraph + JSON/CSV
│       ├── Grafo Dinamico/ & Rendimiento de Grafo/  # Random graph generator & timing
│       ├── Grafo TDA/ & Graph JSON/    # Linked-list and JSON graph implementations
│       ├── Tree/, Tree JSON/, & Árbol Balanceado/   # N-ary, JSON, and alphabet-ordered trees
│       └── Codigo de una Línea/, JSON/, Slice/      # Python comprehensions, dict, and argv exercises
└── LICENSE                             # MIT License
```

## License

[MIT](LICENSE) © 2020 Edgar Benedetto
