A custom answerer should use the JSON response from the [Interpreter](https://github.com/ce-store/ce-store/wiki/Hudson-API#interpreter) to create an answer to the original question.

The answerer should be able to create different types of answers depending on which entities have been matched by the interpreter. It should be able to handle properties, concepts, instances and specials.

In this example (using [Angular](https://angularjs.org/)), we are going to redirect the current page depending on the result returned by the Interpreter.

For example:
* `show me IBM UK` will redirect to the IBM UK organisation page
* `who is Dave Braines` will redirect to the person page about Dave Braines
* `what events are there?` will redirect to a general page about events

First, query the Interpreter:

```JavaScript
$http.post('http://localhost:8080/ce-store/special/hudson/interpreter', question)
  .then(function(response) {
    handleIntepretations(response.data.interpretations);
  }, function(response) {
    handleError(response);
  });
```

This app will only handle certain types of pages, so I will only look to handle some concepts, instances and specials. We will ignore all matched properties.

Therefore, the `handleInterpretations()` function looks like this:

```JavaScript
var handleIntepretations = function(interpretations) {
  if (interpretations && interpretations.length > 0) { // we check that an interpretation has been returned
    var result = interpretations[0].result;            // interpretations only returns an array of one at the moment
    var redirected;                                    // redirected will check if we have already found a suitable match

    // we usually check special matches first as they're most specific
    if (result.specials) {
      redirected = handleSpecials(result.specials);
    }

    // if no suitable specials exist, we check for specific instances
    if (!redirected && result.instances) {
      redirected = handleInstances(result.instances);
    }

    // else we look for general concepts
    if (!redirected && result.concepts) {
      redirected = handleConcepts(result.concepts);
    }
  }
};
```

There can be four special types of matches in the response, in this example we'll only be looking for [matched triples](https://github.com/ce-store/ce-store/wiki/Interpreter-Response-Breakdown#matched-triple).

```JavaScript
var handleSpecials = function(specials) {
  for (var i = 0; i < specials.length; ++i) {             // loop through the matched specials
    var special = specials[i];

    if (special.type === matchedTriple) {                 // check for matched triple
      if (special.predicate) {                            // check for a predicate
        var entities = special.predicate.entities;
        for (var j = 0; j < entities.length; ++j) {       // loop through predicate entities
          var entity = entities[j];
          var triples = renderableTriples[entity.domain]; // renderableTriples contains a map of triples we can render as pages

          // if there are subject/object instances found and it is a renderable triple
          // then navigate to the matched page
          if (triples) {
            if (special['subject instances'] &&
                triples[entity['property name']]) {
              var view = triples[entity['property name']];
              var subject = special['subject instances'][0].entities[0];

              return goTo(entity.domain, subject._id, {view: view});
            } else if (specials['object instances'] &&
                triples[entity['property name']]) {
              var view = triples[entity['property name']];
              var object = special['object instances'][0].entities[0];

              return goTo(entity.domain, object._id, {view: view});
            }
          }
        }
      }
    }
  }
};
```

We can write similar checks for instances and concepts.

```JavaScript
var handleInstances = function(instances) {
  var matchesConcept = function(concept) {
    return conceptPageMap[concept];
  };

  var eventSeriesFound = false;

  for (var i = 0; i < instances.length; ++i) {
    var instance = instances[i];

    for (var j = 0; j < instance.entities.length; ++j) {
      var entity = instance.entities[j];
      var concept = entity._concept.find(matchesConcept);

      if (concept) {
        if (concept === types.eventSeries) {
          eventSeriesFound = entity._id;
        } else if (concept === types.event) {
          eventSeriesFound = false;
          return goTo(concept, entity['is part of'], entity._id);
        } else {
          return goTo(concept, entity._id);
        }
      }
    }
  }

  if (eventSeriesFound) {
    return goTo(types.eventSeries, eventSeriesFound);
  }
};
```

```JavaScript
var handleConcepts = function(concepts) {
  console.log(concepts);
  for (var i = 0; i < concepts.length; ++i) {
    var concept = concepts[i];

    for (var j = 0; j < concept.entities.length; ++j) {
      var entity = concept.entities[j];
      var page = conceptPageMap[entity._id];

      if (page && page !== conceptPageMap.project) {
        $state.go('category', {category: page + 's'});
        return true;
      }
    }
  }
};
```

To try out the example, go to the [Science Library](http://nis-ita.org/science-library) and try searching for things in the query bar at the bottom of the page.

See the full code for this answerer [here](https://github.com/ce-store/science-library/blob/master/app/scripts/services/hudson.js).

[Back to Interpreter Response Breakdown](https://github.com/ce-store/ce-store/wiki/Interpreter-Response-Breakdown)