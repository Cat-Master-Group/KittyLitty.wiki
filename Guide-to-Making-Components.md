# Changelog
* ## **08/12/2022**
    * Created page
# Introduction
This page details the workflow for creating new components for KittyLitty. Note that this is subject to change as the framework evolves to meet our requirements. Please check the changelog for updates.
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

You will also have to import any javascript your component uses in a script tag at the top of your handlebars template with the following format:
```
<script src="/public/js/components/YOUR_COMPONENT_NAME.js"></script>
```
This javascript file will contain your component's logic and any other javascript functions it might need.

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
    renderData.layout = "component";
    res.render("components/YOUR_COMPONENT_NAME", renderData);
},
```
This is where your component's server-side logic will be placed. If any data needs to be passed to the handlebars template, add it to the renderData object like so:
```
renderData.variable = value;
```

# Creating A Public Javascript File
To handle your component's client-side logic, you'll need to create a new javascript file named after your component in the **/public/js/components** folder. This step is optional if your component doesn't have any client-side logic.
