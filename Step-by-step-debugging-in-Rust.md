## Prerequisites:

 - Have Visual Studio Code installed, with `Elrond IDE` extension.
 - Have [erdpy](https://github.com/ElrondNetwork/erdpy) tools installed.

## Steps

#### Prepare and open workspace

```
$ mkdir myworkspace && cd myworkspace
$ code .
```

VS Code is now open.

#### Create a new project based on a template

In a VS Code terminal, issue the following:

```
$ erdpy templates
$ erdpy new --template="simple-counter" mycounter
```

The first command lists the available templates, while the second creates a new project called `mycounter` in the current workspace.

#### Build smart contract

Open file `lib.rs`, hit `Ctrl+Shift+P`, and then run **Elrond - build contract**.

Alternatively, one can build from the terminal:

```
erdpy build .
```

The build process creates additional files in the workspace (including the WASM bytecode).


#### Debug using Rust debugger

Entire SC code lies in `src/lib.rs`. Debugging scenario is defined in `debug/src/lib.rs`, nothing to be done here for now, but this is where to change it or add a new one.

1. Place breakpoints in code
1. Hit F5
1. F10 to step through the code

#### Run Arwen tests

Issue the following command:

```
$ erdpy test .
```