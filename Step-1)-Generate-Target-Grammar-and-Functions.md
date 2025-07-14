# Defining a grammar rule
Each grammar begins with the `start` rule. Below is an example of a simple grammar definition:
```yaml
start:
  syntax: (proposition ".")+

proposition:
    syntax: '"There is a" string'
```
In this example, CNLWizard generates two grammar rules: `start` and `proposition`. To define a new rule, simply add a new dictionary entry where the key is the rule name, and the nested `syntax` key defines the rule body. The `syntax` supports [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form).

The non-terminal symbols `string`, `word`, `int`, `float`, and `number` are already defined rules supporting the corresponding type.
* `string`: supports a mixed case string with digits and underscore ("_")
* `word`: same as string but starts with a lowercase letter
* `int`: an integer number
* `float`: a float number
* `number`: an int or float

Back to the example, executing the tool on that YAML config file will generate the grammar and a Python file containing the following code:
```python
from CNLWizard.cnl_wizard_compiler import CnlWizardCompiler


def start(*proposition):
    raise NotImplementedError


def proposition(string):
    raise NotImplementedError
```
These are the two grammar rules defined in the YAML file and require an implementation by the user.
Note that the non-terminal symbols are passed as arguments.

Finally, the grammar can recognize, e.g.: 
```
There is a node.
```

## Grouping rules
```yaml
start:
  syntax: (proposition ".")+

proposition:
  - name: fact
    syntax: '"There is a" string'

  - name: simple_proposition
    syntax: 'string "is a" string'
```
You can group rules under a common non-terminal symbol by providing a list. Each element must have a `name` and optionally a `syntax`.

Example of a recognized CNL:
```
There is a node.
Alice is a waiter.
```

## Concat keyword
Rules can be enriched with the `concat` keyword for concatenation.
```yaml
start:
  syntax: (proposition ".")+

proposition:
  - name: fact
    syntax: '"There is a" string'

  - name: simple_proposition
    syntax: 'string "is a" string'
    concat: ","
```
This allows to have a concatenation of `simple_prosition` with the comma symbol.
The `concat` will also generate an already implemented Python function that handles the concatenation. Obviously, it can be modified as needed.
```python
def simple_proposition_concat(*args): 
    res = ''
    for arg in args:
        res += arg + ' '
    return res
```

Example of CNL:
```
There is a node.
Alice is a waiter, John is a chef.
```