## Prerequisites

1. Install the CE Store
2. Load the medicine model

## The Engineering Panel

In the Engineering Panel there are a set of tabs along the top of the working area. These can be used to show how Controlled English can be used to build visual elements in a webpage.

Open up the Engineering Panel to view some examples using the Medicine model.

* [Maps](https://github.com/ce-store/ce-store/wiki/Visualising-the-Medicine-Model#maps)
* [Timeline](https://github.com/ce-store/ce-store/wiki/Visualising-the-Medicine-Model#timeline)

## Maps

To plot data on a map we need a longitude and a latitude. We can attach these as properties to specific concepts.

The Medicine model contains a concept called `spatial thing`. Try viewing the details of `spatial thing` in the Engineering Panel.

<img src="http://ce-store.github.io/i/spatial_thing.png" width=400 />

The `spatial thing` concept has an array of properties relating to location including `longitude` and `latitude`. These can be used to plot points on a map.

There is a concept named `hospital` which inherits from `spatial thing`. Try viewing instances of `hospital` by clicking the `(3)` next to `hospital` in concept list.

<img src="http://ce-store.github.io/i/hospitals.png" width=600 />

Each `hospital` instance has properties `longitude` and `latitude`.  
We can now plot these on a map.

Select the `Map` tab from the working area.  
You can now drag and drop any `spatial thing` concept or child of `spatial thing` concept from the concept list onto the map to plot the instances.  
Try this with `hospital`.

<img src="http://ce-store.github.io/i/map.png" width=800 />

You can see the three instances of `hospital` plotted on the map.

You could try creating a new concept called `GP` and add some instances using the `Add CE` panel.

## Timeline

