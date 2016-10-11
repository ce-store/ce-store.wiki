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

# API
Hudson is comprised of a small number of simple APIs:
* `special/hudson/interpreter`
* `special/hudson/executor`
* `special/hudson/answerer`
* `special/hudson/helper`

## Interpreter
tbc

## Executor
tbc

## Answerer
tbc

## Helper
tbc
