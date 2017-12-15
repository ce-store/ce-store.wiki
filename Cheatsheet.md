# Links

* [New Concept](https://github.com/ce-store/ce-store/wiki/cheatsheet#new-concept)
* [New Instance](https://github.com/ce-store/ce-store/wiki/cheatsheet#new-instance)
* [Extending an Instance](https://github.com/ce-store/ce-store/wiki/cheatsheet#extending-an-instance)
* [Queries](https://github.com/ce-store/ce-store/wiki/cheatsheet#queries)
* [Rules](https://github.com/ce-store/ce-store/wiki/cheatsheet#rules)
* [Negation](https://github.com/ce-store/ce-store/wiki/cheatsheet#negation)
* [Mathematical operations](https://github.com/ce-store/ce-store/wiki/cheatsheet#mathematical-operations)
  * [Counting](https://github.com/ce-store/ce-store/wiki/cheatsheet#counting)
  * [Summing](https://github.com/ce-store/ce-store/wiki/cheatsheet#summing)
* [Concatenation](https://github.com/ce-store/ce-store/wiki/cheatsheet#concatenation)
* [New Variables](https://github.com/ce-store/ce-store/wiki/cheatsheet#new-variables)
  * [Generate unique IDs](https://github.com/ce-store/ce-store/wiki/cheatsheet#unique-ids)
  * [Generate IDs using other instance names](https://github.com/ce-store/ce-store/wiki/cheatsheet/#generate-ids-using-other-instance-names)
  * [Reference the new instance](https://github.com/ce-store/ce-store/wiki/cheatsheet/#reference-the-new-instance)
* [Gotchas](https://github.com/ce-store/ce-store/wiki/cheatsheet#gotchas)

## New Concept

```
conceptualise a[n] ~ <CONCEPT_NAME> ~ <LETTER(S)> that
  is a <PARENT_CONCEPT> and
  has the value <LETTER(S)> as ~ <PROPERTY_NAME> ~ and
  ~ <PROPERTY_NAME> ~ the <CONCEPT_NAME> <LETTER(S)>.
```

#### Example

```
conceptualise a ~ man ~ M that
  is a person and
  has the value A as ~ age ~ and
  ~ is the sibling of ~ the person P.
```

## New Instance

```
there is a <CONCEPT_NAME> named '<INSTANCE_NAME>' that
  has ([the value] | the <CONCEPT_NAME>) '<PROPERTY_VALUE>' as <PROPERTY_NAME> and
  <PROPERTY_NAME> the <CONCEPT_NAME> '<PROPERTY_VALUE>'.
```

#### Example

```
there is a man named John that
  has '53' as age and
  has the colour 'Brown' as hair colour
  is the sibling of the person Jill.
```

## Extending an Instance

```
the <CONCEPT_NAME> '<INSTANCE_NAME>'
  has ([the value] | the <CONCEPT_NAME>) '<PROPERTY_VALUE>' as <PROPERTY_NAME> and
  <PROPERTY_NAME> the <CONCEPT_NAME> '<PROPERTY_VALUE>'.
```

#### Example

```
the man John
  has '53' as age and
  has the colour 'Brown' as hair colour
  is the sibling of the person Jill.
```

## Queries

```
[ <QUERY_NAME> ]
for which <VARIABLES> is it true that 
  ( there is a <CONCEPT_NAME> named <VARIABLE> ) and
  ( the <CONCEPT_NAME> <VARIABLE> is a <CONCEPT_NAME> ) and
  ( the <CONCEPT_NAME> <VARIABLE> <PROPERTY_NAME> the <CONCEPT_NAME> <VARIABLE> )
.
```

#### Example

```
[ Brother ]
for which V1 and V2 is it true that 
  ( there is a person named V1 ) and
  ( the person V1 is a man ) and
  ( the person V1 is the sibling of the person V2 )
.
```

## Rules

```
[ <RULE_NAME> ]
if
  ( there is a[n] <CONCEPT_NAME> named <LETTER(S)> ) and
  ( the <CONCEPT_NAME> <LETTER(S)> is a[n] <CONCEPT_NAME>) and
  ( the <CONCEPT_NAME> <LETTER(S)> has (the|no) <CONCEPT_NAME> <LETTER(S)> as <PROPERTY_NAME>) and
  ( the <CONCEPT_NAME> <LETTER(S)> <PROPERTY_NAME> (the|no) <CONCEPT_NAME> <LETTER(S)>) [and]
  ...
then
  ( there is a[n] <CONCEPT_NAME> named <LETTER(S)> ) and
  ( the <CONCEPT_NAME> <LETTER(S)> is a[n] <CONCEPT_NAME>) and
  ( the <CONCEPT_NAME> <LETTER(S)> has the <CONCEPT_NAME> <LETTER(S)> as <PROPERTY_NAME>) and
  ( the <CONCEPT_NAME> <LETTER(S)> <PROPERTY_NAME> the <CONCEPT_NAME> <LETTER(S)>) [and]
  ...
```

#### Example

```
[ Age ]
if
  ( the person P1 has the value V as social security number )
then
  ( the person P2 is a registered person )
.
```

```
[ Associates ]
if
  ( the person P1 is the associate of the person P2 )
then
  ( the person P2 is the associate of the person P1 )
.
```

### Negation

Negation can be used in the `if` statement of a rule (or in any query clause) as follows:

```
[ Value Negation ]
if
  ( the person P has no value V as age )
then
  ( the person P has the value 'unknown' as age)
.
```

```
[ Relation Negation in Object ]
if
  ( the person P1 is the sibling of no person P2 )
then
  ( the person P1 is an only child )
.
```
```
[ Relation Negation in Subject ]
if
  ( no person P1 is the sibling of the person P2 )
then
  ( the person P2 is an only child )
.
```

The examples above show that negation is indicated by the *no* keyword and can be applied to the subject or object in a query or rule clause.

## Mathematical Operations

Special markers can be used within CE queries (or rules) to count or sum values.  Counting will simply return a number which corresponds to the number of matches for that variable within the query, whereas summing will add all values together, which means that the values returned by that variable must be valid numeric values.  Warnings will be generated for any non-numeric values encountered, and 0 will be used for that match.

In summary: Use special operators in the list of variables to be returned (or in the conclusion clauses for rules) to indicate the need for counting or summing.  Count is indicated by '#' and Sum is indicated by '@'.

### Counting
```
[ Count Close Relations ]
for which P1, #P2 is it true that
  ( the person P1 is closely related to the person P2 )
.
```
In this example the # character in the list of variables to be returned in the query indicates that a count should be returned rather than the default which would be the instance ID for P2.

Note that the # should not be included in the clause itself because counting is done after the query is complete, and the variable value (P2) is required within the clause in order for the query to process correctly.

This can also be used in a rule, for example:
```
[ Count and Store Close Relations ]
if
  ( the person P1 is closely related to the person #P2 )
then
  ( the person P1 has P2 as description )
.
```

### Summing
```
[ Sum Close Relation Ages ]
for which P1 and @A is it true that
  ( the person P1 is closely related to the person P2 ) and
  ( the person P2 has the integer A as age )
.
```
In this example the @ character in the list of variables to be returned in the query indicates that the sum of all values for the variable 'A' should be returned rather than the default which would be the instance ID for A.

Note that the @ should not be included in the clause itself because counting is done after the query is complete, and the variable value (A) is required within the clause in order for the query to process correctly.

This can also be used in a rule, for example:
```
[ Sum and Store Close Relation Ages ]
if
  ( the person P1 is closely related to the person P2 ) and
  ( the person P2 has the integer A as age )
then
  ( the person P1 has the value @A as description )
.
```

## Concatenation

The `<>` operator allows you to concatenate instance names and text to create a new property value.

```
[ Concatenation ]
if
  ( the person P1 is the associate of the person P2 )
then
  ( the person P1 has P1 <> " associates with " <> P2 as description )
.
```

In this example, if `the person John is the associate of the person Kate` then `the person John has "John associates with Kate" as description`.

## New Variables

* [Generate unique IDs](https://github.com/ce-store/ce-store/wiki/cheatsheet#unique-ids)
* [Generate IDs using other instance names](https://github.com/ce-store/ce-store/wiki/cheatsheet/#generate-ids-using-other-instance-names)
* [Reference the new instance](https://github.com/ce-store/ce-store/wiki/cheatsheet/#reference-the-new-instance)

### Unique IDs

You may wish to create a new instance in the result of your rule (in the `then` statement). To create a new instance for each result of the rule we need to define a unique id.

```
[ Unique ID for each new instance ]
if
  ( there is a person named P )
then
  ( the wrapper ${{NEW}} has the person P as contents )
.
```

The special token `${{NEW}}` generates a unique ID for the new `wrapper` variable. 

**Gotcha:** However, this will generate a new `wrapper` instance for the same `person` each time the rule is run. For example, if `there is a person named John`, then `the wrapper 23 has the person John as contents`. If the rule was rerun later, the result would be `the wrapper 24 has the person John as contents`.

#### Generate IDs using other instance names

An alternative is to use another instance name within the new instance name.

```
[ Reference another instance in the new instance name ]
if
  ( there is a person named P )
then
  ( the wrapper #wrap_$P has the person P as contents )
.
```

The special token `#wrap` treats `wrap` as a constant that will exist in each resulting instance name.

The special token `$P` references the instance P and inputs the name of the `person` P into the resulting instance name.

Underscores are **required** to separate special tokens, but are removed from the final instance name. For example, if `there is a person John` then the result will be `the wrapper wrapJohn has the person John as contents` for every time the rule is run. 

**Gotcha:** There is currently no method of including underscores in the resulting instance name. This will be included in a future update.

### Reference the new instance

To reference the new instance in a later part of the rule you can name it:

```
[ Reference the new instance ]
if
  ( there is a person named P )
then
  ( the wrapper W_#wrap_$P has the person P as contents ) and
  ( the person P is related to the wrapper W )
.
```

Any letters found before the first `_` character (unless they begin with `#` or `$`) will be the reference name of the instance. For example, if `there is a person named John`, then `the wrapper wrapJohn has the person John as contents` as before, but also `the person John is related to the wrapper wrapJohn`.

## Gotchas

* Single quotes (`''`) are only needed around `<INSTANCE_NAME>` when the name is **more than one** word, eg. 'John Doe'.
* `<LETTER(S)>` is just a placeholder. It can use **any** letter and **does not** have to be unique.
* Query variables can be removed from the first line if you don't want them returned in the results.