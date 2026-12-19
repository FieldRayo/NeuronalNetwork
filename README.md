<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
    <img src=".github/readme/banner-light.svg" alt="NeuronalNetwork · Perceptron to multilayer networks, from scratch." width="100%">
  </picture>
</p>

## ■ overview

Three neural networks written by hand in Python and NumPy, no ML framework for the model itself. The repo goes in three steps: a single perceptron with a step activation, a one-hidden-layer sigmoid network that learns XOR with hand-written backpropagation, and a multilayer network of any depth. You drive the multilayer network from an interactive command console. A small Tkinter + SQLite client for saving network definitions sits next to it, but it does not start as committed (see [status](#-status--known-issues)).

## ■ what it does

| stage | entry point | what runs |
| --- | --- | --- |
| `01` perceptron | `Perceptron/TestNN.py` | Generates 2000 random integer pairs in `[1, 12]` labelled `1` if `a + b >= 12`. Trains one neuron for 1000 epochs, prints training accuracy and writes the weights to `train.txt`, then opens a small prediction prompt. |
| `02` single hidden layer | `NeuronalNetwork-Monolayer/Monolayer.py` | 3-3-1 sigmoid network trained on XOR until the loss drops below `0.001`. Prints the four predictions and plots the loss curve. |
| `03` multilayer | `NeuronalNetwork-Multilayer/Multilayer.py` | `NeuronalNetwork(n_inputs, n_hidden=[...], n_outputs)` with any number of hidden layers, plus forward, backprop, gradient descent and a train loop. |
| `03` console | `NeuronalNetwork-Multilayer/Interface/Main.py` | A `>>>` REPL that creates named networks, loads scikit-learn datasets, trains them, inspects their parameters and plots results. |
| `03` gui | `NeuronalNetwork-Multilayer/Interface/Interface.py` | Tkinter form that stores network definitions (name, inputs, hidden, outputs) in SQLite. **Broken import, see below.** |

## ■ the math, as coded

### 01 · perceptron (`Perceptron/NN.py`)

```
z      = Σ x_j · w_j
ŷ      = umbral(z, b) = 1 if z + b >= 0 else 0        # sigmoid and relu are defined too
cost_i = y_i − ŷ_i
```

The update in `ajust()` loops over every sample and every weight, with a fixed learning rate of `0.01`:

```
w_n += 0.01 · x_i[len(X) % 2] · cost_i
b   += 0.01 · cost_i                                  # runs once per weight, so n_weights times per sample
```

As written, the input index is `len(X) % 2` and not `n`, so every weight is updated using the same input feature (feature 0 when the dataset has an even length). The accuracy it prints comes from the outputs of the last epoch.

### 02 · single hidden layer (`NeuronalNetwork-Monolayer/Monolayer.py`)

The layers have no explicit bias terms. The third input column is a constant `1`, so it acts as a bias for the hidden layer.

```
a1 = σ(X · W1)              W1: 3×3, U[0,1)
ŷ  = σ(a1 · W2)             W2: 3×1, U[0,1)
L  = mean((ŷ − y)²) / 2

δ_out = (ŷ − y) ⊙ ŷ(1 − ŷ)          ∂W2 = a1ᵀ · δ_out
δ_h   = (δ_out · W2ᵀ) ⊙ a1(1 − a1)  ∂W1 = Xᵀ · δ_h
W -= 0.7 · ∂W                        # repeat while L > 0.001
```

### 03 · multilayer (`NeuronalNetwork-Multilayer/Multilayer.py`)

- **layers**: `[n_inputs] + n_hidden + [n_outputs]`. Weights are drawn from `N(0, 0.5)` and biases start at zero.
- **forward**: `a_{l+1} = σ(a_l · W_l + b_l)` on every layer, including the output layer.
- **backprop**: starts from `error = ŷ − y`. For each layer, going backwards: `δ_l = error ⊙ a_{l+1}(1 − a_{l+1})`, `∂W_l = a_lᵀ · δ_l`, then `error = δ_l · W_lᵀ`.
- **gradient descent**: `W_l -= lr · ∂W_l` and `b_l -= mean(δ_l, axis=0)`. The bias step does not use `lr`.
- **train(x, y, lr, err_max)**: loops forward → backprop → descent while `mean((ŷ − y)²)/2 > err_max`, printing the current MSE. It returns `[range(n), errors]` for plotting. There is no iteration cap.
- `relu` and `relu_der` are defined but never used.

## ■ how it fits together

```mermaid
flowchart LR
  subgraph console [Interface/Main.py]
    M[">>> REPL"] --> CC[Correct_command.py<br/>fuzzy 'did you mean']
    M --> C[Commands.py<br/>commands_mapping]
  end
  C --> ML[Multilayer.py<br/>NeuronalNetwork]
  C --> DT[Datatrain.py<br/>sklearn datasets]
  C --> H[cmd_help.py<br/>help texts]
  C --> P[matplotlib]
  subgraph gui [Interface.py]
    I[Tk root] -. "imports client.gui_app1 (missing)" .-> G[client/gui_app.py]
  end
  G --> CN[client/connection.py] --> DB[(database/neuralnets.db)]
```

## ■ project structure

```
NeuronalNetwork/
├── Perceptron/
│   ├── NN.py                 # NeuronalNetwork class: step/sigmoid/relu, training loop, REPL
│   ├── TestNN.py             # dataset generator + entry point
│   ├── train.txt             # last trained weights (overwritten on every run)
│   └── README.md
├── NeuronalNetwork-Monolayer/
│   └── Monolayer.py          # 3-3-1 XOR network, runs on import
└── NeuronalNetwork-Multilayer/
    ├── Multilayer.py         # N-layer network
    └── Interface/
        ├── Main.py           # console entry point
        ├── Commands.py       # command implementations + commands_mapping
        ├── Correct_command.py
        ├── cmd_help.py       # long-form help per command
        ├── Datatrain.py      # sklearn dataset loader
        ├── Interface.py      # Tkinter entry point
        ├── client/
        │   ├── gui_app.py    # menu + form + Treeview
        │   ├── connection.py # sqlite3 CRUD for table neuronal_net
        │   └── model/neuralnet_dao.py   # empty
        └── database/neuralnets.db
```

## ■ getting started

Requirements come from the imports. The repo has no `requirements.txt`:

- Python 3. The committed `__pycache__` files were built with 3.9; everything below was run on 3.14.
- `numpy`, `matplotlib`. `scikit-learn` is needed only by the console (`Datatrain.py`).
- `tkinter` and `sqlite3` from the standard library. `tkinter` needs your OS Tk package, and only the GUI uses it.

```sh
git clone https://github.com/FieldRayo/NeuronalNetwork.git
cd NeuronalNetwork
python3 -m venv .venv && . .venv/bin/activate
pip install numpy matplotlib scikit-learn
```

## ■ usage

### 01 · perceptron

Run this from `Perceptron/`, because the script writes `train.txt` to the current directory:

```sh
cd Perceptron
python TestNN.py
```

```
Loading Training: 100% [##########]

Correct: 100.0%

>>> 5 9        # two numbers → prints 1 or 0
>>> W          # print weights and bias
>>> DATA 3     # print the first 3 training samples
>>> q          # any alphabetic token exits
```

The accuracy depends on the random initialization. 100% is the result of one run, not a guarantee.

### 02 · single hidden layer

```sh
cd NeuronalNetwork-Monolayer
python Monolayer.py
```

It prints a training-progress line, then the four XOR predictions. In one run these were `≈ [0.01, 0.95, 0.95, 0.06]` for targets `[0, 1, 1, 0]`. A matplotlib window with the loss curve opens last.

### 03 · multilayer console

```sh
cd NeuronalNetwork-Multilayer/Interface
python Main.py
```

Arguments follow the pattern `command --key value`. Each value goes through `ast.literal_eval`, so **strings must be quoted** (`--name 'NN1'`). An unquoted name raises `ValueError` and ends the session. Lists use Python syntax.

```
>>> create_net --name 'NN1' --n_inputs 2 --n_hidden [4, 6, 4] --n_outputs 1
>>> set_datatrain --name 'NN1' --datatrain 'make_moons' --size 200
>>> train_net --name 'NN1' --lr 5 --err_max 4
>>> show_graphic --name 'NN1' --graphic 'train' --type 'plot'
>>> show_graphic --name 'NN1' --graphic 'datatrain' --type 'scatter'
>>> forward --name 'NN1' --input [[0.2, 0.3], [0.8, 0.5]]
>>> NN1
```

| command | arguments | behaviour in code |
| --- | --- | --- |
| `create_net` | `name='NN1'`, `n_inputs=2`, `n_hidden=[4, 6, 4]`, `n_outputs=1` | Creates a `NeuronalNetwork` stored under `name`. Names must be unique. |
| `set_datatrain` | `name`, `datatrain`, `size=100`, `file_train` | Loads `make_circles`, `make_moons`, `fried_man`, `make_classification`, `make_blobs`, `make_hastie_10_2`, `wine`, `breast_cancer`, `iris`, `diabetes`, `digits`, or `personalized` (read from `file_train`). |
| `train_net` | `name`, `lr`, `err_max` | Values are passed as `int(v) / 100`, so `--lr 5` means `0.05`. Prints the live MSE. |
| `forward` | `name`, `input` | Runs a forward pass and prints the prediction for the **first** row only. |
| `backpropagation` | `name` | Computes deltas and derivatives against the loaded dataset. It does not change any weights. |
| `gradientdescent` | `name`, `lr` | **Broken:** reads `args["v1"]` and raises `KeyError`. |
| `get_value` | `name`, `value`, `index='*'` | Returns any network attribute (`weights`, `bias`, `layers`, `deltas`, …). `index` is a 1-based single digit or a range `a-b`, with `b` exclusive. |
| `set_value` | `name`, `value`, `new_value` | Sets the attribute, then calls `main()`, which rebuilds every weight and bias. Useful for changing `n_hidden` and similar; a value written to `weights` is overwritten. |
| `show_nn` | — | Lists the network names. |
| `show_data` | `name`, `value`, `index` | Reads a session key: `ID`, `datatrain`, `train`, `backpropagation`. |
| `len_data` | `name`, `value` | Always prints `1`, because the session entry is a dict, never a list. |
| `show_graphic` | `name`, `graphic`, `type` | `graphic` is a session key (`train` = loss curve, `datatrain` = dataset). `type` is `plot` or `scatter`, where scatter plots the first two features. |
| `read_file` / `create_file` | `file` | Run or write a command script. Commands in the script are separated by ` - `. |
| `get_help` | `[command]` | With no argument, lists the commands that have help entries. With a command, prints its help from `cmd_help.py`. |

If you type a network's name, the console prints its session dict. A mistyped command gets a `Did you mean: '...'?` hint when its `correct_command` similarity score (an average of 5 string-similarity tests) is above 48.

### 03 · gui

```sh
cd NeuronalNetwork-Multilayer/Interface
python Interface.py
```

This currently stops with `ModuleNotFoundError: No module named 'client.gui_app1'`. The code in `client/gui_app.py` builds:

- a dark window titled *Neuronal Network Create*;
- a **Start** menu with *Create Table*, *Delete Table* and *Exit*. The *Check*, *Config* and *Help* menus are empty;
- Name / Inputs / Hidden / Outputs fields with *Create*, *Save* and *Cancel*. *Edit* and *Delete* have no handlers;
- a `Treeview` of the rows in the `neuronal_net` table, plus one hardcoded sample row.

The GUI only stores the architecture as text. It does not build or train a model.

## ■ status

A learning project from 2023–2024. The perceptron, the single-layer network and the console run as documented above. Before the GUI works on another machine:

- `Interface/Interface.py` imports `client.gui_app1`, but the module is `client/gui_app.py`.
- `client/connection.py` and the file commands in `Commands.py` use absolute paths from the author's machine; the committed `neuralnets.db` has no `neuronal_net` table yet (*Start → Create Table* creates it).
- The console has no error handling, so an exception (for example `gradientdescent`) ends the session.
- `Monolayer.py` and `Multilayer.train` train until the loss target is reached, with no epoch limit.

---

Built by [Jesus Emir Ayala Rayo](https://github.com/FieldRayo)
