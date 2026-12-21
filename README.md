# VOLTEX Calculator

A lightweight scientific calculator built with Python and Tkinter.

## Features

- Standard arithmetic: addition, subtraction, multiplication, division and modulo
- Scientific functions: `sin`, `cos`, `tan`, `sqrt`, `log`, `ln`, `abs`, `floor`, `ceil`, `factorial` and `exp`
- Constants: `pi` and `e`
- Degree (DEG) and Radian (RAD) angle modes
- Calculation history with result recall and clear option
- Copy result to clipboard
- Keyboard shortcuts: **Enter** to calculate and **Esc** to clear
- Safe expression evaluator using Python's `ast` module (does not use `eval()`)
- Dark interface with cyan accents

## Requirements

- Python 3
- Tkinter (usually included with Python; on Kali/Debian install it with `sudo apt install python3-tk`)

No third-party Python packages are required.

## Run

Clone the repository:

```bash
git clone https://github.com/venomx01-dev/VOLTEX-calculator.git
cd VOLTEX-calculator
```

Run the calculator:

```bash
python3 voltex_calculator.py
```

On Kali Linux or Debian, if Tkinter is missing:

```bash
sudo apt update
sudo apt install -y python3-tk
```

## Example expressions

Enter expressions using the function names shown below:

```text
sqrt(144)
sin(30)
log(100)
ln(e)
factorial(5)
pi * 2
```

Trigonometric functions use the selected angle mode (DEG or RAD).

## Safety

The calculator evaluates only a restricted set of numeric expressions, operators, constants and approved mathematical functions. It does not execute arbitrary Python code.

## License

No license file is currently specified in this repository. Unless a license is added, standard copyright restrictions apply.

---

**VOLTEX Calculator** — Python scientific calculator.
