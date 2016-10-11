# Summary
Hudson is a simple natural language question answering interface to ce-store, enabling a wide range of natural language questions to be processed against ce-store data.  Hudson processing is split into two fundamental stages: Interpret and Answer.

The ce-store provides a full Interpreter capability and a default Answerer capability, however for most complex integrations it is anticipated that customer answerers will need to be developed in order to provide custom responses (answers) based on generic interpretations from the ce-store interpreter.

Hudson is designed to work against any ce-store model regardless of domain, language and size.  Hudson will work without any additional configuration of extisting CE models and data, however additional concepts and some generic instances are required.  Details of these models can be found in [load_core.cecmd](https://github.com/ce-store/ce-store/blob/master/src/main/webapp/hudson/ce/core/cmd/load_core.cecmd).

# Usage

There is a separate UI to allow experimentation with Hudson APIs, as well as a regression testing framework UI also.

### Hudson basic UI

1. Open the ce-store engineering panel at `/ce-store/ui`
1. Click on '[Hudson]' at the top of the page to be taken to `/ce-store/hudson/`
1. In the dropdown list select `medicine` and click load.  This loads the default Medicine model and regression test questions.  Other public models may be available in the drop down list.  You can use these too.
1. You can now type in a question in the `Question` entry field or use the `<` and `>` links to scroll through the predefined regression test questions.
1. Click on `Execute question` to send the question text to Hudson and return an answer from the default answerer.
1. Alternatively click on `Interpret question` to send the question text to Hudson and return a JSON structure that represents the interpretation.

### Hudson regression test UI
1. To access the regression testing UI click on `tests` at the top of the Hudson UI page to be taken to `/ce-store/hudson/tests.html`.
1. As for the Hudson basic UI you can use the drop down list to select the model to be loaded.  Select and load the default `medicine` model.
1. The list of predefined questions appears in the left hand panel.
1. Check or uncheck the `Interpret`, `Answer`, or `Execute` checkboxes to determine which APIs are regression tested.
1. Optionally specify the `Question range` (in the form 1-20) and the `MS delay` (millisecond delay between each API request).
1. Click on `execute test questions` to run through the specified tests.  The results are shown in the right hand column.
1. If any tests return unexpected responses the cached and live JSON will be logged to the browser console to allow easy comparison.

# Configuring
Hudson works on standard ce-store models and data by default.  No additional configuration steps are required to enable Hudson against existing ce-store models and data, but additional models need to be loaded.  Details of these models can be found in [load_core.cecmd](https://github.com/ce-store/ce-store/blob/master/src/main/webapp/hudson/ce/core/cmd/load_core.cecmd).

By default Hudson does simple pluralisation and singularisation.  For example if you state `person` or `persons` in the question text, or `house` or `houses` then these will be matched to the corresponding `person` or `house` concepts, assuming they are defined in your model.  More complex plurals such as `people` must be explicitly defined in CE, for example: `the entity concept 'person' is expressed by 'people'.` or `the entity concept 'person' has 'people' as plural form.`. 

# API
Hudson is comprised of a small number of simple APIs:
* `special/hudson/interpreter`
* `special/hudson/executor`
* `special/hudson/answerer`
* `special/hudson/helper`

## Interpreter
Takes natural language input (the question text) and returns a JSON object that shows the interpretation of that text against the currently loaded ce-store.

The interpretations are comprised of matches within the ce-store against the words or phrases used in the question.  Interpretations are simple or complex:
* Simple interpretations
    These occur when words or phrases in the question text are matched to concepts, properties or instances in the ce-store.
* Special interpretations
    These are 'higher-level' matches based on a small number of predefined patterns:
    * Number - simply identifies words or phrases that match to number words (e.g. `one`) or numerics (e.g. 53.2)
    * Multi Match - occurs when two or more matched instances are linked from a common instance.  For example if (`Fred is married to Jane` and `Fred works for IBM` and the question text states `is anyone married to Jane who works for IBM?` then `Fred` will be returned as a multi-match because `Jane` and `IBM` are also mentioned and `Fred` has a link to both of these).
    Note that only instances of `multimatch thing` are considered when looking for multimatches.  So in the example above Fred must be declared as a multimatch thing: `the person Fred is a multimatch thing`.
    * Matched Triple - This occurs when a predicate plus corresponding subject and/or object instance are detected in the simple interpretations.  For example if the model contains a relationship of `person works for company` and the question text contains `who does Fred work for?' then this will create a matched triple since subject=Fred and predicate=works for, implying that the desired answer is the object(s) that would complete the triple.  Likewise if the question text was `who works for IBM?` then a matched triple with predicate=works for and object=IBM will be generated, implying that the desired answer is the subject(s) that would complete the triple.
    * Enumerated Concept - This occurs when a number (see above) and a concept occur in sequence (e.g. `53 people` or `seven hospitals`)

## Answerer
The answerer API takes the interpretation JSON (for example as returned by the interpreter API) as input and generates a JSON structure containing the answer(s) that are generated by the default ce-store Hudson answerer.  Additional custom answerers can easily be created outside of the ce-store environment.  For example to provide access to external structured data that is not held in ce-store, or to provide more bespoke answers that the default ce-store answerer.

## Executor
The executor API simply concatenates the `interpreter` and `answerer` APIs that you can go directly from natural language text input (the question text) to answer JSON generated by the default ce-store answerer.  this is useful in quickly building basic answering systems through a single API invocation but does not allow for the integration of custom answerers, or the integration of multiple answerers against a single interpreter.  if you wish to do these more advanced configurations then you simply need to invoke the `interpreter` and `answerer` APIs separately.

## Helper
This API returns suggested matches within the ce-store for a given natural language text string and is designed to be used as a 'type-ahead' function to propose concepts, properties or instances that are matched within the ce-store as the user types their question text.
