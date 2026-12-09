# FreeWavm
FreeWavm: Fuzzing WebAssembly Runtime via Structure-Aware Mutation

## Architecture
1. `pymodules/python-mutators`: The main file of FreeWavm
2. `pymodules/wasm`: The implementation of WebAssembly module parser
3. `pymodules/mutator`: The mutators of FreeWavm

## Quick Start

### Compiling
```
make -j$(nproc)
```

### Running

```
AFL_PYTHON_ONLY=1 AFL_PYTHON_MODULE="pymodules.python-mutators" PYTHONPATH=. ./afl-fuzz -m none -t 500+ -i [input directory with test cases] -o [output directory for fuzzer results] [path to the vm] @@
```

## WebAssembly Corpus
We make our WebAssembly corpus publicly available. [Download](https://drive.google.com/file/d/1eJgGMeEd4dg_RvuSOXP3zQrnxWEBdChJ/view?usp=sharing)


## Bug Confirmation
1. Feed the corresponding test inputs [test cases] to the target WebAssembly runtime [path to the vm]
2. Check the reported bug information.

## Citation

The BibTeX below is the original Google Scholar export.

[Published paper](https://doi.org/10.1145/3728877) · [Google Scholar](https://scholar.google.com/scholar?q=%22FreeWavm%3A+Enhanced+WebAssembly+Runtime+Fuzzing+Guided+by+Parse+Tree+Mutation+and+Snapshot%22)

```bibtex
@article{qian2025freewavm,
  title={FreeWavm: Enhanced WebAssembly Runtime Fuzzing Guided by Parse Tree Mutation and Snapshot},
  author={Qian, Peng and Ying, Xinlei and Wang, Jiashui and Liu, Long and Zhang, Lun and Chen, Jianhai and He, Qinming},
  journal={Proceedings of the ACM on Software Engineering},
  volume={2},
  number={ISSTA},
  pages={159--181},
  year={2025},
  publisher={ACM, New York, NY, USA}
}
```
