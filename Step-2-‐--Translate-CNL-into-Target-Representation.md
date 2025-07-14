Once the target grammar(s) and corresponding functions have been generated and implemented by the user, we can proceed with the translation step. First, CNLWizard pre-processes the input CNL. In this phase, it initializes the auxiliary data structures, i.e., signatures and substitutes the variables.
 
The signatures support the writing of the grammar and translation into the target formalism. They define the concepts of the problem and their structure, and then one can easily recall them with their defined structure in the propositions. On the other hand, variable substitution allows the
straightforward application of the same statement with different values. After the pre-processing, CNLWizard applies the generated grammar to parse the processed CNL and obtains an AST, which is evaluated according to the corresponding function, obtaining the corresponding CNL translated in the target representation.

## Signatures
The following grammar is supported for signatures:
```ebnf
signature_definition: ("A" | "An")? CNAME [typed_signature] "is identified by" signature_parameters [","? "and has" signature_parameters]
                typed_signature: "is" ("a"|"an")? CNAME "concept" ["that ranges from" NUMBER "to" NUMBER] ", and it"
                cnl_list_elem: NUMBER | CNAME
                             | cnl_list_elem "," cnl_list_elem -> cnl_list_elem_concat
                signature_parameters: "by"? ("a" | "an")? CNAME 
                                    | signature_parameters "," "and"? signature_parameters -> signature_parameters_concat
                cnl_list_definition: ("A" | "An") CNAME "is a list made of" cnl_list_elem
                ?definition.1: signature_definition | cnl_list_definition
```
An intuitive example is:
```
A node is identified by id.
```

Signatures are stored in a dictionary where the key is the signature name. You can retrieve signatures by querying `CnlWizardCompiler.signatures`:
```python
CnlWizardCompiler.signatures[signature_name]
```
This returns a Signature object, which has the following implementation:
```python
class Signature:
    def __init__(self, name: str, fields: dict):
        self.name = name
        self.fields = fields
        self.keys: list[str] = []
        self.type = ''
        self.lb = 0
        self.ub = 0

    def __str__(self):
        return f'{self.name}({",".join(map(str, self.fields.values()))})'
```

## Variable substitution
You can specify variables in the CNL, and if you specify their domain, they will be grounded. 
The following syntax is supported for specifying the variables domain:
```ebnf
proposition: any+ "," where_token
                any: /.+?/ 
                ?where_token.1: where_token_between | where_token_one_of | where_distinct | where_token "," where_token
                where_token_between: "where" LABEL "is" [respectively] "between" NUMBER "and" NUMBER 
                where_token_one_of: "where" LABEL "is" [respectively] "one" "of" (CNAME | NUMBER) (","? "and"? (CNAME | NUMBER))*
                where_distinct: "where" LABEL (","? "and"? LABEL)+ "are distinct"
                respectively: "respectively"
```

An intuitive example is:
```
There is a node with id equal to X, where X is between 1 and 8.
```
Then, this proposition, before being compiled, is converted into:
```
There is a node with id equal to X
There is a node with id equal to X
There is a node with id equal to X
There is a node with id equal to X
There is a node with id equal to X
There is a node with id equal to X
There is a node with id equal to X
There is a node with id equal to X
```