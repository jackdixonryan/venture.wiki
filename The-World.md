# Introduction
One of the central aspects of venture is the concept of the world. Think of the world object as your top-level access point to the stories you are creating. You might create a small world based on a smaller game, or a large world that you intend to fill with all kinds of things. 
```javascript
const smallWorld = new World({ name: "1000 West Street, unit 3b });
const hugeWorld = new World({ name: "Middle Earth" });
```
You can add some flavor to your world, by creating a little description text.
```javascript
smallWorld.setDescription("Your apartment, such as it is. It is really, really messy right now. You might think about cleaning it.");
```
All of that is good, but how is it that helpful? Well, through the world interface, you will have access to all of venture's functions. The world is the holder of everything! Through the world interface, you can access:
- Your Locations
- Your Characters
- Your Items
In addition to all of these things (which are covered in different sections), you can also define global parameters. Global parameters are incredibly powerful and important in venture.
# Global Parameters
Global parameters are variables that apply to your entire world. You should think of them as variables that you need access to for every character and every location in your world. 
## Quickstart 
To add global parameters, simply access them through the world. 
```javascript
const world = new World(); 
world.globalParameters.addGlobalParameter({ day: 0 });
world.globalParameters.getAll(); // -> { day: 0 }
``` 
That's it! You will now have access to that global parameter everywhere else in Venture. Venture has an automatic inheritance system, which means that every item, character, locations, and more, will automatically read global parameters when you reference them.
# API Documentation