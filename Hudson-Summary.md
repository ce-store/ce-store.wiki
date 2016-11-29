Hudson is a simple natural language question answering interface to ce-store, enabling a wide range of natural language questions to be processed against ce-store data.  Hudson processing is split into two fundamental stages: Interpret and Answer.

The ce-store provides a full Interpreter capability and a default Answerer capability, however for most complex integrations it is anticipated that customer answerers will need to be developed in order to provide custom responses (answers) based on generic interpretations from the ce-store interpreter.

Hudson is designed to work against any ce-store model regardless of domain, language and size.  Hudson will work without any additional configuration of extisting CE models and data, however additional concepts and some generic instances are required.  Details of these models can be found in [load_core.cecmd](https://github.com/ce-store/ce-store/blob/master/src/main/webapp/hudson/ce/core/cmd/load_core.cecmd).

### Documentation
* [Usage](https://github.com/ce-store/ce-store/wiki/Hudson-Usage)
* [Configuring](https://github.com/ce-store/ce-store/wiki/Hudson-Configuration)
* [API](https://github.com/ce-store/ce-store/wiki/Hudson-API)
* [Interpreter Response Breakdown](https://github.com/ce-store/ce-store/wiki/Interpreter-Response-Breakdown)