# fastdtw-blood: a port of the Python library fastdtw in Blood

fastdtw-blood is an independent port of part of the Python library [fastdtw](https://github.com/slaypni/fastdtw) 0.3.4 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: aligning two time series of different speed. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`fastdtw` and `dtw` for series of numbers or points, with any p-norm as distance

**Limits:** No distance functions written in Python. The original is its pure Python version, which pip installs when its C++ part is not built. The port keeps the search window as ranges and not as a set of cells, which explains part of the gain. Distances may differ in the last digits (1e-12).

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later, with NumPy. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/fastdtw-blood.git
cd fastdtw-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("fastdtw")
```

## Tests

4 tests in Blood, and 227 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Align two series of 1,000 values | 69 | 0.35 | 197 times faster |
| Exact alignment of 120 values | 33.8 | 0.101 | 335 times faster |
| Align two series of 3 values | 0.0457 | 0.0126 | 3.6 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can fastdtw-blood replace the Python library fastdtw?

Only for the part it covers: `fastdtw` and `dtw` for series of numbers or points, with any p-norm as distance. No distance functions written in Python. The original is its pure Python version, which pip installs when its C++ part is not built. The port keeps the search window as ranges and not as a set of cells, which explains part of the gain. Distances may differ in the last digits (1e-12). For input it does not cover it stops with an error. You build it yourself, and importing fastdtw still loads the original.

### Is fastdtw-blood faster than fastdtw?

In the main task (Align two series of 1,000 values) this project measured 69 ms for the original and 0.35 ms for the Blood version, which is 197 times faster. No measured task was slower.

### Does fastdtw-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
