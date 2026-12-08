# ResiliTFHE

This repository contains the research prototype for the paper:

> **ResiliTFHE: A Resilient Framework for Torus Fully Homomorphic Encryption Evaluation on CPUs**

ResiliTFHE is a research prototype implemented based on OpenFHE (https://github.com/openfheorg/openfhe-development) v1.4.2. It extends the OpenFHE codebase with fault-injection support and operator-level error-detection and protection mechanisms, together with the evaluation code used to study them.


## Git Branches

- `main` corresponds to the OpenFHE base code together with the shared ResiliTFHE documentation. It does not contain evaluation-specific code.
- `evaluation` contains the shared documentation and the evaluation implementations.

## Evaluation

All evaluations must be run from the `evaluation` branch. Run `git switch evaluation` before executing an experiment.

### PBS Operator Breakdown

Run the following commands to build and execute the PBS operator-breakdown evaluation:

```bash
cmake -S . -B build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_EXAMPLES=ON \
  -DWITH_PBS_OPERATOR_BREAKDOWN=ON

cmake --build build-release --target evaluation-pbs-operator-breakdown -j

chmod +x scripts/evaluation-pbs-operator-breakdown.sh

scripts/evaluation-pbs-operator-breakdown.sh \
  build-release/bin/examples/binfhe/evaluation-pbs-operator-breakdown \
  results/pbs-operator-breakdown
```

This evaluation runs PBS across the predefined parameter configurations and records the operator-level timing breakdown. Results: `results/pbs-operator-breakdown/summary.log`.

### PBS Operator Fault Injection

Run the following commands to build and execute the PBS operator fault-injection evaluation:

```bash
cmake -S . -B build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_EXAMPLES=ON \
  -DWITH_PBS_SBF_FAULT_INJECTION=ON

cmake --build build-release --target evaluation-pbs-operator-fault-injection -j

chmod +x scripts/evaluation-pbs-operator-fault-injection.sh

scripts/evaluation-pbs-operator-fault-injection.sh \
  build-release/bin/examples/binfhe/evaluation-pbs-operator-fault-injection \
  results/pbs-operator-fault-injection
```

This evaluation injects transient single-bit-flip faults into PBS operators across the predefined parameter configurations and reports the decryption error rate (DER) in `results/pbs-operator-fault-injection/summary.log`. 

### PBS Operator Protection

Run the following commands to build and execute the PBS operator-protection evaluation:

```bash
cmake -S . -B build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_EXAMPLES=ON

cmake --build build-release --target evaluation-operator-protection -j

chmod +x scripts/evaluation-operator-protection.sh

scripts/evaluation-operator-protection.sh build-release/bin/examples/binfhe/evaluation-operator-protection results/operator-protection ntt
scripts/evaluation-operator-protection.sh build-release/bin/examples/binfhe/evaluation-operator-protection results/operator-protection intt
scripts/evaluation-operator-protection.sh build-release/bin/examples/binfhe/evaluation-operator-protection results/operator-protection vcmm
scripts/evaluation-operator-protection.sh build-release/bin/examples/binfhe/evaluation-operator-protection results/operator-protection decompose
scripts/evaluation-operator-protection.sh build-release/bin/examples/binfhe/evaluation-operator-protection results/operator-protection keyswitch
```

This evaluation details the execution latency and protection overhead of the performance-critical PBS operators across four schemes. It validates our scheme's protection-overhead optimization relative to others.

### Protected Operator Fault-Detection Reliability

Run the following commands to build and execute the operator-level fault-detection evaluation:

```bash
cmake -S . -B build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_EXAMPLES=ON

cmake --build build-release --target evaluation-operator-reliability -j

chmod +x scripts/evaluation-operator-reliability.sh

scripts/evaluation-operator-reliability.sh build-release/bin/examples/binfhe/evaluation-operator-reliability results/operator-reliability ntt
scripts/evaluation-operator-reliability.sh build-release/bin/examples/binfhe/evaluation-operator-reliability results/operator-reliability intt
scripts/evaluation-operator-reliability.sh build-release/bin/examples/binfhe/evaluation-operator-reliability results/operator-reliability vcmm
scripts/evaluation-operator-reliability.sh build-release/bin/examples/binfhe/evaluation-operator-reliability results/operator-reliability decompose
scripts/evaluation-operator-reliability.sh build-release/bin/examples/binfhe/evaluation-operator-reliability results/operator-reliability keyswitch
```

This evaluation injects transient single-bit-flip faults into the protected operator implementations. Results: `results/operator-reliability/<OPERATOR>/summary.csv`.

### Operator-Level Full Protection

Run the following commands to build and execute the end-to-end PBS full-protection evaluation:

```bash
cmake -S . -B build-release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_EXAMPLES=ON \
  -DWITH_PBS_OPERATOR_BREAKDOWN=ON

cmake --build build-release --target evaluation-pbs-operator-full-protection -j

chmod +x scripts/evaluation-pbs-operator-full-protection.sh

scripts/evaluation-pbs-operator-full-protection.sh \
  build-release/bin/examples/binfhe/evaluation-pbs-operator-full-protection \
  results/pbs-operator-full-protection
```

This evaluation compares OpenFHE's native PBS implementation (`No-Protection-PBS`) with `Full-Protection-PBS` for complete TFHE PBS. Results: `results/pbs-operator-full-protection/<SECURITY>/summary.csv`.

## License

The upstream OpenFHE code remains licensed under the
[BSD 2-Clause License](LICENSE).

Original ResiliTFHE contributions are subject to
[LICENSE-ResiliTFHE](LICENSE-ResiliTFHE).
