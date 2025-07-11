# Defining a grammar rule
Each grammar begins with the `start` rule. Below is an example of a simple grammar definition:
```yaml
start:
  syntax: (proposition ".")+

proposition:
    syntax: '"There is a" string'
```
In this example, CNLWizard generates two grammar rules: `start` and `proposition`. To define a new rule, simply add a new dictionary entry where the key is the rule name, and the nested `syntax` key defines the rule body. The `syntax` supports [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form).

* `string`, `word`, `int`, `float`, and `number` are already defined rules supporting the corresponding type.
* `string`: supports a mixed case string with digits and underscore ("_")
* `word`: same as string but starts with a lowercase letter
* `int`: an integer number
* `float`: a float number
* `number`: an int or float