# Install
Dependencies:
- lark: `pip install lark`
- yaml: `pip install PyYAML`

CP also requires:
- ortools (for CP): `pip install ortools`

SMT also requires:
- z3 (for SMT): `pip install z3-solver`

SAT also requires:
- python-sat: `pip install python-sat` 
- sympy: `pip install sympy`

# Usage
CNLWizard is a two-phase tool. 
The first phase generates grammar and Python functions
```
python3 src/main.py -g {YAML}`
```
where YAML is the file containing the CNL specification in YAML format.

Compile the CNL
```
python3 src/main.py -c {GRAMMAR} {PY_FUNCTIONS} {CNL}
```
where GRAMMAR is the generated grammar in Lark format, PY_FUNCTIONS is the file containing the implemented Python functions, and CNL is the CNL text that will be translated.