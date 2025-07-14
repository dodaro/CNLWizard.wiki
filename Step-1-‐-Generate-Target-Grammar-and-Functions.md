## Defining a grammar rule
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

## Target languages
It is possible to define different target formalisms, which share the same grammar but different Python function implementations. 
```yaml
start:
    syntax: (proposition ".")*
    target: [asp, cp, smt]
```
With this example, CNLWizard generates three different Python files for the three target formalisms: `asp`, `cp`, `smt`.

## Importing rules
First, you have to add to the command line the following flag:
```bash
-i import_folder
``` 
where `import_folder` is the folder containing your implementations.
The syntax to import rules is:
```yaml
import:
  - from: cnl_wizard
    rules:
      - rule_name
    target: [target_lang]
    source: [source_lang]
  - from: lib
    rules:
      - test
    target: [target_lang]
    source: [lib_lang]
```
With `from` you declare which file to import from, and it must be contained in the folder passed in the command (`cnl_wizard` is used to import from internal libraries, so it must not be in the folder).
`rules` is used for the name of the rules to be imported.
`target` is your target language,
` source` is the target declared in the file you want to import from. 
In the example, from `cnl_wizard` the `rule_name` rule is imported and it is imported from `source_lang` (so that we have the corresponding Python function) for my `target_lang` language. 

For Python functions, the tool expects that there is a Python file in the directory with a name corresponding to the source requested in the YAML.
In the example in `import_folder/lib.yaml`, there must be `lib_lang` as target defined in the yaml and the file `py_lib_lang.py` (the prefix `py_` is optional) for the Python functions.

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

## Operation keyword
```yaml
operation:
  - name: math
    operators:
      sum: '+'
      difference: '-'
    syntax: '"The" math_operator "between" math_operand "and" math_operand'
```
This command is similar to the definition of a new non-terminal symbol. However, it additionally requires the `operators` keyword containing a mapping between the CNL expression and the corresponding translation. Then, the tool will generate an already implemented Python function.
E.g.:
```
The sum between 1 and 2
```
is converted into:
```
1+2
```

## Entity and attribute keywords
```yaml
entity:
  - name: simple_entity

attribute:
  - name: attribute
```
`entity` and `attribute` are two special keywords that come already implemented, both in the grammar syntax and in the Python function.
The syntax can be overridden as needed by adding the `syntax` keyword in the definition.
In the following, the corresponding generated EBNF grammar:
```ebnf
simple_entity: ("A" | "An" | "a" | "an")? string attribute
entity: simple_entity
attribute: "with" ("a" | "an")? string "equal to"? (string | number)
```
