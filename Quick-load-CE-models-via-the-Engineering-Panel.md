The Medicine model provided with the CE-Store is easily loaded via the "Current Projects" tab within the Engineering Panel. This provides a quick way of refreshing your data in the CE-Store without having to upload files manually.

To get your project into the "Current Projects" tab requires two steps:
* [Adding files](https://github.com/ce-store/ce-store/wiki/Quick-load-CE-models-via-the-Engineering-Panel#adding-files)
* [Adding the link](https://github.com/ce-store/ce-store/wiki/Quick-load-CE-models-via-the-Engineering-Panel#adding-the-link)

## Prerequisites

We are assuming you have a functioning CE-Store cloned from this repo and access to the code and file system.

## Adding files

1. Create a folder within `ce-store/src/main/webapp/ce` to hold your project
1. Copy your files into this folder. 
   
   Convention dictates separating your files into `cmd`, `facts` and `model` folders.

1. The `cmd` folder should contain a command file which resets the store and loads your models and facts.

   For example:
  
   ```
perform reset store with starting uid '1'.

-- Load the model
perform load sentences from url './ce/medicine/model/med_model.ce'.

-- Load the facts
perform load sentences from url './ce/medicine/model/med_facts.ce'.
   ```

   These URLs are relative to `ce-store/src/main/webapp`.

   You can also use URLs beginning `/ce-store/` instead of `./`.

## Adding the link

1. Open `ce-store/src/main/webapp/ui/json/local_projects.json`
1. Add a link to the JSON object defining your local projects

   The `url` property should point to your CE command file.

   This example shows the local medicine model:

   ```JSON
   {
       "group": {
           "title": "Local sentence sets",
           "links": [
               { "url": "./ce/medicine/cmd/med_load.cecmd", "name": "Medicine (local)" }
           ]
       }
   }
   ```

   To add a link for a public project you can follow the same steps but within `ce-store/src/main/webapp/ui/json/public_projects.json`.