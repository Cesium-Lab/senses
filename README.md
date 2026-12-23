# Senses

DSP, audio analysis, computer vision, sensor characterization, and perception.
Reusable DSP here depends only on `core` (if anything), never on aerospace or
music code.

## Python: `cesium-senses` → `cesium.senses`

```
python/src/cesium/senses/dsp/
  filters.py          LPF
  frequency.py        freq_spectrum
docs/dsp/             signals notes and filter roadmap
examples/             notebooks (mini_filters.ipynb also needs cesium-core)
```

`cesium` is a PEP 420 namespace package; there is no `cesium/__init__.py`.

```sh
python -m pip install -e ./senses/python
python -m pip install -e ./core/python   # only for the examples
```

Migrated from `Cesium-Lab/gnc` (`py-gnc/cesium/signals`) with history preserved.
There are no unit tests yet (none existed in gnc).
