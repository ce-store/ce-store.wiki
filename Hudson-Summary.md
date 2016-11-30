Hudson is a simple natural language question answering interface to CE-store, enabling a wide range of natural language questions to be processed against CE-store data.  Hudson processing is split into two fundamental stages: [Interpret](https://github.com/ce-store/ce-store/wiki/Interpreter-Response-Breakdown) and [Answer](https://github.com/ce-store/ce-store/wiki/Writing-a-Custom-Answerer).

The CE-store provides a full Interpreter capability and a default Answerer capability, however for most complex integrations it is anticipated that customer answerers will need to be developed in order to provide custom responses (answers) based on generic interpretations from the CE-store interpreter.

Hudson is designed to work against any CE-store model regardless of domain, language and size.  Hudson will work without any additional configuration of existing CE models and data, however additional concepts and some generic instances are required.  Details of these models can be found in [load_core.cecmd](https://github.com/ce-store/ce-store/blob/master/src/main/webapp/hudson/ce/core/cmd/load_core.cecmd).

### Documentation
* [Usage](https://github.com/ce-store/ce-store/wiki/Hudson-Usage)
* [Configuring](https://github.com/ce-store/ce-store/wiki/Hudson-Configuration)
* [API](https://github.com/ce-store/ce-store/wiki/Hudson-API)
* [Interpreter Response Breakdown](https://github.com/ce-store/ce-store/wiki/Interpreter-Response-Breakdown)
* [Writing a Custom Answerer](https://github.com/ce-store/ce-store/wiki/Writing-a-Custom-Answerer)