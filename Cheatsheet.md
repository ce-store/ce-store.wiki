# Links

* [New Concept](https://github.com/ce-store/ce-store/wiki/cheatsheet#new-concept)
* [New Instance](https://github.com/ce-store/ce-store/wiki/cheatsheet#new-instance)
* [Extending an Instance](https://github.com/ce-store/ce-store/wiki/cheatsheet#extending-an-instance)
* [Queries](https://github.com/ce-store/ce-store/wiki/cheatsheet#queries)
* [Rules](https://github.com/ce-store/ce-store/wiki/cheatsheet#rules)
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
  has [the value] '<PROPERTY_VALUE>' as <PROPERTY_NAME> and
  <PROPERTY_NAME> the <CONCEPT_NAME> '<PROPERTY_VALUE>'.
```

#### Example

```
there is a man named John that
  has '53' as age and
  is the sibling of the person Jill.
```

## Extending an Instance

```
the <CONCEPT_NAME> '<INSTANCE_NAME>'
  has the value '<PROPERTY_VALUE>' as <PROPERTY_NAME> and
  <PROPERTY_NAME> the <CONCEPT_NAME> '<PROPERTY_VALUE>'.
```

#### Example

```
the man John
  has '53' as age and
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
  ( the <CONCEPT_NAME> <LETTER(S)> is a[n] <CONCEPT_NAME>) and
  ( the <CONCEPT_NAME> <LETTER(S)> has (the|no) <CONCEPT_NAME> <LETTER(S)> as <PROPERTY_NAME>) and
  ( the <CONCEPT_NAME> <LETTER(S)> <PROPERTY_NAME> (the|no) <CONCEPT_NAME> <LETTER(S)>) [and]
  ...
then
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

#### Negation

Negation can be used in the `if` statement of a rule as follows:

```
[ Value Negation ]
if
  ( the person P has no value V as age )
then
  ( the person P has the value 'unknown' as age)
.
```

```
[ Relation Negation ]
if
  ( the person P1 is the sibling of no person P2 )
then
  ( the person P1 is an only child )
.
```

#### Concatenation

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

## Gotchas

* Single quotes (`''`) are only needed around `<INSTANCE_NAME>` when the name is **more than one** word, eg. 'John Doe'.
* `<LETTER(S)>` is just a placeholder. It can use **any** letter and **does not** have to be unique.
* Query variables can be removed from the first line if you don't want them returned in the results.