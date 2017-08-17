Single Value Properties are properties that can only have one value. These will return the most recently set value in **Smart Mode** only.

## Worked Example

First we load the misc model in. This defines the concept `single value property`.

```
perform load sentences from url ‘./ce/general/model/misc_model.ce’.
```

Next we conceptualise our concept.

```
conceptualise a ~ robot ~ R that
    has the value S as ~ sentient ~ and
    has the value E as ~ evil ~ and
    has the value V as ~ speed ~.
```

Then we define which property concepts we want to be a `single value property`.

In this case we only want `sentient` and `evil` to be single value properties.

```
the property concept ‘robot:sentient:value’ is a single value property.
the property concept ‘robot:evil:value’ is a single value property.
```

Finally, we define an instance.

```
there is a robot named C3PO that
    has the value true as sentient and
    has the value false as evil and
    has the value "10.342" as speed.
```

Now, if we do an API call to [http://localhost:8080/ce-store/instances/C3PO?mode=smart](http://localhost:8080/ce-store/instances/C3PO?mode=smart) we will get the following response.

```
{
  "_type": "instance",
  "_style": "full",
  "_id": "C3PO",
  ...
  "sentient": "true",
  "evil": "false",
  "property_values": {
    "speed": [
      "10.342"
    ]
  },
  ...
}
```

Single value properties will be placed on the root object, other properties will be placed inside `property_values` and returned as an array.

Lets try update our instance.

```
the robot C3PO
    has the value true as evil and
    has the value "12.012" as speed.
```

Now when we rerun our API request.

```
{
  "_type": "instance",
  "_style": "full",
  "_id": "C3PO",
  ...
  "sentient": "true",
  "evil": "true",
  "property_values": {
    "speed": [
      "10.342",
      "12.012"
    ]
  },
  ...
}
```

We can see `evil` has been updated, but only shows the latest value. Where as `speed` shows all values.

## Tips & Tricks

If you want all your properties returned in the same format we can use different stylings.

* `style=summary` will return all properties inside `property_values`.

   For example,
   ```
   "property_values": {
     "sentient": "true",
     "evil": "true",
     "speed": [
       "10.342",
       "12.012"
     ]
   }
   ```

* `style=normalised` will return all properties on the root object.

   For example,
   ```
   {
     "_id": "C3PO",
     "_concept": [
       "robot"
     ],
     "sentient": "true",
     "evil": "true",
     "speed": [
       "10.342",
       "12.012"
     ]
   }
   ```