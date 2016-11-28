#### **POST** `/special/hudson/interpreter`, body: `is anyone married to Jane who works for IBM`

```
{  
  "question":{  
    "text":"is anyone married to Jane who works for IBM",
    "words":[  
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
  "interpretations":[  
    {  
      "confidence":44,
      "explanation":"The words 'is', 'anyone', 'married', 'to', 'who' were not matched",
      "result":{  
        "properties":[  
          {  
            "phrase":"works for",
            "start position":6,
            "end position":7,
            "entities":[  
              {  
                "_id":"person:works for:company",
                "_concept":[  
                  "object property",
                  "meaning",
                  "concept",
                  "relation concept",
                  "property concept"
                ],
                "property name":"works for",
                "domain":"person",
                "range":"company"
              }
            ]
          }
        ],
        "instances":[  
          {  
            "phrase":"jane",
            "start position":4,
            "end position":4,
            "entities":[  
              {  
                "_id":"Jane",
                "_concept":[  
                  "woman",
                  "person",
                  "multimatch thing"
                ],
                "is married to":"James"
              }
            ]
          },
          {  
            "phrase":"ibm",
            "start position":8,
            "end position":8,
            "entities":[  
              {  
                "_id":"IBM",
                "_concept":[  
                  "company"
                ]
              }
            ]
          }
        ],
        "specials":[  
          {  
            "type":"matched-triple",
            "phrase":"jane works for ibm",
            "start position":4,
            "end position":8,
            "predicate":{  
              "phrase":"works for",
              "start position":6,
              "end position":7,
              "entities":[  
                {  
                  "_id":"person:works for:company",
                  "_concept":[  
                    "object property",
                    "meaning",
                    "concept",
                    "relation concept",
                    "property concept"
                  ],
                  "property name":"works for",
                  "domain":"person",
                  "range":"company"
                }
              ]
            },
            "subject instances":[  
              {  
                "phrase":"jane",
                "start position":4,
                "end position":4,
                "entities":[  
                  {  
                    "_id":"Jane",
                    "_concept":[  
                      "woman",
                      "person",
                      "multimatch thing"
                    ],
                    "is married to":"James"
                  }
                ]
              }
            ],
            "object instances":[  
              {  
                "phrase":"ibm",
                "start position":8,
                "end position":8,
                "entities":[  
                  {  
                    "_id":"IBM",
                    "_concept":[  
                      "company"
                    ]
                  }
                ]
              }
            ]
          },
          {  
            "type":"multi-match",
            "phrase":"jane ibm",
            "start position":4,
            "end position":8,
            "instances":[  
              {  
                "phrase":"jane",
                "start position":4,
                "end position":4,
                "entities":[  
                  {  
                    "_id":"Jane",
                    "_concept":[  
                      "woman",
                      "person",
                      "multimatch thing"
                    ],
                    "is married to":"James"
                  }
                ]
              },
              {  
                "phrase":"ibm",
                "start position":8,
                "end position":8,
                "entities":[  
                  {  
                    "_id":"IBM",
                    "_concept":[  
                      "company"
                    ]
                  }
                ]
              }
            ],
            "multi-match instance":{  
              "_id":"James",
              "_concept":[  
                "person",
                "man",
                "multimatch thing"
              ],
              "age":"49",
              "social security number":"def456",
              "works for":"IBM",
              "is the brother of":[  
                "John",
                "David"
              ],
              "suffers from":"c1",
              "is the sibling of":"John",
              "is the uncle of":"Jean",
              "is closely related to":"Jean",
              "is married to":"Jane"
            }
          }
        ]
      }
    }
  ]
}
```