## Prerequisites

  * Install the CE Store
  * Install a server to run it on

## What is a model?

A model contains all the information about the data loaded into the CE Store. It is built from **sentences** which contain **concepts** and **instances**.

A **sentence** always ends with a full stop.  
A **concept** defines a type of instance.  
An **instance** is a single occurrence of that concept. 

Lets take an example **sentence**:

```
there is a person named Bill.
```

`person` is a concept name. You can have multiple instances of a concept.  
`Bill` is an instance name. There can only be one `Bill`.

A concept can have multiple properties. These are properties that can be available on any instances of the concept. Extending our sentence:

```
there is a person named Bill that 
  has '80' as age.
```

Now we know `Bill` has `80` as his `age`. `age` is the property name and `80` is the property value.

The medicine sentence set contains a series of sentences just like our example. When this gets loaded into the CE Store links are formed between sentences to build the model. This will become clear as our example continues.

Instead of using a number as the property value, we can also use other instances.

```
there is a person named John.

there is a person named Bill that 
  has '80' as age and
  is the parent of 'John'.
```

Now we have two instances of the concept `person`: `John` and `Bill`.

`John` and `Bill` are instance names.  
`is the parent of` is a property.  
`John` is the property value.

When the model is built, the CE Store recognises that `John` is an instance and creates a link between the two instances using the property `is the parent of`.

## Building the model

Open the Engineering Panel at `<SERVER>/ce-store/ui`.

![Engineering Panel](http://ce-store.github.io/i/ui.png)

The CE Store comes with a sample set of CE sentences to build a model about medical data and populate the store with instances of the concepts in the model.

The available sentence sets are shown in the Model Operations box on the left panel. Under `Basic Sentence Sets` click `Medicine` to build this model.

Building a new model will remove any previous models in the CE Store. You will see a notification: 

```
This will empty the contents of the CE store and all current data will be lost.  Are you sure?
```
 
Click `Yes`. 

Once the model has been build you should receive another notification:

```
Result of CE sentence loading:
   15 commands executed
   471 valid sentences
```

Click `OK`.

You now have the Medicine model loaded into the CE Store.

## Exploring the model

Click `Concepts` in the Model Operations box. You should see a list of all the concepts loaded into the model.

![Concepts](http://ce-store.github.io/i/concepts.png)