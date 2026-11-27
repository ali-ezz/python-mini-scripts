# Python Mini Scripts

A few small Python scripts (Roman numerals, max, digits to words, dice, emoticons to emoji) with pytest tests.

[![Tests](https://github.com/ali-ezz/python-mini-scripts/actions/workflows/tests.yml/badge.svg)](https://github.com/ali-ezz/python-mini-scripts/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

```text
$ python from_roman_to_english.py XIV
14
$ python number_to_words.py 2024
two zero two four
$ python max_number.py
4
$ python sigma.py
sigma
$ python symbol_to_emoji.py
🙂 🙁
```

This output is from a real run of each script on 2026-11-27 (Python 3.14).

## What it does

- `from_roman_to_english.py`: converts a Roman numeral to an integer with `roman_to_int(s)`. Example: `python from_roman_to_english.py XIV` prints `14`.
- `max_number.py`: returns the largest item in a non-empty list with `find_max(numbers)`. It raises `ValueError` for an empty list. The script prints a fixed example (`4`).
- `number_to_words.py`: says each digit of a string as a word with `number_to_words(num_str)`. Example: `python number_to_words.py 2024` prints `two zero two four`. Any non-digit character becomes `!`.
- `roll_dice.py`: `Dice().roll(count=2)` returns a tuple of random six-sided dice results, for example `(1, 6)`.
- `sigma.py`: `build_sigma()` returns the fixed string `"sigma"`. It takes no input.
- `symbol_to_emoji.py`: `emojify_text(text)` replaces the emoticons `;)`, `:)`, `:(` and `:|` with emoji, and leaves other words unchanged. Example: `python symbol_to_emoji.py` prints `🙂 🙁`.

## Setup and run

Requires Python 3 (CI uses Python 3.12).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run a script with its file name, for example:

```bash
python from_roman_to_english.py MMXXVI
```

## Running the tests

```bash
pytest
```

The tests are in `tests/test_basic.py`. The GitHub Actions workflow in `.github/workflows/tests.yml` runs them on every push to `main` and on every pull request.

## Results

- The local run of `pytest` passed all 6 tests (Python 3.14.7, 2026-11-27).
- The GitHub Actions run of `.github/workflows/tests.yml` on Python 3.12 passed. The badge at the top shows the status of the latest run.

## What was checked, and what is not verified

- Checked: the 6 unit tests above, the GitHub Actions run on Python 3.12, and one manual run of each script (output shown at the top).
- Not verified: random output of `roll_dice.py` is not tested for fairness, and the scripts are not tested with inputs beyond the unit tests.

## Limitations

- `roman_to_int` does not check that the input is a valid Roman numeral. For example, `IIII` returns `4` and `IC` returns `99`.
- `number_to_words` reads one digit at a time. It does not spell whole numbers such as `twenty`.
- `symbol_to_emoji.py` knows only four emoticons.
- `roll_dice.py` uses the standard `random` module, which is not suitable for security-sensitive randomness.

## Project structure

```text
.
├── from_roman_to_english.py
├── max_number.py
├── number_to_words.py
├── roll_dice.py
├── sigma.py
├── symbol_to_emoji.py
├── tests/
│   └── test_basic.py
├── requirements.txt
├── pyproject.toml
└── .github/workflows/tests.yml
```

## Author and credits

Written by Ali Alyan. No external data sources are used.

## Contributing

See `CONTRIBUTING.md` for guidelines on submitting issues and pull requests.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file.
