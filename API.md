*This page is incomplete, for a older list of APIs run the CE Store and go to* `<YOUR_SERVER>/ce-store/doc/web_apis.html`.

# Instances

Options
* [URL Parameters](#url-parameters)

API Paths
* [GET /instances](#get-instances)
* [DELETE /instances](#delete-instances)
* [GET    /instances/{id}](#get-instancesid)
* [GET    /instances/{id}/references](#get-instancesidreferences)

### URL Parameters

| Name                  | Type          | Description  |
| ---------             | ------------- | ------------ |
| style                 | string        | Options: `summary`, `full`, `normalised` |
| mode                  | string        | Options: `smart`
| steps                 | number        | How many steps to take in returning referenced instances |
| limitRelationships    | string        | Comma seperated list of relationships to follow, eg. `location,age` |
| referringInstances    | boolean       | Return referring instances |
| relatedInstances      | boolean       | Return related instances |

### GET /instances

Get array of all instances

**Default:** `style` = `summary` (unlike `/instances/{id}`)

### DELETE /instances

Delete all instances

### GET /instances/{id}

Get instance identified by `id`

**Response Object**

| Property Name             | Type          | Definition    |
| ---------                 | ------------- | ------------- |
| `_type`                   | string        | Type of CE entity returned, eg. `instance` |
| `_style`                  | string        | Options: `summary`, `full` (**default**), `normalised` |
| `_id`                     | string        | ID of the instance |
| `_created`                | number        | Timestamp of creation |
| `_shadow`                 | boolean       | |
| `_label`                  | string        | |
| `direct_concept_names`    | array         | List of explicitly defined concept names |
| `inherited_concept_names` | array         | List of inherited concept names |
| `property_values`         | object        | Defines the values of the properties. Object with property names as keys and array of property values as values |
| `property_types`          | object        | Defines the types of the properties. Object with property names as keys and `D` (*...*) or `O` (*Object*) as values.
| `property_rationale`      | object        | **Only returned in `full` style** |
| `primary_sentence_count`  | number        | Number of sentences with the instance as the subject |
| `secondary_sentence_count` | number       | Number of sentences that mention the instance |

**Example**  
`GET /instances/Bob`
```
{
  "_type": "instance",
  "_style": "full",
  "_id": "Bill",
  "_created": 1470735049326,
  "_shadow": false,
  "_label": "Bill",
  "direct_concept_names": [...],
  "inherited_concept_names": [...],
  "property_values": {...},
  "property_types": {...},
  "primary_sentence_count": 5,
  "secondary_sentence_count": 4
}
```

**Normalised Response Object**

| Property Name             | Type          | Definition    |
| ---------                 | ------------- | ------------- |
| `_id`                     | string        | ID of the returned entity |
| `_concept`                | array         | List of concept names |
| `{property_name}`         | string/array  | Value for specified property name, multiple values returned as array |

**Example**  
`GET /instances/Bob?style=normalised`
```
{
  "_id": "Bill",
  "_concept": [...],
  "age": "80",
  "social security number": "pqr678",
  "is the parent of": "John",
  "is closely related to": [...]
}
```

**Smart Mode Response Object**

Property values are returned as the Object type they were defined as.

**Example**  
`GET /instances/Bob?mode=smart`
```
{
  "_type": "instance",
  "_style": "full",
  "_id": "Bill",
  ...
  "property_values": {
    "age": 80,
    "adult": true
  },
  ...
}
```

This is assuming `age` has been defined as an Integer and `adult` has been defined as a Boolean.

These two properties will now be returned as their respective types. 

*In Javascript all numbers are Doubles. However Integers, Floats and Doubles will be differentiated under the covers in the CE-Store.*

This mode can be combined with different styles in the API.

### GET /instances/{id}/references

Get all the instances that refer to instance identified by `id`, and the property in which they refer to it	

**Response Object**

| Property Name             | Type          | Definition    |
| ---------                 | ------------- | ------------- |
| `results`                 | array         | List of result objects, each with `instance_name` and `property_name` |
| `instance_name`           | string        | ID of instance results refer to

**Example**  
`GET /instances/Bob/references`
```
{
  "results": [
    {
      "instance_name": "John",
      "property_name": "is closely related to"
    },
    {
      "instance_name": "Maggie",
      "property_name": "is closely related to"
    },
    {
      "instance_name": "report 3",
      "property_name": "mentions"
    }
  ],
  "instance_name": "Bill"
}
```

