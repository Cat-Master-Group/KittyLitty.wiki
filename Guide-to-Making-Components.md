# Introduction
This page details the workflow for creating new components for KittyLitty. Note that this is subject to change as the framework evolves to meet our requirements. Please check the [Changelog](#Changelog) for updates.
# Overview
Creating a component requires the following steps:
* [Creating A View](#Creating-A-View)
* [Adding A Route](#Adding-A-Route)
* [Adding A Controller Method](#Adding-A-Controller-Method)
* [Creating A Public Javascript File](#Creating-A-Public-Javascript-File)

After completing all these steps, you can access your new component for testing by going to `localhost:3000/load/YOUR_COMPONENT_NAME`

# Creating A View
Each component utilizes its own handlebars template. Component templates are stored in the **/views/components folder**. When creating a new component, create a new handlebars file in the components folder with the component's name.

This handlebars template will dictate the HTML elements of your component whenever it gets loaded in. This file will contain any HTML elements you need for your component.

# Adding A Route
To make your component insertable, you must create a new route in the **/routes/component.routes.js** file. All routes will use the following format:
```
router.get("/YOUR_COMPONENT_NAME", function (req, res, next) {
    componentController.loadYOUR_COMPONENT_NAME(req, res, next);
});
```
This route will use the component controller to render and then send your view to the client.

# Adding A Controller Method
To render your handlebars template, you must create a new method in the **/controllers/component.controller.js** file. All component methods will use the following format:
```
loadYOUR_COMPONENT_NAME(req, res, next) {
    var renderData = {};
    renderData.layout = "component";//sets the layout to be used, don't worry about this one
    renderData.ajaxLoaded = req.query.ajaxLoaded;//used to differentiate between axios calls and direct routes, don't worry about this one
    renderData.componentname = "YOUR_COMPONENT_NAME";
    renderData.script = true;//if your component has client-side logic, set this flag to true, otherwise set it to false
    res.render("components/YOUR_COMPONENT_NAME", renderData);
},
```
This is where your component's server-side logic will be placed. If any data needs to be passed to the handlebars template, add it to the renderData object like so:
```
renderData.variable = value;
```

# Creating A Public Javascript File
To handle your component's client-side logic, you'll need to create a new javascript file named after your component in the **/public/js/components** folder. This step is optional if your component doesn't have any client-side logic.

Listeners and other scripts that need to be run when your component is loaded can be placed at the top of the file. **Listeners that rely on the document will not work properly.**

While locally scoped variables and functions are fine, creating globally scoped objects requires more work to prevent overlapping names.
## Making Global Scoped Functions or Variables
To define functions on a global scope, you must put them in a namespace so that there isn't any name overlap. The namespace then has to be stored in a global object called appComponents. Before the namespace is defined, you must check if appComponents is defined and initialize it like so:
```
if (typeof globalThis.appComponents === "undefined") {
    globalThis.appComponents = {};
}
```
Afterward, you have to check and see if your namespace has already been stored in appComponents and define it if it hasn't been stored there already. Below is the format for doing this:
```
if (typeof globalThis.appComponents.YOUR_COMPONENT_NAME === "undefined") {
    globalThis.appComponents.YOUR_COMPONENT_NAME = {
        YOUR_FUNCTION_NAME: function YOUR_FUNCTION_NAME() {
            //Put your function logic here
        },
    }
}
```
To access these functions from inside the namespace you'll need to invoke them through the namespace inside the appComponents object like so:
```
appComponents.YOUR_COMPONENT_NAME.YOUR_FUNCTION_NAME();
```
You may want to import your functions to local variables to abbreviate this.

If you have any javascript that should be run when your component is loaded, place it in your namespace under the functino name startup like so:
```
if (typeof globalThis.appComponents.YOUR_COMPONENT_NAME === "undefined") {
    globalThis.appComponents.YOUR_COMPONENT_NAME = {
        startup: function startup() {
            //Put your startup logic here
        },
    }
}
```
### Namespace Example
```
if (typeof globalThis.appComponents === "undefined") {
    globalThis.appComponents = {};
}

if (typeof globalThis.appComponents.SignIn === "undefined") {
    globalThis.appComponents.SignIn = {
        validate: function validate() {
            let isValid = true;
            isValid = this.validateEmail();
        },
        validateEmail: function validate() {
            const emailInput = document.getElementById("signin-email").value;
            if (emailInput.trim === "") {
                emailInput.setValidity({ valueMissing: true });
                return false;
            }
            if (emailInput.length < 3) {
                emailInput.setValidity({ tooShort: true });
                return false;
            }
        },
    };
}
```
# Changelog
* ## **08/12/2022**
    * Created page
* ## **08/13/2022**
    * No longer need to write a script tag in component templates. [See Creating A View](#Creating-A-View)
    * renderData now must include componentname, axios, and script properties. [See Adding A Controller Method](#Adding-A-Controller-Method)
    * Pending items:
        * Set guidelines for client-side component script files to prevent overlapping function/variable names
* ## **08/14/2022**
    * Added guidelines for defining functions in client-side component script files. [See Creating A Public Javascript File](#Creating-A-Public-Javascript-File)
    * Components now register their namespaces to the global appComponents object
    * Moved Changelog section to the bottom for better readability