## Prerequisites

  * Install the CE Store
  * Install a server to run it on

## What is a model?

A model contains all the information about the data loaded into the CE Store. It consists of **concepts** and **instances**.

A **concept** defines a type of instance and an **instance** is a single occurrence of that concept. Lets take an example:

```
There is a person named Bill.
```

`person` is a concept name. You can have multiple instances of a concept.  
`Bill` is an instance name. There can only be one `Bill`.

A concept can have multiple properties. These are properties that can be available on any instances of the concept. Extending our example:

```
There is a person named Bill that 
  has '80' as age.
```

Now we know `Bill` has `80` as his `age`. `age` is the property name and `80` is the property value.

## Building the model

Open the Engineering Panel at `<SERVER>/ce-store/ui`.

![Engineering Panel](http://ce-store.github.io/i/ui.png)

The CE Store comes with a sample set of CE sentences to build a model about medical data and populate the store with instances of the concepts in the model.

The available sentence sets are shown in the Model Operations box on the left panel. Under `Basic Sentence Sets` click `Medicine` to build this model.