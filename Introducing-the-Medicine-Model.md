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

The medicine sentence set contains a series of sentences just like our example. When this gets loaded into the CE Store relationships are formed between sentences to build the model. This will become clear as our example continues.

Instead of using a number as the property value, we can also use other instances.

```
there is a person named John.

there is a person named Bill that 
  has '80' as age and
  is the parent of John.
```

Now we have two instances of the concept `person`: `John` and `Bill`.

`John` and `Bill` are instance names.  
`is the parent of` is a property.  
`John` is the property value.

When the model is built, the CE Store recognises that `John` is an instance and creates a relationship between the two instances using the property `is the parent of`.

## Building the model

Open the Engineering Panel at `<SERVER>/ce-store/ui`.

![Engineering Panel](http://ce-store.github.io/i/ui.png)

The CE Store comes with a sample set of CE sentences to build a model about medical data and populate the store with instances of the concepts in the model.

The available sentence sets are shown in the Model Operations box on the left panel. Under `Basic Sentence Sets` click `Medicine` to build this model. This loads all CE sentences from the [medicine directory](https://github.com/ce-store/ce-store/tree/master/WebContent/ce/medicine) using a [loading file](https://github.com/ce-store/ce-store/blob/master/WebContent/ce/medicine/cmd/med_load.cecmd).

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

### The person concept

Click `Concepts` in the model operations box. You should see a list of all the concepts that have been loaded into the model.

![Concepts](http://ce-store.github.io/i/concepts.png)

Scroll down and find `person`.  
Click `person`.

The object pane on the right should be filled out with information about the `person` concept.

![Concept Details](http://ce-store.github.io/i/concept_details.png)

You can see the concept name, parent and children concepts, and properties. Concepts are hierarchical and can inherit properties from their parents. In this example, every instance of `person` will also be a `thing` and every `man`, `woman` and `patient` will also be a `person` and a `thing`.

Now go back to the list of concepts. Click the `(9)` next to `person`.  
The `(9)` means there are 9 instances of the concept `person`.  

The working area in the middle should now be filled with a table showing the instances of `person`.

![Instances](http://ce-store.github.io/i/instances.png)

You can see that `Bill` and `John` from the earlier example are listed.

### Bill

Clicking on `Bill` in the working area will bring up details about `Bill` in the object pane on the right.

<img src="http://ce-store.github.io/i/bill.png" width=400>

Here is an explanation of that table:

|                        |               | Description   |
| ---------------------- | ------------- | ------------- |
| name                   | `Bill`        | Instance name |
| direct concepts        | <ul><li>`person`</li></ul> | List of concept names - an instance can have multiple concepts. Links to concept details for `person`. |
| inherited concepts     | <ul><li>`thing`</li></ul>  | Parents of the concept names - concepts are hierarchical and can inherit properties from their parents. Links to concept details for `thing`. |
| age                    | 80            | Property and value |
| social security number | pqr678        | Property and value |
| is the parent of       | `John`        | Property and value. Links to `John` instance |
| is closely related to  | <ul><li>`Maggie`</li><li>`John`</li></ul> | Property and value. Links to `Maggie` and `John` instances |
| primary sentences      | `5`           | Links to primary sentences relating to `Bill`. Primary sentences will begin `the person Bill`.  |
| secondary sentences    | `3`           | Links to secondary sentences relating to `Bill`. Secondary sentences will have Bill as a property 
| all sentences          | `8`           | Links to all sentences relating to `Bill` |  
| actions                | <ul><li>`Use CE`</li><li>`List references`</li><li>`Show in network`</li></ul> | Actions that can be taken on the instance `Bill`. `Use CE` will allow you to add new CE sentences relating to `Bill`. `List references` will show all instances referring to `Bill` in the working area. `Show in network` will draw a graph of the relationships around `Bill`. |  

Try clicking through some of the links to explore the model.

## Adding to the model

Now we're going to add to the model by writing CE sentences. Adding sentences through the Engineering Panel will not write CE to file, so if we reload the Medicine model after adding sentences they will ***not*** be persisted. However it is a good way of testing CE sentences are correct before copying them into your files.

Either click `Use CE` in the instance of `Bill` or click `Add CE` in the model operations panel.

Enter the sentence:

```
the person Bill is a patient and suffers from the cancer c1.
```

Click `Save CE sentence(s)`. The resulting popup should say that 1 valid sentence has been added to the model.  
Click `Bill` to refresh his details in the object pane on the right.  

Bill should now have a new direct concept `patient` and property `suffers from` linking to value `c1`.

This sort of sentence is called a **fact**.  
You can continue to add facts to the model this way, or find the [facts file](https://github.com/ce-store/ce-store/blob/master/WebContent/ce/medicine/facts/med_scenario.ce) relating to the model and write your new facts in there. After adding new facts to the facts file you will have to reload the medicine model in the Engineering Panel to load the updates.