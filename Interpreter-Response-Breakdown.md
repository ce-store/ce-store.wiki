## **POST** `/special/hudson/interpreter`

Must send a String body in the request.

The response from the interpreter is very variable, so here we will break down the different types that can be returned.

### response: Object
```
{
  "question": Object          // Information about the question
  "interpretations": Array    // Interpretation and matched entities
}
```

### response.question: Object

The `question` object will always return the whole string as `text` and an array of words as `words`.

```
{
  "text": String,   // The question string
  "words": Array    // Array of question words
}
```

### response.interpretations: Array

Currently this will **always** be an array of **one**.
```
[{
  "confidence": Number,   // Number between 0-100 representing % of words matched
  "explanation": String,  // Explanation of confidence
  "result": Object        // Result object, contains matched entities
}]
```

### response.interpretations.result: Object

```
{
  "properties": Array,   // List of matching properties
  "instances": Array,    // List of matching instances
  "specials": Array      // List of matching specials, eg. matched triples, multi-matches
}
```

### response.interpretations.result[properties/instances]: Array

These two arrays contain lists of objects describing the entities that match words and phrases from the question. They both have common properties.
```
{
  "phrase": String,          // Matching word or phrase from the question
  "start position": Number,  // Position of the first word of the phrase in the question
  "end position": Number,    // Position of the last word of the phrase in the question
  "entities": Array          // List of matching instance objects (in normalised style)
}
```

### response.interpretations.result.specials: Array

The `specials` array is more complex than `instances` or `properties`.

It can take 4 types: `number`, `matched-triple`, `multi-match` and `enumerated concept`.

#### Number

```
{
  "type": "number",          // Defines this as a number match
  "phrase": String,          // String representation of the matched number
  "start position": Number,  // Position of the first part of the phrase in the question
  "end position": Number     // Position of the last part of the phrase in the question
}
```

#### Matched Triple

Matched triples have a `predicate`, `subject instances` and/or `object instances`.

* A predicate defines the relationship between two entities, eg. `works for` in `Jane works for IBM`.

* A subject instance defines the subject of the relationship, eg. `Jane` in `Jane works for IBM`.

* An object instance defines the object of the relationship, eg. `IBM` in `Jane works for IBM`.

```
{
  "type": "matched-triple",  // Defines this as a matched triple
  "phrase": String,          // Matched phrase
  "start position": Number,  // Position of the first word of the phrase in the question
  "end position": Number,    // Position of the last word of the phrase in the question
  "predicate": {
    "phrase": String,
    "start position": Number,
    "end position": Number,
    "entities": Array        // List of matching instance objects (in normalised style)
  },
  "subject instances": [
    {
      "phrase": String,
      "start position": Number,
      "end position": Number,
      "entities": Array      // List of matching instance objects (in normalised style)
    }
  ],
  "object instances": [
    {
      "phrase": String,
      "start position": Number,
      "end position": Number,
      "entities": Array      // List of matching instance objects (in normalised style)
    }
  ]
}
```

#### Multi Match

A multi-match occurs when two or more matched instances are linked by a common instance. The common instance **must** be a `multimatch thing` for it to appear in the response.

```
{
  "type": "multi-match",     // Defines this as a matched triple
  "phrase": String,          // Matched phrase
  "start position": Number,  // Position of the first word of the phrase in the question
  "end position": Number,    // Position of the last word of the phrase in the question
  "instances": [
    {
      "phrase": String,          // Matched sub-phrase
      "start position": Number,  // Position of the first word of the sub-phrase
      "end position": Number,    // Position of the last word of the sub-phrase
      "entities": Array          // List of matching instance objects (in normalised style)
    }
  ],
  "multi-match instance": Object // Common instance linked by the matched instances
}
```

#### Enumerated Concept

An enumerated concept occurs when a [number](https://github.com/ce-store/ce-store/wiki/Interpreter-Response-Breakdown#number) and a concept occur in sequence.

```
{
  "type": "enumerated-concept",  // Defines this as an enumerated concept
  "phrase": String,              // Matched phrase
  "start position": Number,      // Position of the first word of the phrase in the question
  "end position": Number,        // Position of the last word of the phrase in the question
  "number": String,              // String representation of the matched number
  "concepts": [
    {
      "phrase": String,          // Matched concept sub-phrase
      "start position": Number,  // Position of the first word of the sub-phrase
      "end position": Number,    // Position of the last word of the sub-phrase
      "entities": Array          // Array of matching concept objects
    }
  ]
}
```

# Example full response

#### **POST** `/special/hudson/interpreter`
#### Body: `is anyone married to Jane who works for IBM`

```
{
  "question": {
    "text": "is anyone married to Jane who works for IBM",
    "words": [
      "is",
      "anyone",
      "married",
      "to",
      "Jane",
      "who",
      "works",
      "for",
      "IBM"
    ]
  },
  "interpretations": [
    {
      "confidence": 44,
      "explanation": "The words 'is', 'anyone', 'married', 'to', 'who' were not matched",
      "result": {
        "properties": [
          {
            "phrase": "works for",
            "start position": 6,
            "end position": 7,
            "entities": [
              {
                "_id": "person:works for:company",
                "_concept": [
                  "object property",
                  "meaning",
                  "concept",
                  "relation concept",
                  "property concept"
                ],
                "property name": "works for",
                "domain": "person",
                "range": "company"
              }
            ]
          }
        ],
        "instances": [
          {
            "phrase": "jane",
            "start position": 4,
            "end position": 4,
            "entities": [
              {
                "_id": "Jane",
                "_concept": [
                  "woman",
                  "person",
                  "multimatch thing"
                ],
                "is married to": "James"
              }
            ]
          },
          {
            "phrase": "ibm",
            "start position": 8,
            "end position": 8,
            "entities": [
              {
                "_id": "IBM",
                "_concept": [
                  "company"
                ]
              }
            ]
          }
        ],
        "specials": [
          {
            "type": "matched-triple",
            "phrase": "jane works for ibm",
            "start position": 4,
            "end position": 8,
            "predicate": {
              "phrase": "works for",
              "start position": 6,
              "end position": 7,
              "entities": [
                {
                  "_id": "person:works for:company",
                  "_concept": [
                    "object property",
                    "meaning",
                    "concept",
                    "relation concept",
                    "property concept"
                  ],
                  "property name": "works for",
                  "domain": "person",
                  "range": "company"
                }
              ]
            },
            "subject instances": [
              {
                "phrase": "jane",
                "start position": 4,
                "end position": 4,
                "entities": [
                  {
                    "_id": "Jane",
                    "_concept": [
                      "woman",
                      "person",
                      "multimatch thing"
                    ],
                    "is married to": "James"
                  }
                ]
              }
            ],
            "object instances": [
              {
                "phrase": "ibm",
                "start position": 8,
                "end position": 8,
                "entities": [
                  {
                    "_id": "IBM",
                    "_concept": [
                      "company"
                    ]
                  }
                ]
              }
            ]
          },
          {
            "type": "multi-match",
            "phrase": "jane ibm",
            "start position": 4,
            "end position": 8,
            "instances": [
              {
                "phrase": "jane",
                "start position": 4,
                "end position": 4,
                "entities": [
                  {
                    "_id": "Jane",
                    "_concept": [
                      "woman",
                      "person",
                      "multimatch thing"
                    ],
                    "is married to": "James"
                  }
                ]
              },
              {
                "phrase": "ibm",
                "start position": 8,
                "end position": 8,
                "entities": [
                  {
                    "_id": "IBM",
                    "_concept": [
                      "company"
                    ]
                  }
                ]
              }
            ],
            "multi-match instance": {
              "_id": "James",
              "_concept": [
                "person",
                "man",
                "multimatch thing"
              ],
              "age": "49",
              "social security number": "def456",
              "works for": "IBM",
              "is the brother of": [
                "John",
                "David"
              ],
              "suffers from": "c1",
              "is the sibling of": "John",
              "is the uncle of": "Jean",
              "is closely related to": "Jean",
              "is married to": "Jane"
            }
          }
        ]
      }
    }
  ]
}
```

[Back to API](https://github.com/ce-store/ce-store/wiki/Hudson-API)