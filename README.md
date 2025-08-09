# learn-noir-lang

## 1. Create a new project

```bash
nargo new simple_circuit
```

## 2. Check project and generate the proof file

```bash
nargo check
```

## 3. Create the circuit

```bash
nargo execute
```

## 4. Generate the proof

```bash
bb prove -b ./target/simple_circuit.json -w ./target/simple_circuit.gz -o ./target
```

## 5. Generate the verification key

```bash
bb write_vk -b ./target/simple_circuit.json -o ./target
```

## 6. Verify the proof

```bash
bb verify -k ./target/vk -p ./target/proof -i ./target/public_inputs
```

## 7. Generate the Solidity verifier

```bash
bb write_solidity_verifier -k ./target/vk -o ./src/Verifier.sol
```
