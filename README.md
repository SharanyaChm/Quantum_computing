# Quantum Computing 

**Sharanya C**

---

## What this is

This covers two quantum communication protocols — Teleportation and Superdense Coding — both implemented in Qiskit and simulated using Aer.

---

## Files

| File | What's in it |
|------|-------------|
| `Problem_1_Part_A.ipynb` | Quantum Teleportation — full circuit + verification |
| `Problem_2_Part_A.ipynb` | Superdense Coding — encoding, decoding, histogram |


---

## Problem 1 — Quantum Teleportation

The goal was to teleport an unknown qubit state from Alice to Bob without using classical communication at all. Instead of measuring and sending bits, the correction is done using controlled quantum gates (CX and CZ) which keeps everything unitary.

**Steps I followed:**
1. Prepared an arbitrary state |ψ⟩ on qubit 0 using Ry(1.3) and Rz(1.9)
2. Created a Bell pair between qubit 1 (Alice) and qubit 2 (Bob)
3. Applied the Bell-basis circuit on Alice's side — CNOT then Hadamard
4. Used cx(1,2) and cz(0,2) for the quantum correction step
5. Applied U† on Bob's qubit to verify teleportation worked
6. Measured only qubit 2

**Result:** `{'0': 5000}` — Bob measured |0⟩ every single time out of 5000 shots, which confirms teleportation was successful.

---

## Problem 2 — Superdense Coding

The idea here is to send 2 classical bits using just 1 qubit, made possible by a pre-shared entangled Bell pair. Alice encodes her message with a single gate, sends her qubit to Bob, and Bob decodes by reversing the Bell pair construction.

**Encoding used:**
- `00` → Identity (no gate)
- `01` → Z gate
- `10` → X gate
- `11` → X then Z

I went with message `'10'`, so only an X gate was applied on Alice's qubit.

**Result:** `{'10': 1000}` — correct message decoded with 100% accuracy across 1000 shots.

---

## How to run

```bash
pip install qiskit qiskit-aer matplotlib
jupyter notebook
```

Open either `.ipynb` file and run all cells top to bottom.

---

## Dependencies

- Python 3.12
- qiskit
- qiskit-aer
- matplotlib

---

## Quick note on the teleportation approach

The standard protocol requires Alice to measure her qubits and tell Bob the result over a classical channel. In this assignment that step is replaced by two controlled gates applied directly to Bob's qubit. This works here because all three qubits live in the same circuit — in a real physical setup with Alice and Bob in different locations, classical communication would still be necessary.
