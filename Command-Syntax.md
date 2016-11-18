Commands are used to perform actions on the store in Controlled English.

All commands start with the key word `perform`.

## Reset Store

Resetting the store will remove any existing model and all instances in it.

**TODO**: Document what starting UID does.

`perform reset store with starting uid '1'.`

## Load Sentences

Load sentences from a relative URL to add new facts to the store. The URL should point to a file containing valid CE.

The URL is relative to the server the ce-store is hosted on.

`perform load sentences from url '/ce-store/ce/general/agents/agent_model.ce'.`

## Set CE Root

If you want to load CE from another server (not the same as the one the ce-store is hosted on) you can change the CE Root that files are loaded from.

`perform set 'ce root' to 'http://ce-models.eu-gb.mybluemix.net/medicine/'.`

## Run Rule Executor Agent

In the medicine model we created a rule executor agent:

`there is a rule executor agent named 'med_rules' that...`

We can run this agent after we've loaded the CE defining the agent using the load sentences command.

```
perform load sentences from url '/ce-store/ce/medicine/agents/med_agent_instances.ce'.
perform run the rule executor agent named 'med_rules'.
```