# smartypants-blood: a port of the Python library smartypants in Blood

smartypants-blood is an independent port of part of the Python library [smartypants](https://github.com/justinmayer/smartypants.py) 2.0.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: curly quotes, dashes and ellipses for HTML text. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`smartypants` with all options of `Attr`, the `convert_` functions and `process_escapes`

**Limits:** The list of tags to skip can't be changed. When a quote stands next to a character that is not Latin, Greek, Cyrillic, Armenian, Hebrew, Chinese, Japanese, Korean or common punctuation, the port refuses the text.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/smartypants-blood.git
cd smartypants-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("smartypants")
```

## Tests

3 tests in Blood, and 6249 cases with the same result as the original. The port refused 2 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| A web page of 9 KB | 0.74 | 0.0211 | 35 times faster |
| 50 short lines | 2.13 | 0.156 | 14 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can smartypants-blood replace the Python library smartypants?

Only for the part it covers: `smartypants` with all options of `Attr`, the `convert_` functions and `process_escapes`. The list of tags to skip can't be changed. When a quote stands next to a character that is not Latin, Greek, Cyrillic, Armenian, Hebrew, Chinese, Japanese, Korean or common punctuation, the port refuses the text. For input it does not cover it stops with an error. You build it yourself, and importing smartypants still loads the original.

### Is smartypants-blood faster than smartypants?

In the main task (A web page of 9 KB) this project measured 0.74 ms for the original and 0.0211 ms for the Blood version, which is 35 times faster. No measured task was slower.

### Does smartypants-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
