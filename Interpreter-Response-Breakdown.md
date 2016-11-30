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

### response.interpretations.result[properties/instances/concepts]: Array

These three arrays contain lists of objects describing the entities that match words and phrases from the question. They both have common properties.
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

* A **predicate** defines the relationship between two entities, eg. `works for` in `Jane works for IBM`.

* A **subject** instance defines the subject of the relationship, eg. `Jane` in `Jane works for IBM`.

* An **object** instance defines the object of the relationship, eg. `IBM` in `Jane works for IBM`.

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

A multi match occurs when two or more matched instances are linked by a **common instance**. The common instance **must** be a `multimatch thing` for it to appear in the response.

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

# Example multimatch response

#### **POST** `/special/hudson/interpreter`
#### Body: `does Jean know anyone with c1`

This is an example from the Medicine model where nothing matches the model apart from the person `Jean` and the cancer `c1`. The question does not match any defined relationships, but the matched instances do have a **common instance**. This results in a multimatch.

```
{
  "question": {
    "text": "does Jean know anyone with c1",
    "words": [
      "does",
      "Jean",
      "know",
      "anyone",
      "with",
      "c1"
    ]
  },
  "interpretations": [
    {
      "confidence": 33,
      "explanation": "The words 'does', 'know', 'anyone', 'with' were not matched",
      "result": {
        "instances": [
          {
            "phrase": "jean",
            "start position": 1,
            "end position": 1,
            "entities": [
              {
                "_id": "Jean",
                "_concept": [
                  "woman",
                  "person",
                  "patient",
                  "multimatch thing"
                ],
                "age": "21",
                "social security number": "ghi789",
                "is the aunt of": [
                  "Max",
                  "Nellie"
                ],
                "presents with": "l1",
                "is the sibling of": "David",
                "is closely related to": [
                  "James",
                  "Max",
                  "John",
                  "Fred",
                  "Nellie"
                ]
              }
            ]
          },
          {
            "phrase": "c1",
            "start position": 5,
            "end position": 5,
            "entities": [
              {
                "_id": "c1",
                "_concept": [
                  "disease",
                  "cancer"
                ]
              }
            ]
          }
        ],
        "specials": [
          {
            "type": "multi-match",
            "phrase": "jean c1",
            "start position": 1,
            "end position": 5,
            "instances": [
              {
                "phrase": "jean",
                "start position": 1,
                "end position": 1,
                "entities": [
                  {
                    "_id": "Jean",
                    "_concept": [
                      "woman",
                      "person",
                      "patient",
                      "multimatch thing"
                    ],
                    "age": "21",
                    "social security number": "ghi789",
                    "is the aunt of": [
                      "Max",
                      "Nellie"
                    ],
                    "presents with": "l1",
                    "is the sibling of": "David",
                    "is closely related to": [
                      "James",
                      "Max",
                      "John",
                      "Fred",
                      "Nellie"
                    ]
                  }
                ]
              },
              {
                "phrase": "c1",
                "start position": 5,
                "end position": 5,
                "entities": [
                  {
                    "_id": "c1",
                    "_concept": [
                      "disease",
                      "cancer"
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
              "is the brother of": [
                "John",
                "David"
              ],
              "suffers from": "c1",
              "is the sibling of": "John",
              "is the uncle of": "Jean",
              "is closely related to": "Jean"
            }
          }
        ]
      }
    }
  ]
}
```

# Example matched triple response

#### **POST** `/special/hudson/interpreter`
#### Body: `what does James suffer from`

This is an example from the Medicine model where the **predicate** `suffers from` and **subject** `James` are matched. This results in a matched triple, implying the desired answer is the **object(s)** that complete the triple.

```
{
  "question": {
    "text": "what does james suffer from",
    "words": [
      "what",
      "does",
      "james",
      "suffer",
      "from"
    ]
  },
  "interpretations": [
    {
      "confidence": 80,
      "explanation": "The word 'does' was not matched",
      "result": {
        "properties": [
          {
            "phrase": "suffer from",
            "start position": 3,
            "end position": 4,
            "entities": [
              {
                "_id": "person:suffers from:disease",
                "_concept": [
                  "object property",
                  "meaning",
                  "concept",
                  "relation concept",
                  "property concept"
                ],
                "property name": "suffers from",
                "domain": "person",
                "range": "disease",
                "is expressed by": [
                  "suffer from",
                  "suffering from"
                ]
              }
            ]
          }
        ],
        "instances": [
          {
            "phrase": "what",
            "start position": 0,
            "end position": 0,
            "entities": [
              {
                "_id": "what",
                "_concept": [
                  "question word"
                ]
              }
            ]
          },
          {
            "phrase": "james",
            "start position": 2,
            "end position": 2,
            "entities": [
              {
                "_id": "James",
                "_concept": [
                  "person",
                  "man",
                  "multimatch thing"
                ],
                "age": "49",
                "social security number": "def456",
                "is the brother of": [
                  "John",
                  "David"
                ],
                "suffers from": "c1",
                "is the sibling of": "John",
                "is the uncle of": "Jean",
                "is closely related to": "Jean"
              }
            ]
          }
        ],
        "specials": [
          {
            "type": "matched-triple",
            "phrase": "james suffer from",
            "start position": 2,
            "end position": 4,
            "predicate": {
              "phrase": "suffer from",
              "start position": 3,
              "end position": 4,
              "entities": [
                {
                  "_id": "person:suffers from:disease",
                  "_concept": [
                    "object property",
                    "meaning",
                    "concept",
                    "relation concept",
                    "property concept"
                  ],
                  "property name": "suffers from",
                  "domain": "person",
                  "range": "disease",
                  "is expressed by": [
                    "suffer from",
                    "suffering from"
                  ]
                }
              ]
            },
            "subject instances": [
              {
                "phrase": "james",
                "start position": 2,
                "end position": 2,
                "entities": [
                  {
                    "_id": "James",
                    "_concept": [
                      "person",
                      "man",
                      "multimatch thing"
                    ],
                    "age": "49",
                    "social security number": "def456",
                    "is the brother of": [
                      "John",
                      "David"
                    ],
                    "suffers from": "c1",
                    "is the sibling of": "John",
                    "is the uncle of": "Jean",
                    "is closely related to": "Jean"
                  }
                ]
              }
            ]
          }
        ]
      }
    }
  ]
}
```

[Back to API](https://github.com/ce-store/ce-store/wiki/Hudson-API) | [Next: Writing a Custom Answerer](https://github.com/ce-store/ce-store/wiki/Writing-a-Custom-Answerer)