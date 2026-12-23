# Senses

DSP, audio analysis, computer vision, sensor characterization, and perception.

Has `core` as a dependency.

```
python/src/cesium/senses/dsp/
  filters.py          LPF
  frequency.py        freq_spectrum
docs/dsp/             signals notes and filter roadmap
examples/             notebooks (mini_filters.ipynb also needs cesium-core)
```

```sh
python -m pip install -e ./senses/python
python -m pip install -e ./core/python   # only for the examples
```
