Typed models let you define properties as types of `integer`, `float`, `double`, `boolean` and `string`. When queried in **Smart Mode**, these properties will be returned as their respective types instead of as Strings.

## Worked Example

First we load the type model in. This defines the concepts `integer`, `float`, `double`, `boolean` and `string`.

You can view this file [here](https://github.com/ce-store/ce-store/blob/master/src/main/webapp/ce/general/model/type_model.ce).

```
perform load sentences from url ‘./ce/general/model/type_model.ce’.
```

Next we conceptualise our concept with properties using the new concept types.

```
conceptualise a ~ robot ~ R that
    has the boolean S as ~ sentient ~ and
    has the boolean E as ~ evil ~ and
    has the integer L as ~ number of languages ~ and
    has the float V as ~ speed ~ and
    has the double M as ~ measurement ~.
```

Finally, we define an instance using these new concept types.

```
there is a robot named C3PO that
    has the boolean true as sentient and
    has the boolean false as evil and
    has the integer 6000000 as number of languages and
    has the float “10.342” as speed and
    has the double “0.956472358261394703124102" as measurement.
```

Now, if we do an API call to [http://localhost:8080/ce-store/concepts/robot/instances?mode=smart](http://localhost:8080/ce-store/concepts/robot/instances?mode=smart) we will get the following response.

**You must use the query parameter `mode=smart` to get typed properties**

```
[{
  "_type": "instance",
  "_style": "summary",
  "_id": "C3PO",
  ...
  "property_values": {
    "sentient": [ true ],
    "evil": [ false ],
    "number of languages": [ 6000000 ],
    "speed": [ 10.342 ],
    "measurement": [ 0.9564723582613947 ]
  },
  ...
}]
```

Previously the returned JSON `property_values` arrays would always be returned as strings, but now they will be returned as JSON booleans, numbers or strings.

Each of the property values are returned as arrays despite there only being one value. To have these returned as single values instead of arrays we can use [Single Value Properties](https://github.com/ce-store/ce-store/wiki/Single-Value-Properties) or [Normalised Style](https://github.com/ce-store/ce-store/wiki/Typed-Models#normalised-style-response-example) (below).

### Normalised style response example

Using the same model, if we query [http://localhost:8080/ce-store/concepts/robot/instances?mode=smart&style=normalised](http://localhost:8080/ce-store/concepts/robot/instances?mode=smart&style=normalised) we get the following.

```
[{
  "_id": "C3PO",
  "_concept": [
    "robot"
  ],
  "sentient": true,
  "evil": false,
  "number of languages": 6000000,
  "speed": 10.342,
  "measurement": 0.9564723582613947
}]
```

**Note** that the properties are returned as properties on the root instead of in `property_values`. The value will only be an array if there is more than one property value.

## Gotchas

* Typed properties will be treated as their respective types under the covers in the Java code (eg. `float`, `double`, `integer`). However, in the returned JSON they will be returned as a `number`.

* `float` and `double` values need to be surrounded with double quotes eg. `"10.01"` because the full stop is a special character in CE.

* An `integer` passed the value of a `double` or `float` will be ignored **in smart mode**.

   For example,
   ```
   there is a robot named R2D2 that
     has the integer "1.1" as number of languages.
   ```
   results in
   ```
   "property_values": {
     "number of languages": []
   }
   ```

* A `boolean` passed the value of a non-boolean will be set to false **in smart mode**.

   For example,
   ```
   there is a robot named BB8 that
       has the boolean "who knows" as sentient.
   ```
   results in
   ```
   property_values": {
     "sentient": [
       false
     ]
   }
   ```

